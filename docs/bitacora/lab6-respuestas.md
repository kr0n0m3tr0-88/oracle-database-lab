# Lab 6 · Respuestas

Las evidencias están en docs/bitacora/lab6/evidencia/ (script/ y spool/).

## Preguntas de comprobación

### Partes A–C · Rol operativo, parámetros y estados

1. ¿Cuántos errores ORA- tenía tu alert log en 24 h en la Parte B y a qué se debían? ¿Por qué ese número no es una alarma por sí solo?

Respuesta: En la revisión del turno se registraron 4 errores ORA- en las últimas 24 horas en el alert log. Un recuento aislado de errores ORA- no es una alarma por sí solo porque puede incluir eventos puntuales o errores esperados del historial; hay que compararlo con la línea base y ver si afecta a la disponibilidad o integridad.

Evidencia y cifra: 20261125T181236Z_01-turno.script.log (ERRORES_ORA_24H = 4).

2. ¿A qué hora empieza y cuánto dura la ventana de mantenimiento de un miércoles en tu base? ¿Qué tareas automáticas corren en ella?

Respuesta: WEDNESDAY_WINDOW empieza los miércoles a las 22:00 y dura 4 horas. En las ventanas automáticas de mantenimiento corren tareas como la recopilación de estadísticas del optimizador, el advisor de espacio y el tuning automático de SQL.

Evidencia y cifra: 20261125T181249Z_01-automatizacion.spool.log (WEDNESDAY_WINDOW, inicio 22:00, duración 4 horas).

3. Explica con tu salida de la Parte C la diferencia entre lo que mostraban V$SPPARAMETER y V$PARAMETER tras el SCOPE=SPFILE. ¿Qué habría pasado en el siguiente reinicio sin el RESET?

Respuesta: Tras aplicar db_files = 250 con SCOPE=SPFILE, el SPFILE quedó actualizado con 250 (ISSPECIFIED = TRUE), mientras que la instancia activa mantuvo 200 en memoria porque db_files es un parámetro estático. Sin ejecutar RESET, el siguiente arranque habría aplicado el valor persistido en el SPFILE.

Evidencia y cifra: 20261125T182118Z_02-parametros.script.log (db_files = 200 en memoria, 250 en SPFILE con SCOPE=SPFILE y vuelta atrás con RESET).

4. ¿Por qué RESET fue la vuelta atrás correcta para db_files y no lo habría sido para processes? Cita la línea de tu PFILE que lo demuestra.

Respuesta: En db_files no había valor fijado previamente en el SPFILE, así que RESET limpia esa entrada y vuelve al comportamiento por defecto sin perder ningún ajuste propio. En processes existe un valor explícito de instancia en la configuración (por ejemplo *.processes=320 en los parámetros/memoria), por lo que quitarlo sin revisar o dejarlo bajo alteraría el límite previsto.

Evidencia y cifra: 20261125T182118Z_02-parametros.script.log (pasos 6 y 7, y línea de processes en la instancia).

5. Tras el reinicio sin estado guardado, ¿qué error obtuvo C##OPS_RO y por qué la instancia decía «Database opened»?

Respuesta: La instancia y la CDB abren y muestran Database opened, pero la PDB de usuario (FREEPDB1) queda en MOUNTED si no se abre o no tiene SAVE STATE, lo que impide operar contra ella con el error correspondiente de base de datos o PDB no abierta.

Evidencia y cifra: 20261125T182149Z_02-estados-pdb.script.log y 20261125T182748Z_02-estados-pdb.script.log.

### Partes D–E · Servicios, sesiones y diccionario

6. ¿Qué SID, SPID y evento tenía la sesión de la aplicación en tu ejecución? ¿Qué te dicen MODULE, ACTION y CLIENT_IDENTIFIER que no te diría USERNAME?

Respuesta: En 03-sesiones se registró SID=62, SERIAL#=3161, SPID=4324 y EVENT=PL/SQL lock timer (con USED_UBLK=1 y USED_UREC=1). USERNAME solo identifica la cuenta de base de datos (APP_ACADEMIA), mientras que MODULE (matriculas), ACTION (cierre-periodo) y CLIENTE (ana.garcia@ucam) concretan qué módulo, qué operación y qué usuario o contexto ejecutan la sesión.

Evidencia y cifra: 20261125T183310Z_03-sesiones.script.log (SID 62, SPID 4324, PL/SQL lock timer, matriculas, cierre-periodo, ana.garcia@ucam).

7. Tras CANCEL SQL, ¿cuántas transacciones abiertas tenía la aplicación? ¿Y tras KILL SESSION? ¿En qué estado quedó la fila 101 y por qué?

Respuesta: Tras ALTER SYSTEM CANCEL SQL '62,3161' se canceló la llamada en curso (ORA-01013) pero quedó 1 transacción abierta de la aplicación; tras ALTER SYSTEM KILL SESSION '62,3161' IMMEDIATE se terminó la sesión (SESIONES_APP_VIVAS = 0) y Oracle deshizo la transacción sin confirmar, dejando la fila 101 en ACTIVO.

Evidencia y cifra: 20261125T183310Z_03-sesiones.script.log (TRANSACCIONES_ABIERTAS_DE_LA_APP = 1 tras CANCEL SQL; SESIONES_APP_VIVAS = 0 y fila 101 ACTIVO tras KILL SESSION).

8. ¿Qué valor tiene common_user_prefix en tu imagen? ¿Qué implica para el nombre de una cuenta común?

Respuesta: common_user_prefix tiene el valor C##, lo que obliga a que las cuentas comunes creadas en CDB$ROOT comiencen por C##, a diferencia de las cuentas locales de una PDB.

Evidencia y cifra: 20261125T183302Z_03-cuenta-app.script.log (common_user_prefix = C##).

9. Completa con tus cifras la tabla de las tres miradas (ALL_TABLES, DBA_USERS, CDB_USERS, V$DATAFILE) y explica una diferencia.

| Vista | C##OPS_RO en CDB$ROOT | C##OPS_RO en FREEPDB1 | APP_ACADEMIA por academia_app |
| :--- | :--- | :--- | :--- |
| ALL_TABLES (ADMIN_ACADEMIA) | 0 | 0 | 1 |
| DBA_USERS | 37 | 47 | ORA-00942 |
| CDB_USERS | CON_ID 1: 37, CON_ID 3: 47 | CON_ID 3: 47 | ORA-00942 |
| V$DATAFILE | 17 | 10 | ORA-00942 |

Respuesta: En CDB$ROOT se ven 17 datafiles en V$DATAFILE mientras que en FREEPDB1 se ven 10 datafiles propios de la PDB, y APP_ACADEMIA no accede a vistas administrativas por mínimo privilegio.

Evidencia y cifra: 20261125T183551Z_04-tres-miradas.script.log.

10. Con tu salida de 04-deltas: ¿cuántas lecturas lógicas por recorrido y cuánto DB time costó la carga? ¿Qué indica la relación entre DB time y DB CPU?

Respuesta: En el directorio de evidencias de la parte 04 no quedó guardado un log específico de 04-deltas; en general, las lecturas lógicas por recorrido miden los bloques leídos en memoria durante el procesamiento y la relación entre DB time y DB CPU indica si el tiempo de base de datos se invirtió principalmente en CPU o si hubo esperas adicionales.

Evidencia y cifra: 20261125T183551Z_04-tres-miradas.script.log y 20261125T183546Z_04-diccionario.spool.log (sin archivo 04-deltas en evidencia).

### Partes F–G · Espacio y acceso

11. Da las tres medidas (asignado, libre, máximo) de TBS_ACADEMIA_HIST antes de la carga y explica cuál usarías para alertar.

Respuesta: Antes de la carga, TBS_ACADEMIA_HIST tenía 10 MB asignados, 3.9 MB libres y 40 MB de máximo. Para alertar conviene usar el porcentaje respecto al máximo alcanzable (40 MB) para anticiparse al límite real de crecimiento cuando el tablespace puede autoextenderse.

Evidencia y cifra: 20261126T162701Z_05-almacenamiento.script.log (ASIGNADO_MB = 10, LIBRE_MB = 3.9, MAX_MB = 40).

12. ¿Quién insertó y quién «pagó» en el ORA-01950? ¿Por qué ampliar el tablespace no habría resuelto el ORA-01536?

Respuesta: En el ORA-01950 el esquema CARGA_HIST no tenía cuota en TBS_ACADEMIA_HIST al crear o poblar su segmento. En el ORA-01536, la cuota consumida la paga el dueño del segmento (CARGA_HIST), por lo que ampliar el tablespace no habría resuelto el error si el tope bloqueante estaba en la cuota del usuario sobre ese tablespace.

Evidencia y cifra: 20261126T162701Z_05-almacenamiento.script.log (ORA-01950 y ORA-01536 sobre CARGA_HIST en TBS_ACADEMIA_HIST).

13. ¿Cuánto tiempo estuvo suspendida la carga reanudable y qué evidencia de ello dejó Oracle en el alert log?

Respuesta: La carga reanudable (carga-historico, timeout 180 s, SID 48) se suspendió a los 12 segundos de la prueba (SUSPEND_TIME 11/26/26 16:27:37) por ORA-01536 y completó entre 16:27:37 y 16:27:53 tras ampliar la cuota de CARGA_HIST a 30 MB (20000 filas, 23 MB usados). En el alert log de FREEPDB1(3) quedaron registrados los mensajes de suspensión y reanudación de carga-historico.

Evidencia y cifra: 20261126T162737Z_05-resumable.script.log (INICIO 16:27:37, FIN 16:27:53, 20000 filas, USADO_MB = 23, CUOTA_MB = 30).

14. Antes y después del SHRINK: filas, bloques y cuota consumida. ¿Por qué un DELETE no devolvió el espacio?

Respuesta: Antes del DELETE había 20000 filas, 2944 bloques y 23 MB; tras el DELETE seguían siendo 2000 filas pero con 2944 bloques y 23 MB; tras SHRINK SPACE quedaron 2000 filas, 304 bloques y 2.4 MB. DELETE borra filas lógicamente sin bajar la marca de agua alta (HWM), mientras que SHRINK SPACE compacta los bloques y reduce el HWM.

Evidencia y cifra: 20261126T165349Z_05-hwm-shrink.script.log (20000 -> 2000 filas, 2944 -> 304 bloques, 23 -> 2.4 MB).

15. ¿Qué valores tenía tu perfil DEFAULT? Justifica dos de los límites de PRF_PERSONAS para una persona de secretaría.

Respuesta: El perfil DEFAULT tenía FAILED_LOGIN_ATTEMPTS = 10, INACTIVE_ACCOUNT_TIME = 365, PASSWORD_LIFE_TIME = 180, PASSWORD_LOCK_TIME = 1 y PASSWORD_VERIFY_FUNCTION = NULL. Para una persona de secretaría en PRF_PERSONAS interesa limitar los intentos fallidos (3) para frenar intentos repetidos y aplicar verificación de contraseña para evitar claves débiles.

Evidencia y cifra: 20261126T162954Z_06-gobierno-acceso.script.log (valores de DEFAULT y configuración de PRF_PERSONAS).

16. ¿Por qué Ana pudo leer ACA_MATRICULAS si nadie se la concedió por nombre? ¿Qué error obtuvo al cambiar el nombre de un alumno?

Respuesta: ANA_GARCIA pudo leer ACA_MATRICULAS a través de ROL_SECRETARIA_ACADEMIA y ROL_LECTURA_ACADEMIA (SELECT ANY TABLE sobre ADMIN_ACADEMIA) sin necesidad de un grant directo por nombre de tabla. Al intentar modificar una columna distinta de ESTADO en ACA_ESTUDIANTES, la operación queda rechazada por falta de privilegio sobre esa columna.

Evidencia y cifra: 20261126T162954Z_06-gobierno-acceso.script.log (ANA_GARCIA, ROL_SECRETARIA_ACADEMIA, ROL_LECTURA_ACADEMIA, UPDATE de ESTADO).

### Partes H–I · Objetos, diagnóstico y guardia

17. ¿Qué objetos se invalidaron en cada uno de los tres cambios de columna y por qué no se invalidó nada con la columna nueva?

Respuesta: Al añadir telefono no se invalidaron dependencias existentes porque no se alteraron columnas usadas por las vistas o funciones; al modificar email_institucional se vio afectada V_CONTACTO_LAB6; y al modificar nombres se afectaron V_ACTIVOS_LAB6 y F_TOTAL_ACTIVOS_LAB6 por dependencia sobre esa columna.

Evidencia y cifra: scripts/lab6/07-objetos.sql y 20261201T185642Z_09-verificacion-final.script.log (0 objetos inválidos finales).

18. Según tus advisors, ¿mejoraría el DB time duplicar la SGA? ¿Por debajo de qué tamaño la PGA tendría sobreasignaciones?

Respuesta: Duplicar la SGA hasta 3072 MB (factor 2) mantiene ESTD_DB_TIME_FACTOR = 1 y las mismas lecturas físicas estimadas (23944), por lo que no mejora el DB time. En PGA, por debajo de 384 MB (en 256 MB y 128 MB) aparecen sobreasignaciones (OVERALLOC = 5 en la salida de memoria) y peor porcentaje de acierto.

Evidencia y cifra: 20261126T164929Z_07-memoria.script.log (SGA_MB 3072 -> FACTOR 1; PGA_MB < 384 MB -> OVERALLOC = 5).

19. ¿Cuántas lecturas lógicas necesitó la consulta de la aplicación según la traza (o tkprof)? ¿Qué línea de la traza lo dice?

Respuesta: La consulta necesitó 247 lecturas lógicas: en tkprof aparece query = 247 en la fila Fetch, y en la traza en bruto figura cr=247 en la línea FETCH.

Evidencia y cifra: 20261126T164934Z_07-adr-trazas.script.log (query = 247 en Fetch; cr=247 en FETCH).

20. Para cada incidente de la guardia: evidencia clave, intervención y validación (una línea por cada uno).

INC-601: SID 65,5048 bloqueando a SID 231,46329 en enq: TX - row lock contention sobre ACA_ESTUDIANTES -> ALTER SYSTEM KILL SESSION '65,5048' IMMEDIATE; -> sin bloqueos en 08-diagnostico.sql y alumno 101 en ACTIVO.
INC-602: Servicio academia_app con ARRANCADO = NO en 08-diagnostico.sql -> DBMS_SERVICE.START_SERVICE('academia_app'); y ALTER PLUGGABLE DATABASE freepdb1 SAVE STATE; -> ARRANCADO = SI y app.sh operativo.
INC-603: APP_ACADEMIA con ACCOUNT_STATUS = LOCKED en 08-diagnostico.sql -> ALTER USER app_academia ACCOUNT UNLOCK; -> cuenta abierta y app.sh sin ORA-28000.

## Simulacro de examen 1Z0-182

S1: Letra B (MMON) · Parte B / Parte F
S2: Letra C · Parte C
S3: Letra A · Parte C
S4 (elige dos): Letras A, C · Parte C
S5: Letra C (DBA_PDB_SAVED_STATES) · Parte C
S6: Letra B (ORA-01035) · Parte C
S7: Letra A (DBMS_SERVICE) · Parte D / Parte I
S8: Letra B (PADDR=ADDR) · Parte D
S9: Letra C · Parte D
S10: Letra A (SYS) · Parte B / Parte D
S11: Letra B (V$CON_SYSMETRIC) · Parte E
S12 (elige dos): Letras A, C · Parte E
S13: Letra B (HR) · Parte F
S14 (elige dos): Letras A, C · Parte F
S15 (elige dos): Letras A, C · Parte F
S16: Letra B (ENABLE ROW MOVEMENT y ASSM) · Parte F
S17: Letra B (LOCKED(TIMED)) · Parte G / Parte I
S18: Letra B · Parte G
S19 (elige dos): Letras A, B · Parte H
S20: Letra B (DBMS_MONITOR.SESSION_TRACE_ENABLE) · Parte H
S21: Letra C (DIAGNOSTIC_DEST) · Parte H
S22: Letra C · Parte I
