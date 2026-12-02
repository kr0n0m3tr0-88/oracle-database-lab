## INC-601 · Bloqueo de fila en ACA_ESTUDIANTES por cierre-periodo

Detección: 2026-12-01 a las 18:52 UTC; aviso de Ana García de secretaría por ticket INC-601 al quedarse colgada la pantalla al guardar la ficha del alumno 101 en FREEPDB1.

Impacto: Secretaría no puede guardar la ficha del alumno 101; la sesión SID 231 (SERIAL# 46329, ANA_GARCIA, módulo secretaria, acción ficha-alumno) queda bloqueada esperando desde las 18:52 UTC hasta la intervención.

Diagnóstico: En 08-diagnostico.sql (18:52:40Z), bloque 1: SID 231 espera en enq: TX - row lock contention bloqueada por SID 65 (SERIAL# 5048, APP_ACADEMIA, módulo matriculas, acción cierre-periodo, evento PL/SQL lock timer). Bloque 2: fila en ACA_ESTUDIANTES, archivo 1024, bloque 780, fila 5. Bloque 3: SID 65 tiene TX con LMODE=6 y BLOCK=1; SID 231 pide el TX con REQUEST=6. Bloque 4: USED_UBLK=1 y USED_UREC=1. Bloque 5: ASH registra las esperas de SID 231 sobre SID 65.

Causa raíz: La sesión SID 65 de APP_ACADEMIA (cierre-periodo) mantuvo abierta una transacción con bloqueo exclusivo de fila TX modo 6 sin confirmar ni deshacer.

Intervención: ALTER SYSTEM KILL SESSION '65,5048' IMMEDIATE;. Es la mínima necesaria porque termina únicamente la sesión bloqueadora y deshace 1 bloque y 1 registro de undo, sin cortar la sesión de secretaría ni reiniciar la instancia.

Validación: Comprobación con 08-diagnostico.sql sin bloqueos activos, consulta del alumno 101 en estado ACTIVO y ejecución de 06-app-sigue.sql.

Acción preventiva: Revisar el control de transacciones y commits en el proceso cierre-periodo y vigilar bloqueos TX con 08-diagnostico.sql.

## INC-602 · Servicio academia_app detenido en FREEPDB1

Detección: 2026-12-01 a las 18:53 UTC; aviso del equipo de matrículas por ticket INC-602 con error ORA-12514 al intentar conectar.

Impacto: Ninguna instancia de la aplicación que utiliza el servicio academia_app puede conectar desde las 18:53 UTC hasta que el servicio vuelve a arrancarse.

Diagnóstico: En 08-diagnostico.sql (18:53:58Z), bloque 6: CON_ID 3, academia_app figura con ARRANCADO = NO, mientras que FREEPDB1 continúa con ARRANCADO = SI.

Causa raíz: El servicio academia_app en FREEPDB1 estaba detenido aunque la instancia y la PDB permanecían abiertas, provocando el rechazo de conexiones con ORA-12514.

Intervención: EXEC DBMS_SERVICE.START_SERVICE('academia_app'); y ALTER PLUGGABLE DATABASE freepdb1 SAVE STATE; en FREEPDB1. Es la mínima necesaria porque arranca solo el servicio afectado y conserva el estado de la PDB sin reiniciar toda la base.

Validación: Comprobación en 08-diagnostico.sql (18:54:32Z) de que academia_app pasa a ARRANCADO = SI y ejecución de 06-app-sigue.sql con respuesta correcta (17600 estudiantes).

Acción preventiva: Comprobar el estado ARRANCADO de los servicios y SAVE STATE de FREEPDB1 antes de asumir que la base está caída ante un ORA-12514.

## INC-603 · Usuario APP_ACADEMIA bloqueado

Detección: 2026-12-01 a las 18:54 UTC; aviso del equipo de matrículas por ticket INC-603 con error ORA-28000 tras el despliegue y la nota del script trimestral de bajas.

Impacto: La aplicación no puede iniciar sesión con APP_ACADEMIA por ORA-28000 desde las 18:54 UTC hasta el desbloqueo de la cuenta.

Diagnóstico: En 08-diagnostico.sql (18:54:57Z), bloque 7: CON_ID 3, APP_ACADEMIA figura con ACCOUNT_STATUS = LOCKED, BLOQUEO = 2026-12-01 18:54, PROFILE = DEFAULT e INTENTOS_PERMITIDOS = 10. Al ser LOCKED y no LOCKED(TIMED), el bloqueo fue manual o por script y no por agotamiento de intentos fallidos.

Causa raíz: La cuenta APP_ACADEMIA quedó en estado LOCKED en FREEPDB1 durante la tarea asociada al script trimestral de bajas, sin cambio de contraseña ni fallos de autenticación.

Intervención: ALTER USER app_academia ACCOUNT UNLOCK; en FREEPDB1. Es la mínima necesaria porque desbloquea la cuenta sin alterar su contraseña ni su perfil.

Validación: Comprobación en 08-diagnostico.sql (18:55:21Z) de que APP_ACADEMIA ya no aparece bloqueada y ejecución de 06-app-sigue.sql sin error ORA-28000.

Acción preventiva: Revisar que los scripts periódicos (como el de bajas trimestrales) no bloqueen la cuenta de aplicación y revisar ACCOUNT_STATUS en 08-diagnostico.sql ante cualquier ORA-28000.
