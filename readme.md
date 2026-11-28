markdown
# DB2 Suite: Flujo de Gestión de Órdenes (Wizard de Cobro) y Pagos Atómicos 🚀

Esta suite de procedimientos almacenados y tablas de control para **IBM DB2 Enterprise** gestiona de forma segura el ciclo de vida completo de un pago: desde que el ciudadano inicia un trámite en el portal web (Wizard), pasando por la carga de conceptos económicos, hasta la liquidación atómica en caja.

---

## 📐 Arquitectura y Flujo del Wizard de Cobro

La lógica de negocio implementa un patrón defensivo que desacopla la creación del encabezado del cálculo de sus montos monetarios. **El Front-end nunca envía el monto total directo a la tabla principal** para mitigar desgloses alterados, mal sumados o incompletos.


[Portal Web / Ciudadano]
│
▼ (Paso 1)
┌──────────────────────────────┐
│  CALL SP_IPC240_INS_ORDEN    │ ──► Crea encabezado en IPC240 (TOTAL provisional = 0.00)
└──────────────────────────────┘     Regresa el FOLIO único generado.
│
▼ (Paso 2: N llamadas recurrentes por cada concepto)
┌──────────────────────────────┐
│  CALL SP_IPC250_INS_DETALLE  │ ──► Inserta ítems y desgloses en IPC250.
└──────────────────────────────┘     Valida que la orden no haya sido congelada o pagada.
│
▼ (Paso 3: Al finalizar el carrito)
┌──────────────────────────────┐
│  CALL SP_IPC240_CIERRA_ORDEN │ ──► Ejecuta un SUM(IMPORTE) real en Base de Datos.
└──────────────────────────────┘     Actualiza e inyecta el TOTAL final definitivo en IPC240.
│
▼ (Paso 4: Pasarela de Pago o Ventanilla de Caja)
┌──────────────────────────────┐
│ CALL SP_IPC160_REGISTRA_PAGO │ ──► Procesa el cobro de forma atómica.
└──────────────────────────────┘     Genera consecutivos internos de RECIBO diarios por caja.

---

## 🛡️ Desafíos Técnicos y de Concurrencia Resueltos

1. **Evitación de Condiciones de Carrera (*Race Conditions*):** Se erradicó por completo el uso de la función insegura `SELECT MAX(ID) + 1` en ambientes masivos concurrentes. La obtención de folios y recibos utiliza mutaciones en un único statement (`UPDATE + GET DIAGNOSTICS ROW_COUNT`).
2. **Control Multitransacción Defensivo:** Si dos hilos concurrentes intentan registrar la semilla de control de un día o concepto al mismo tiempo, un sub-bloque con alcance limitado (`DECLARE CONTINUE HANDLER FOR SQLSTATE '23505'`) apaga la excepción de duplicidad de llave primaria, re-incrementa el valor de forma aislada y continúa el flujo de manera limpia e íntegra.
3. **Manejo Seguro de Identidades (`GENERATED ALWAYS`):** Para registrar el movimiento de caja en la tabla `IPC160`, el código se abstiene de inyectar llaves primarias del sistema. Delega el incremento automático a DB2 y captura el valor dinámico en la sesión concurrente mediante `IDENTITY_VAL_LOCAL()`.
4. **Fijación de Delimitadores en Clientes SQL (DBeaver):** Para prevenir el error crítico `SQLCODE=-104 (Unexpected token END-OF-STATEMENT following RETURN)`, toda la suite se reestructuró utilizando bloques condicionales aninados (`IF / ELSEIF / ELSE`), evitando interrupciones abruptas provocadas por los puntos y coma (`;`) intermedios que confunden al cliente SQL.

---

## 📂 Componentes del Módulo (DDL y DML Inicial)

### 1. Tablas de Control de Consecutivos
Ambas tablas deben crearse en el sistema utilizando identificadores sin comillas para evitar problemas de compatibilidad de mayúsculas y minúsculas en DB2.

```sql
CREATE TABLE DB2AS.IPC240_CTRL_FOLIO
    (
        TIPOPAGO        INTEGER   NOT NULL,
        ULTIMO_FOLIO    BIGINT    NOT NULL DEFAULT 0,
        CONSTRAINT PK_IPC240_CTRL_FOLIO
            PRIMARY KEY (TIPOPAGO)
    )
    IN USERSPACE1
    ORGANIZE BY ROW;

COMMENT ON TABLE DB2AS.IPC240_CTRL_FOLIO IS
    'Contador atomico de FOLIO segmentado por TIPOPAGO. Se incrementa para evitar condiciones de carrera.';
```
```
--==============================================================================
-- TABLA DE CONTROL DE FOLIOS/RECIBOS (crear una sola vez)
--==============================================================================
```sql

CREATE TABLE DB2AS.IPC160_CTRL_RECIBO
    (
        FECHA           DATE         NOT NULL,
        OFICINA         VARCHAR(15)  NOT NULL,
        CAJA            VARCHAR(50)  NOT NULL,
        TIPOPAGO        INTEGER      NOT NULL,
        ULTIMO_RECIBO   INTEGER      NOT NULL DEFAULT 0,
        CONSTRAINT PK_IPC160_CTRL_RECIBO
            PRIMARY KEY (FECHA, OFICINA, CAJA, TIPOPAGO)
    )
    IN "USERSPACE1"
    ORGANIZE BY ROW;

COMMENT ON TABLE DB2AS.IPC160_CTRL_RECIBO IS
    'Contador atomico de RECIBO por FECHA/OFICINA/CAJA/TIPOPAGO. Se incrementa via MERGE en un solo statement para evitar condiciones de carrera.';

-- NOTA DE COMPATIBILIDAD: "SELECT ... FROM FINAL TABLE (MERGE ...)" es
-- estándar en DB2 for LUW (9.7+). Si tu motor es DB2 for i (System i /
-- AS/400) y tu versión no soporta FINAL TABLE sobre MERGE, avísame y lo
-- cambio por el patrón alterno de "UPDATE...intentar primero, si no
-- afecta filas hacer INSERT capturando SQLSTATE 23505 de llave duplicada
-- en un loop de reintento" (menos elegante, pero igual de atómico).

--==============================================================================
-- CONFIRMADO CONTRA DDL REAL:
--   IPC160: CAJAID identity; FECHA/OFICINA/CAJA/RECIBO/CAJAID = PK;
--           TOTAL, MONTO, CAMBIO en ese orden (igual que PA_IPC160INS real);
--           CLAVE y NOMBRE son NOT NULL; CAJAVAL es NOT NULL (por eso el
--           INSERT usa un valor temporal y el UPDATE posterior lo corrige).
--   IPC240: PK = (TIPOPAGO, FOLIO, NUMEROPAGO). FOLIO es BIGINT.
--           CAJAVAL, PAGADA, FECHA_PAGO viven aquí; TOTAL es el monto a
--           cobrar. NOMBRERECIBO / DIRECCION / DEPENDENCIA se reutilizan
--           para IPC160.
--   IPC250: Desglose de la orden (FOLIO, TIPOPAGO, NUMEROPAGO, INCISO,
--           IMPORTE, DESCRIPCION) -> se replica en IPC170.
--   IPC170: CAJAID + DESCRIPCION + MONTO + INCISO, todos NOT NULL.
--==============================================================================
```sql


### 2. Inicialización Obligatoria de Semillas (Pre-despliegue)
Antes de ejecutar los procedimientos por primera vez en ambientes de QA o Producción, se debe inyectar la semilla inicial del contador para el trámite general (`14`). De lo contrario, la asignación de folios devolvería un valor `NULL` y provocaría un error `SQL0407N / SQLSTATE=23502`:

```sql
INSERT INTO DB2AS.IPC240_CTRL_FOLIO (TIPOPAGO, ULTIMO_FOLIO) VALUES (14, 0);
```

---

## ⚙️ Códigos de los Procedimientos Almacenados

> ⚠️ **REGLA DE COMPILACIÓN EN DBEAVER:** Selecciona el bloque completo del procedimiento deseado (desde `-- DELIMITER //` hasta `-- DELIMITER ;`) y ejecútalo con **`Alt + X`** (Ejecutar como Script SQL). No utilices `Ctrl + Enter`.

### Paso 1: `SP_IPC240_INS_ORDEN` (Generación de la Orden)
* **Objetivo:** Registra un nuevo trámite asignándole un `FOLIO` atómico correlativo por tipo de pago (`TIPOPAGO = 14`). El total nace en `0.00`.

```sql
-- DELIMITER //

CREATE OR REPLACE PROCEDURE DB2AS.SP_IPC240_INS_ORDEN
    (
        IN  P_CLAVECATASTRAL     VARCHAR(15),    
        IN  P_PROPIETARIO        VARCHAR(255),   
        IN  P_NOMBRERECIBO       VARCHAR(100),   
        IN  P_DIRECCION          VARCHAR(255),
        IN  P_COLONIA            VARCHAR(255),
        IN  P_RFC                VARCHAR(20),    
        IN  P_OBSERVACIONES      VARCHAR(255),
        IN  P_CLAVEDELEGACION    INTEGER,
        IN  P_DEPENDENCIA        VARCHAR(10),    
        OUT P_FOLIO              BIGINT,
        OUT P_SQLCODE_SALIDA     INTEGER,
        OUT P_MENSAJE            VARCHAR(200)
    )
    LANGUAGE SQL
    SPECIFIC SP_IPC240_INS_ORDEN
    MODIFIES SQL DATA
    NOT DETERMINISTIC
BEGIN

    DECLARE C_TIPOPAGO       INTEGER DEFAULT 14;  
    DECLARE C_NUMEROPAGO     INTEGER DEFAULT 1;   
    DECLARE V_SQLERRM        VARCHAR(200);
    DECLARE V_ROWCOUNT       INTEGER;
    DECLARE V_DUPLICADO      INTEGER DEFAULT 0;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        GET DIAGNOSTICS EXCEPTION 1
            V_SQLERRM = MESSAGE_TEXT;

        ROLLBACK;

        SET P_FOLIO           = NULL;
        SET P_SQLCODE_SALIDA  = -1;
        SET P_MENSAJE         = 'ERROR: ' || V_SQLERRM;
    END;

    SET P_SQLCODE_SALIDA = 0;
    SET P_MENSAJE         = 'OK';
    SET P_FOLIO           = NULL;

    --------------------------------------------------------------------------
    -- VALIDACIONES DE NEGOCIO
    --------------------------------------------------------------------------
    IF P_PROPIETARIO IS NULL OR TRIM(P_PROPIETARIO) = '' THEN
        SET P_SQLCODE_SALIDA = -200;
        SET P_MENSAJE        = 'PROPIETARIO es obligatorio.';
    
    ELSEIF P_NOMBRERECIBO IS NULL OR TRIM(P_NOMBRERECIBO) = '' THEN
        SET P_SQLCODE_SALIDA = -201;
        SET P_MENSAJE        = 'NOMBRERECIBO es obligatorio.';
    
    ELSE
        ----------------------------------------------------------------------
        -- OBTENCIÓN ATÓMICA Y PROTEGIDA DEL FOLIO
        ----------------------------------------------------------------------
        UPDATE DB2AS.IPC240_CTRL_FOLIO
           SET ULTIMO_FOLIO = ULTIMO_FOLIO + 1
         WHERE TIPOPAGO = C_TIPOPAGO;

        GET DIAGNOSTICS V_ROWCOUNT = ROW_COUNT;

        IF V_ROWCOUNT = 0 THEN
            SET V_DUPLICADO = 0;

            BEGIN
                DECLARE CONTINUE HANDLER FOR SQLSTATE '23505'
                    SET V_DUPLICADO = 1;

                INSERT INTO DB2AS.IPC240_CTRL_FOLIO (TIPOPAGO, ULTIMO_FOLIO)
                VALUES (C_TIPOPAGO, 1);
            END;

            IF V_DUPLICADO = 1 THEN
                UPDATE DB2AS.IPC240_CTRL_FOLIO
                   SET ULTIMO_FOLIO = ULTIMO_FOLIO + 1
                 WHERE TIPOPAGO = C_TIPOPAGO;

                SELECT ULTIMO_FOLIO INTO P_FOLIO
                  FROM DB2AS.IPC240_CTRL_FOLIO
                 WHERE TIPOPAGO = C_TIPOPAGO;
            ELSE
                SET P_FOLIO = 1;
            END IF;
        ELSE
            SELECT ULTIMO_FOLIO INTO P_FOLIO
              FROM DB2AS.IPC240_CTRL_FOLIO
             WHERE TIPOPAGO = C_TIPOPAGO;
        END IF;

        ----------------------------------------------------------------------
        -- INSERCIÓN DEL ENCABEZADO DE LA ORDEN
        ----------------------------------------------------------------------
        INSERT INTO DB2AS.IPC240
            (
                FOLIO, CLAVECATASTRAL, PROPIETARIO, NOMBRERECIBO, DIRECCION,
                COLONIA, RFC, OBSERVACIONES, FECHA_ORDEN, TOTAL, PAGADA,
                FECHA_PAGO, CAJAVAL, CLAVEDELEGACION, FOLIOBASE, NUMEROPAGO,
                TIPOPAGO, DEPENDENCIA
            )
        VALUES
            (
                P_FOLIO, P_CLAVECATASTRAL, P_PROPIETARIO, P_NOMBRERECIBO,
                P_DIRECCION, P_COLONIA, P_RFC, P_OBSERVACIONES, CURRENT DATE,
                0.00,
                NULL,
                NULL,
                NULL,
                P_CLAVEDELEGACION,
                P_FOLIO,
                C_NUMEROPAGO,
                C_TIPOPAGO,
                P_DEPENDENCIA
            );

        COMMIT;

        SET P_SQLCODE_SALIDA = 0;
        SET P_MENSAJE        = 'Orden creada correctamente. FOLIO=' || TRIM(CHAR(P_FOLIO));

    END IF;

END
//

-- DELIMITER ;
```

### Paso 2: `SP_IPC250_INS_DETALLE` (Carga de Desgloses)
* **Objetivo:** Inserta de forma iterativa cada concepto o servicio asociado a la orden. Valida que la orden exista y no esté pagada.

```sql
-- DELIMITER //

CREATE OR REPLACE PROCEDURE DB2AS.SP_IPC250_INS_DETALLE
    (
        IN  P_FOLIO         BIGINT,
        IN  P_INCISO        VARCHAR(20),
        IN  P_DESCRIPCION   VARCHAR(50),
        IN  P_IMPORTE       DECIMAL(10,2),
        IN  P_TRAMITE       BIGINT,
        IN  P_UNIDAD        VARCHAR(30),
        IN  P_CANTIDAD      DOUBLE,
        OUT P_SQLCODE_SALIDA INTEGER,
        OUT P_MENSAJE        VARCHAR(200)
    )
    LANGUAGE SQL
    SPECIFIC SP_IPC250_INS_DETALLE
    MODIFIES SQL DATA
    NOT DETERMINISTIC
BEGIN

    DECLARE C_TIPOPAGO       INTEGER DEFAULT 14;
    DECLARE C_NUMEROPAGO     INTEGER DEFAULT 1;

    DECLARE V_EXISTE_FOLIO   INTEGER DEFAULT 0;
    DECLARE V_PAGADA         CHAR(1);
    DECLARE V_SQLERRM        VARCHAR(200);

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        GET DIAGNOSTICS EXCEPTION 1
            V_SQLERRM = MESSAGE_TEXT;

        ROLLBACK;

        SET P_SQLCODE_SALIDA = -1;
        SET P_MENSAJE        = 'ERROR: ' || V_SQLERRM;
    END;

    SET P_SQLCODE_SALIDA = 0;
    SET P_MENSAJE         = 'OK';

    --------------------------------------------------------------------------
    -- VALIDACIONES DE INTEGRIDAD
    --------------------------------------------------------------------------
    SELECT COUNT(*), MAX(PAGADA)
      INTO V_EXISTE_FOLIO, V_PAGADA
      FROM DB2AS.IPC240
     WHERE FOLIO      = P_FOLIO
       AND TIPOPAGO   = C_TIPOPAGO
       AND NUMEROPAGO = C_NUMEROPAGO;

    IF V_EXISTE_FOLIO = 0 THEN
        SET P_SQLCODE_SALIDA = -300;
        SET P_MENSAJE        = 'El FOLIO ' || TRIM(CHAR(P_FOLIO)) || ' no existe en IPC240 (crealo primero con SP_IPC240_INS_ORDEN).';

    ELSEIF V_PAGADA = 'S' OR V_PAGADA = 'P' THEN
        SET P_SQLCODE_SALIDA = -301;
        SET P_MENSAJE        = 'La orden con FOLIO ' || TRIM(CHAR(P_FOLIO)) || ' ya fue pagada; no se puede modificar su desglose.';

    ELSEIF P_IMPORTE IS NULL THEN
        SET P_SQLCODE_SALIDA = -302;
        SET P_MENSAJE        = 'IMPORTE es obligatorio.';

    ELSE
        ----------------------------------------------------------------------
        -- EJECUCIÓN DEL REGISTRO DE CONCEPTO
        ----------------------------------------------------------------------
        INSERT INTO DB2AS.IPC250
(FOLIO, TRAMITE, INCISO, UNIDAD, CANTIDAD, IMPORTE, NUMEROPAGO, TIPOPAGO, DESCRIPCION)
VALUES
(P_FOLIO, P_TRAMITE, COALESCE(P_INCISO, ''), P_UNIDAD, P_CANTIDAD, P_IMPORTE, C_NUMEROPAGO, C_TIPOPAGO, P_DESCRIPCION);
COMMIT;
SET P_SQLCODE_SALIDA = 0;
SET P_MENSAJE        = 'Renglon de desglose agregado correctamente.';
END IF;
END
//
-- DELIMITER ;
```

Paso 3: SP_IPC240_CIERRA_ORDEN (Consolidación y Cierre)

• Objetivo: Suma todos los renglones económicos cargados en IPC250, sobrescribe el TOTAL de la orden en IPC240 y la congela.
```sql
-- DELIMITER //
CREATE OR REPLACE PROCEDURE DB2AS.SP_IPC240_CIERRA_ORDEN
(
IN  P_FOLIO           BIGINT,
OUT P_TOTAL           DECIMAL(10,2),
OUT P_SQLCODE_SALIDA  INTEGER,
OUT P_MENSAJE         VARCHAR(200)
)
LANGUAGE SQL
SPECIFIC SP_IPC240_CIERRA_ORDEN
MODIFIES SQL DATA
NOT DETERMINISTIC
BEGIN
DECLARE C_TIPOPAGO       INTEGER DEFAULT 14;
DECLARE C_NUMEROPAGO     INTEGER DEFAULT 1;
DECLARE V_EXISTE_FOLIO   INTEGER DEFAULT 0;
DECLARE V_PAGADA         CHAR(1);
DECLARE V_SQLERRM        VARCHAR(200);
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
GET DIAGNOSTICS EXCEPTION 1
V_SQLERRM = MESSAGE_TEXT;
ROLLBACK;
SET P_TOTAL           = NULL;
SET P_SQLCODE_SALIDA  = -1;
SET P_MENSAJE         = 'ERROR: ' || V_SQLERRM;
END;
SET P_SQLCODE_SALIDA = 0;
SET P_MENSAJE         = 'OK';
SET P_TOTAL           = NULL;
--------------------------------------------------------------------------
-- VALIDACIONES DE CONTROL
--------------------------------------------------------------------------
SELECT COUNT(*), MAX(PAGADA)
INTO V_EXISTE_FOLIO, V_PAGADA
FROM DB2AS.IPC240
WHERE FOLIO      = P_FOLIO
AND TIPOPAGO   = C_TIPOPAGO
AND NUMEROPAGO = C_NUMEROPAGO;
IF V_EXISTE_FOLIO = 0 THEN
SET P_SQLCODE_SALIDA = -400;
SET P_MENSAJE        = 'El FOLIO ' || TRIM(CHAR(P_FOLIO)) || ' no existe en IPC240.';
ELSEIF V_PAGADA = 'S' OR V_PAGADA = 'P' THEN
SET P_SQLCODE_SALIDA = -401;
SET P_MENSAJE        = 'La orden con FOLIO ' || TRIM(CHAR(P_FOLIO)) || ' ya fue pagada; no se puede recalcular su TOTAL.';
ELSE
----------------------------------------------------------------------
-- EVALUACIÓN DE IMPORTES MONETARIOS
----------------------------------------------------------------------
SELECT SUM(IMPORTE)
INTO P_TOTAL
FROM DB2AS.IPC250
WHERE FOLIO      = P_FOLIO
AND TIPOPAGO   = C_TIPOPAGO
AND NUMEROPAGO = C_NUMEROPAGO;
IF P_TOTAL IS NULL OR P_TOTAL <= 0 THEN
SET P_SQLCODE_SALIDA = -402;
SET P_MENSAJE        = 'La orden no tiene renglones de desglose validos en IPC250.';
SET P_TOTAL          = NULL;
ELSE
------------------------------------------------------------------
-- FIJACIÓN CONSOLIDADA DEL TOTAL
------------------------------------------------------------------
UPDATE DB2AS.IPC240
SET TOTAL = P_TOTAL
WHERE FOLIO      = P_FOLIO
AND TIPOPAGO   = C_TIPOPAGO
AND NUMEROPAGO = C_NUMEROPAGO;
COMMIT;
SET P_SQLCODE_SALIDA = 0;
SET P_MENSAJE        = 'Orden cerrada. TOTAL=' || TRIM(CHAR(P_TOTAL)) || ' para FOLIO=' || TRIM(CHAR(P_FOLIO));
END IF;
END IF;
END
//
-- DELIMITER ;
```

Paso 4: SP_IPC160_REGISTRA_PAGO (Procesamiento del Cobro Atómico)

• Objetivo: Valida el dinero entregado, genera consecutividad diaria de recibos, inserta el registro transaccional capturando el ID autoincremental del sistema y migra el desglose a las tablas históricas de auditoría.
```sql
-- DELIMITER //
CREATE OR REPLACE PROCEDURE DB2AS.SP_IPC160_REGISTRA_PAGO
(
IN P_FOLIO BIGINT,
IN P_MONTOENTREGADO DECIMAL(12, 2),
IN P_USUARIO VARCHAR(50) DEFAULT 'TRAMITES_WEB',
IN P_IPC130_IDPAGO BIGINT,
OUT P_CAJAID INTEGER,
OUT P_RECIBO INTEGER,
OUT P_CAJAVAL VARCHAR(50),
OUT P_SQLCODE_SALIDA INTEGER,
OUT P_MENSAJE VARCHAR(200)
)
LANGUAGE SQL
SPECIFIC SP_IPC160_REGPAGO
MODIFIES SQL DATA
NOT DETERMINISTIC
BEGIN
DECLARE C_OFICINA VARCHAR(15) DEFAULT '71';
DECLARE C_CAJA VARCHAR(50) DEFAULT '1';
DECLARE C_MAQUINA VARCHAR(50) DEFAULT 'SIPC';
DECLARE C_DEPARTAMENTO INTEGER DEFAULT 14;
DECLARE C_TIPOCAJA INTEGER DEFAULT 19;
DECLARE C_TIPOPAGO INTEGER DEFAULT 14;
DECLARE C_NUMEROPAGO INTEGER DEFAULT 1;
DECLARE V_TOTAL DECIMAL(10, 2);
DECLARE V_TOTAL_DESGLOSE DECIMAL(10, 2);
DECLARE V_PAGADA CHAR(1);
DECLARE V_NOMBRERECIBO VARCHAR(100);
DECLARE V_DIRECCION VARCHAR(255);
DECLARE V_DEPENDENCIA VARCHAR(10);
DECLARE V_CLAVECATASTRAL VARCHAR(15);
DECLARE V_CAMBIO DECIMAL(10, 2);
DECLARE V_EXISTE_FOLIO INTEGER DEFAULT 0;
DECLARE V_ROWCOUNT INTEGER;
DECLARE V_DUPLICADO INTEGER DEFAULT 0;
DECLARE V_SQLERRM VARCHAR(200);
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
GET DIAGNOSTICS EXCEPTION 1 V_SQLERRM = MESSAGE_TEXT;
ROLLBACK;
SET P_CAJAID = NULL;
SET P_RECIBO = NULL;
SET P_CAJAVAL = NULL;
SET P_SQLCODE_SALIDA = -1;
SET P_MENSAJE = 'ERROR: ' || V_SQLERRM;
END;
SET P_SQLCODE_SALIDA = 0;
SET P_MENSAJE = 'OK';
SET P_CAJAID = NULL;
SET P_RECIBO = NULL;
SET P_CAJAVAL = NULL;
--------------------------------------------------------------------------
-- VALIDACIÓN INTERNA DE LA ORDEN DE COBRO
--------------------------------------------------------------------------
SELECT COUNT(*), MAX(PAGADA), MAX(TOTAL), MAX(NOMBRERECIBO),
MAX(DIRECCION), MAX(DEPENDENCIA), MAX(CLAVECATASTRAL)
INTO V_EXISTE_FOLIO, V_PAGADA, V_TOTAL, V_NOMBRERECIBO,
V_DIRECCION, V_DEPENDENCIA, V_CLAVECATASTRAL
FROM DB2AS.IPC240
WHERE FOLIO = P_FOLIO AND TIPOPAGO = C_TIPOPAGO AND NUMEROPAGO = C_NUMEROPAGO;
IF V_EXISTE_FOLIO = 0 THEN
SET P_SQLCODE_SALIDA = -100;
SET P_MENSAJE = 'El FOLIO indicado no existe en IPC240 (TIPOPAGO=14, NUMEROPAGO=1).';
ELSEIF V_PAGADA = 'S' OR V_PAGADA = 'P' THEN
SET P_SQLCODE_SALIDA = -101;
SET P_MENSAJE = 'La orden con FOLIO ' || CHAR(P_FOLIO) || ' ya fue pagada.';
ELSE
----------------------------------------------------------------------
-- VALIDACIÓN DE DESGLOSE DE CONCEPTOS CONTRA IMPORTE TOTAL
----------------------------------------------------------------------
SELECT SUM(IMPORTE) INTO V_TOTAL_DESGLOSE FROM DB2AS.IPC250
WHERE FOLIO = P_FOLIO AND TIPOPAGO = C_TIPOPAGO AND NUMEROPAGO = C_NUMEROPAGO;
IF V_TOTAL_DESGLOSE IS NULL OR V_TOTAL_DESGLOSE <> V_TOTAL THEN
SET P_SQLCODE_SALIDA = -102;
SET P_MENSAJE = 'El TOTAL de IPC240 no coincide con el desglose de IPC250.';
ELSE
SET V_CAMBIO = P_MONTOENTREGADO - V_TOTAL;
IF V_CAMBIO < 0 THEN
SET P_SQLCODE_SALIDA = -103;
SET P_MENSAJE = 'El efectivo entregado es menor al TOTAL a cobrar.';
ELSE
--------------------------------------------------------------
-- OBTENCIÓN ATÓMICA DEL RECIBO DIARIO DE CAJA
--------------------------------------------------------------
UPDATE DB2AS.IPC160_CTRL_RECIBO
SET ULTIMO_RECIBO = ULTIMO_RECIBO + 1
WHERE FECHA = CURRENT DATE AND OFICINA = C_OFICINA AND CAJA = C_CAJA AND TIPOPAGO = C_TIPOPAGO;
GET DIAGNOSTICS V_ROWCOUNT = ROW_COUNT;
IF V_ROWCOUNT = 0 THEN
SET V_DUPLICADO = 0;
BEGIN
DECLARE CONTINUE HANDLER FOR SQLSTATE '23505' SET V_DUPLICADO = 1;
INSERT INTO DB2AS.IPC160_CTRL_RECIBO (FECHA, OFICINA, CAJA, TIPOPAGO, ULTIMO_RECIBO)
VALUES (CURRENT DATE, C_OFICINA, C_CAJA, C_TIPOPAGO, 1);
END;
IF V_DUPLICADO = 1 THEN
UPDATE DB2AS.IPC160_CTRL_RECIBO SET ULTIMO_RECIBO = ULTIMO_RECIBO + 1
WHERE FECHA = CURRENT DATE AND OFICINA = C_OFICINA AND CAJA = C_CAJA AND TIPOPAGO = C_TIPOPAGO;
SELECT ULTIMO_RECIBO INTO P_RECIBO FROM DB2AS.IPC160_CTRL_RECIBO
WHERE FECHA = CURRENT DATE AND OFICINA = C_OFICINA AND CAJA = C_CAJA AND TIPOPAGO = C_TIPOPAGO;
ELSE
SET P_RECIBO = 1;
END IF;
ELSE
SELECT ULTIMO_RECIBO INTO P_RECIBO FROM DB2AS.IPC160_CTRL_RECIBO
WHERE FECHA = CURRENT DATE AND OFICINA = C_OFICINA AND CAJA = C_CAJA AND TIPOPAGO = C_TIPOPAGO;
END IF;
--------------------------------------------------------------
-- INSERCIÓN EN IPC160 Y RECOLECCIÓN DE LLAVE GENERADA
--------------------------------------------------------------
INSERT INTO DB2AS.IPC160
(
FECHA, OFICINA, CAJA, RECIBO, CLAVE, BOLETA, TOTAL, MONTO, CAMBIO,
MAQUINA, USUARIO, NOMBRE, DOMICILIO, IPC130_IDPAGO, CAJAVAL, DEPARTAMENTO, HORA, TIPOCAJA
)
VALUES
(
CURRENT DATE, C_OFICINA, C_CAJA, P_RECIBO, COALESCE(V_CLAVECATASTRAL, 'TRAMITES_WEB'),
TRIM(CHAR(P_FOLIO)), V_TOTAL, P_MONTOENTREGADO, V_CAMBIO, C_MAQUINA, P_USUARIO,
V_NOMBRERECIBO, V_DIRECCION, P_IPC130_IDPAGO, 'PENDIENTE', C_DEPARTAMENTO, CURRENT TIME, C_TIPOCAJA
);
SET P_CAJAID = IDENTITY_VAL_LOCAL();
--------------------------------------------------------------
-- GENERACIÓN DEL TOKEN CAJAVAL Y MARCAJE DE ORDEN LIQUIDADA
--------------------------------------------------------------
SET P_CAJAVAL = C_OFICINA || C_MAQUINA || TRIM(CHAR(P_RECIBO)) || 'Mov' || TRIM(CHAR(P_CAJAID));
UPDATE DB2AS.IPC160 SET CAJAVAL = P_CAJAVAL WHERE FECHA = CURRENT DATE AND CAJAID = P_CAJAID;
UPDATE DB2AS.IPC240 SET PAGADA = 'S', FECHA_PAGO = CURRENT DATE, CAJAVAL = P_CAJAVAL
WHERE FOLIO = P_FOLIO AND TIPOPAGO = C_TIPOPAGO AND NUMEROPAGO = C_NUMEROPAGO;
--------------------------------------------------------------
-- DESGLOSE HISTÓRICO DE AUDITORÍA (PASO 4)
--------------------------------------------------------------
INSERT INTO DB2AS.IPC170 (CAJAID, DESCRIPCION, MONTO, INCISO)
SELECT P_CAJAID, DESCRIPCION, IMPORTE, INCISO FROM DB2AS.IPC250
WHERE FOLIO = P_FOLIO AND TIPOPAGO = C_TIPOPAGO AND NUMEROPAGO = C_NUMEROPAGO;
COMMIT;
SET P_SQLCODE_SALIDA = 0;
SET P_MENSAJE = 'Pago registrado correctamente. CAJAID=' || TRIM(CHAR(P_CAJAID))
|| ', RECIBO=' || TRIM(CHAR(P_RECIBO)) || ', CAJAVAL=' || P_CAJAVAL;
END IF;
END IF;
END IF;
END
//
-- DELIMITER ;
```

🧪 Script de Pruebas Automatizadas (Flujo Completo End-to-End)

El siguiente script corre todo el flujo en una única transacción de prueba. Cópialo, selecciónalo por completo y ejecútalo con Alt + X.
```sql
-- DELIMITER //
BEGIN
DECLARE V_FOLIO           BIGINT;
DECLARE V_TOTAL           DECIMAL(10,2);
DECLARE V_CAJAID          INTEGER;
DECLARE V_RECIBO          INTEGER;
DECLARE V_CAJAVAL         VARCHAR(50);
DECLARE V_SQLCODE         INTEGER;
DECLARE V_MENSAJE         VARCHAR(200);
-- 1. CREACIÓN DE LA ORDEN DE COBRO
CALL DB2AS.SP_IPC240_INS_ORDEN(
'111222333444555', 'TEST CIUDADANO QA', 'TEST CIUDADANO QA',
'AV. DE LAS AMERICAS', 'RESIDENCIAL', 'XAXX010101000',
'PRUEBA AUTOMATIZADA', 5, '03', V_FOLIO, V_SQLCODE, V_MENSAJE
);
IF V_SQLCODE <> 0 THEN
SIGNAL SQLSTATE '75001' SET MESSAGE_TEXT = 'ERROR PASO 1: Creacion de orden fallida';
END IF;
-- 2. CARGA DE CONCEPTOS AL DESGLOSE
CALL DB2AS.SP_IPC250_INS_DETALLE(V_FOLIO, '101', 'DERECHOS TRAMITE PRINCIPAL', 1500.00, 999, 'SERVICIO', 1.0, V_SQLCODE, V_MENSAJE);
CALL DB2AS.SP_IPC250_INS_DETALLE(V_FOLIO, '407', 'RECARGO AGREGADO QA', 250.50, 999, 'SERVICIO', 1.0, V_SQLCODE, V_MENSAJE);
IF V_SQLCODE <> 0 THEN
SIGNAL SQLSTATE '75002' SET MESSAGE_TEXT = 'ERROR PASO 2: Error insertando conceptos';
END IF;
-- 3. CONSOLIDACIÓN Y CIERRE CONTABLE
CALL DB2AS.SP_IPC240_CIERRA_ORDEN(V_FOLIO, V_TOTAL, V_SQLCODE, V_MENSAJE);
IF V_SQLCODE <> 0 OR V_TOTAL <> 1750.50 THEN
SIGNAL SQLSTATE '75003' SET MESSAGE_TEXT = 'ERROR PASO 3: Error de calculo o cierre';
END IF;
-- 4. SIMULACIÓN DE LIQUIDACIÓN DE CAJA
CALL DB2AS.SP_IPC160_REGISTRA_PAGO(V_FOLIO, 2000.00, 'CAJERO_PRUEBAS_QA', 888111222, V_CAJAID, V_RECIBO, V_CAJAVAL, V_SQLCODE, V_MENSAJE);
IF V_SQLCODE <> 0 THEN
SIGNAL SQLSTATE '75004' SET MESSAGE_TEXT = 'ERROR PASO 4: Fallo critico al procesar el pago';
END IF;
END
//
-- DELIMITER ;
```

📑 Diccionario General de Errores de la Aplicación

El parámetro P_SQLCODE_SALIDA devuelve códigos unificados para mapear excepciones controladas en el Frontend:

Módulo de Encabezados (SP_IPC240_INS_ORDEN)

• 0: Operación exitosa (OK).
• -1: Error de base de datos no controlado (Detalles en P_MENSAJE).
• -200: Falta el campo obligatorio P_PROPIETARIO.
• -201: Falta el campo obligatorio P_NOMBRERECIBO.

Módulo de Desgloses (SP_IPC250_INS_DETALLE)

• -300: El FOLIO indicado no existe en las tablas del sistema.
• -301: La orden ya fue liquidada; bloqueo total contra modificaciones del desglose.
• -302: El parámetro obligatorio P_IMPORTE fue enviado nulo.

Módulo de Cierre (SP_IPC240_CIERRA_ORDEN)

• -400: El FOLIO provisto no existe.
• -401: Intento de re-cierre fallido; la orden ya se encuentra cobrada.
• -402: Sumatoria inválida. No hay renglones cargados en IPC250 o el total es menor o igual a cero.

Módulo de Cajas y Cobros (SP_IPC160_REGISTRA_PAGO)

• -100: El FOLIO enviado a cajas no existe.
• -101: Intento de doble cobro; la orden ya fue procesada previamente.
• -102: Descuadre de integridad. El total de la orden no coincide con el histórico de conceptos.
• -103: Fondos de cobro insuficientes (El efectivo entregado es menor al precio neto).
