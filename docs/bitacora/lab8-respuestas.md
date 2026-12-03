## C01

1. Saldos antes → después: 501: 1000 → 900 €, 502: 1000 → 1100 €, 503: 0 → 0 €. ROLLBACK TO SAVEPOINT deshace solo lo que pasó después del punto de guardado. En el arreglo, revierte el intento de cobrar la comisión y conserva la transferencia de 100 €. La transacción sigue abierta porque el rollback parcial no la termina. El COMMIT posterior confirma el pago.

2. Bloqueos: S2 ya estaba esperando a que terminara la transacción de S1 y siguió en esa espera. S3 llegó después del rollback parcial y pudo bloquear la 502 porque la fila ya estaba libre. La tabla seguía con un bloqueo TM Row Exclusive (RX, modo 3). SHARE NOWAIT es incompatible con RX y por eso devolvió ORA-00054 al instante. ROW SHARE sí es compatible con RX.

## C02

1. Bloqueaba la sesión de Ana (pantalla-ana, SID 177). En la captura llevaba 25 segundos en INACTIVE, con una transacción abierta. Tres sesiones esperaban con el evento enq: TX - row lock contention.

2. Subir el aislamiento no libera el bloqueo de escritura. Reiniciar lo libera al deshacer la transacción, pero interrumpe a todos y el problema puede repetirse si la aplicación vuelve a dejar una transacción abierta. MAX_IDLE_BLOCKER_TIME hace que Oracle termine una sesión que lleva demasiado tiempo inactiva mientras bloquea a otra. En el laboratorio se configuró en 5 minutos.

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

## C14

1. READ COMMITTED → DIFERENCIA=500. Cada consulta ve una foto consistente de cuando empezó. Otra sesión confirmó un ingreso de 500 entre las dos consultas, así que solo la segunda lo vio. SERIALIZABLE y READ ONLY → DIFERENCIA=0. Las dos consultas usan la misma foto, tomada al inicio de la transacción.

2. El UPDATE dio ORA-01456 porque READ ONLY prohíbe escribir. Cuanto más dura la transacción, más tiempo necesita Oracle conservar el undo para reconstruir esa foto. Si se reutiliza el undo que una consulta aún necesita, puede fallar con ORA-01555: snapshot too old.
