## C01

1. Bloqueaba la sesión de Ana (pantalla-ana, SID 177). En la captura llevaba 25 segundos en INACTIVE, con una transacción abierta. Tres sesiones esperaban con el evento enq: TX - row lock contention.

2. Subir el aislamiento no libera el bloqueo de escritura. Reiniciar lo libera al deshacer la transacción, pero interrumpe a todos y el problema puede repetirse si la aplicación vuelve a dejar una transacción abierta. MAX_IDLE_BLOCKER_TIME hace que Oracle termine una sesión que lleva demasiado tiempo inactiva mientras bloquea a otra. En el laboratorio se configuró en 5 minutos.

La validación confirmó tres transferencias de 5 € y saldo final de 1015 €.

## C02

En el grafo, la sesión 211 tenía en X el recurso TX-00080015-00000285 y la 219 esperaba ese recurso en X. Para TX-0006000E-00000275 ocurría lo inverso. Oracle deshizo la sentencia que recibió ORA-00060. La aplicación conserva la responsabilidad de cerrar la transacción. Tomar los bloqueos en el mismo orden impide que cada sesión retenga el recurso que espera la otra.

## C03

1. En 26ai, el DELETE esperaba con el evento enq: TX - row lock contention y pedía un bloqueo TX en modo compartido (REQUEST = 4, S). ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, la tabla hija.

2. Antes del índice, el DELETE seguía bloqueado tras 12 s en la captura. Con el índice tardó 0,01 s. Se creó con ONLINE para permitir que continuaran los INSERT, UPDATE y DELETE durante la construcción. La creación aún podía esperar a que terminaran transacciones abiertas.

## C04

1. Saldo esperado: 1300 €. Saldo obtenido: 1100 €. Se perdieron dos ingresos de 100 €.

I1 lee 1000 → calcula 1100
I2 lee 1000 → calcula 1100
I3 lee 1000 → calcula 1100
I1 escribe 1100 y confirma
I2 escribe 1100 y confirma
I3 escribe 1100 y confirma

Los tres calcularon sobre el mismo saldo inicial. Cada escritura guardó 1100 como saldo absoluto.

2. Qué ganas y qué pierdes con cada opción

| Opción | Qué ganas | Qué pierdes |
|---|---|---|
| SELECT ... FOR UPDATE | Puedes leer el saldo y tomar decisiones con la fila protegida hasta confirmar. | Bloqueas desde la lectura. Las demás escrituras pueden esperar mientras haces el cálculo. |
| UPDATE ... SET saldo = saldo + :importe | Una sola sentencia aplica el ingreso sobre el saldo vigente. Es lo más directo para sumar. | Si la operación necesita leer el saldo y tomar decisiones complejas antes de escribir, la suma por sí sola no cubre esa lógica. |
| Control optimista con versión | Lees sin bloquear la fila. Al actualizar, compruebas la versión leída y la incrementas. | Requiere una columna de versión y gestionar conflictos. Si se actualizan cero filas, toca releer y reintentar o avisar. |

## C09

1. Bloqueaba el primer cobrador, SID 69, con MODULE = L8-C09 y ACTION = cobros. Estaba INACTIVE y mantenía PAGO_PENDIENTE en modo Row Exclusive (LOCKED_MODE = 3, RX). DDL_LOCK_TIMEOUT valía 0 segundos, así que el ALTER TABLE falló al instante.

2. El segundo cobrador cogió los pagos 3, 4, 5 y 6. Con DDL_LOCK_TIMEOUT = 60, el ALTER TABLE tardó 5,09 s y se ejecutó al liberarse el bloqueo.
   - NOWAIT falla al instante si encuentra el recurso bloqueado.
   - WAIT n espera hasta n segundos para conseguir el bloqueo.
   - SKIP LOCKED salta las filas bloqueadas y devuelve las que puede bloquear.

## C13

1. Saldos antes → después: 501: 1000 → 900 €, 502: 1000 → 1100 €, 503: 0 → 0 €. ROLLBACK TO SAVEPOINT deshace solo lo que pasó después del punto de guardado. En el arreglo, revierte el intento de cobrar la comisión y conserva la transferencia de 100 €. La transacción sigue abierta porque el rollback parcial no la termina. El COMMIT posterior confirma el pago.

2. Bloqueos: S2 ya estaba esperando a que terminara la transacción de S1 y siguió en esa espera. S3 llegó después del rollback parcial y pudo bloquear la 502 porque la fila ya estaba libre. La tabla seguía con un bloqueo TM Row Exclusive (RX, modo 3). SHARE NOWAIT es incompatible con RX y por eso devolvió ORA-00054 al instante. ROW SHARE sí es compatible con RX.

## C14

1. READ COMMITTED → DIFERENCIA=500. Cada consulta ve una foto consistente de cuando empezó. Otra sesión confirmó un ingreso de 500 entre las dos consultas, así que solo la segunda lo vio. SERIALIZABLE y READ ONLY → DIFERENCIA=0. Las dos consultas usan la misma foto, tomada al inicio de la transacción.

2. El UPDATE dio ORA-01456 porque READ ONLY prohíbe escribir. Cuanto más dura la transacción, más tiempo necesita Oracle conservar el undo para reconstruir esa foto. Si se reutiliza el undo que una consulta aún necesita, puede fallar con ORA-01555: snapshot too old.

## C05

1. UNDO_L8 tenía 10 MB, AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 s. El informe falló en el segundo 20,5 de la traza. En el intervalo del fallo, V$UNDOSTAT mostró MAXQUERYLEN = 0 (la métrica de duración de la consulta más larga no reflejó el tiempo del informe) y SSOLDERRCNT = 1 (un ORA-01555).

2. El lector sufre el error y el escritor genera la presión sobre el undo. Los cambios y commits del escritor hacen que, con tan poco espacio, Oracle reutilice el undo que el informe todavía necesita para reconstruir su foto. RETENTION GUARANTEE protege ese undo hasta que expire. Si se agota el espacio, pueden fallar las escrituras con ORA-30036.

## C06

1. La carga de 200.000 filas usó 5651 bloques de undo (USED_UBLK), unos 44,1 MB, en la ejecución que terminó bien. Cuando falló con ORA-30036, UNDO_L8 tenía 10 MB y no podía crecer.

2. Con un COMMIT por lote, cada lote sería atómico por separado. Si falla el tercero, puedes revertirlo, pero los dos primeros ya quedan confirmados. Lo aceptaría si el negocio admite resultados parciales y la carga puede reanudarse sin duplicar ni volver a aplicar cambios. Si la carga debe ser todo o nada, mantendría una sola transacción.

## C12

1. Tras el arranque, la cuenta 1 quedó en 1111 porque su cambio se confirmó con COMMIT antes de la caída. La cuenta 2 volvió a 1000 porque su cambio quedó sin confirmar. La consulta de validación mostró los saldos y el alert log registró la recuperación.

16:50:12 Started redo application at
16:50:12 Completed redo application of 46.23MB
16:50:13 Completed crash recovery at

2. El roll forward reaplica el redo desde el último checkpoint, incluidos cambios de transacciones que quedaron abiertas. El rollback usa el undo para deshacer los cambios sin confirmar. Los archivos de datos seguían intactos y Oracle tenía el redo y el undo necesarios para recuperarse automáticamente al arrancar. Por eso no hizo falta restaurar una copia.

## C15

1. SCN 4254735. La cuenta 77 tenía 20 filas antes del borrado y 0 después. AS OF SCN permitió recuperar las 20. Podías recuperarlas mientras siguiera disponible el undo necesario para reconstruir ese SCN. UNDO_RETENTION = 900 s era un objetivo de 15 minutos, sin un plazo garantizado.

2. La carga en la tabla temporal generó 124 856 bytes de redo con TEMP_UNDO_ENABLED = FALSE y 280 bytes con TRUE. Tras cambiar UNDO_TABLESPACE, los 10 segmentos del antiguo UNDOTBS1 quedaron OFFLINE y los 10 del nuevo UNDO_L8B quedaron ONLINE.

## Incidente 1 · INC-803

El DELETE de la cuenta 10152 quedó esperando. `t8 bloqueos` mostró la sesión 63 (`bajas`) en `enq: TX - row lock contention` sobre MOVIMIENTO, bloqueada por la sesión 225 (`cafeteria`), inactiva con una inserción abierta. `t8 locks MOVIMIENTO` mostró el bloqueo RX de la cafetería y `t8 fk U8` identificó la FK sin índice.

Se ejecutó `ALTER SYSTEM KILL SESSION '225,37607' IMMEDIATE` en FREEPDB1 para revertir la inserción de prueba. El DELETE pendiente pudo confirmar. Después se ejecutó `CREATE INDEX u8.ix_mov_cuenta ON u8.movimiento (id_cuenta) ONLINE`. El índice evita que una baja tenga que comprobar la FK sin un acceso por ID_CUENTA. Consume espacio y añade mantenimiento a las escrituras. La construcción en línea admite DML concurrente y puede esperar a que terminen transacciones previas.

[Verificación con índice, cero esperas y cuenta borrada](lab8/evidencia/incidentes/20261203T165438Z_INC-803_verificar.txt)

## Incidente 2 · INC-808

La vista devolvía 0 clientes para el veto PREMIUM. En la rama D del PB-8, el problema es que `NOT IN` incluye una comparación con NULL y el filtro descarta el resultado UNKNOWN. Se redefinió la vista:

```sql
CREATE OR REPLACE VIEW u8.v_campana AS
SELECT c.id_cliente, c.nombre
FROM u8.cliente c
WHERE c.segmento IS NOT NULL
  AND NOT EXISTS (
    SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento
  );
```

`NOT EXISTS` comprueba si hay una coincidencia. El NULL del veto no coincide con ningún segmento. El filtro explícito excluye clientes sin segmento. Una prueba con un NULL en la lista de vetos cubre esta regresión y requiere mantener un dato de prueba adicional.

[Verificación con 1200 clientes y el NULL conservado](lab8/evidencia/incidentes/20261203T165720Z_INC-808_verificar.txt)

## Reflexión

C04 ilustra un riesgo en aplicaciones que leen un saldo y más tarde escriben un valor calculado. Los tres ingresos concurrentes dejaron 1100 € en vez de 1300 €. Para una suma, aplicaría el incremento en una sola sentencia. Si tuviera que validar varios datos antes de guardar, protegería la lectura con un bloqueo de fila o comprobaría la versión al escribir.
