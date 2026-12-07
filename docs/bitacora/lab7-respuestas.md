# Laboratorio 7 · Respuestas · E088

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

Lab 7 · Oracle Performance Tuning (E088)
Estudiante: Carlos (E088)
Usuario de GitHub: kr0n0m3tr0-88
Asignatura: Administración de Bases de Datos - UCAM
Parte B · 6.1 Fundamentos del rendimiento
Caso C01 · Black Friday: más sesiones no es más rendimiento

1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C01_<fase>.txt
Respuesta: Con 1 sesión obtuve 3,6 llamadas/s y un p95 de 249,8 ms; con 2 sesiones, 7,3 llamadas/s y un p95 de 368 ms (frente a los 1609 ms de 8 sesiones); y con 8 sesiones, 7,6 llamadas/s y un p95 de 1608,9 ms. Recomiendo 2 sesiones en el pool porque iguala prácticamente el rendimiento de 8 sesiones (7,3 frente a 7,6 llamadas/s) reduciendo drásticamente la latencia p95 (de 1609 ms a 368 ms) al ajustarse a la capacidad real de CPU (CPU_COUNT = 2) en Oracle Free sin generar cola.

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C01_diagnosticar.txt
Respuesta: Con 8 sesiones domina el evento resmgr:cpu quantum, con 244 de las 316 muestras de ASH (77,2 %, frente a 72 muestras o 22,8 % en ON CPU y un AAS de 7,6). En Oracle Free significa que la carga supera el límite de 2 CPU (CPU_COUNT = 2) impuesto por el gestor de recursos, por lo que las sesiones no ejecutan más rápido sino que esperan turno de CPU en cola.

3. Comprueba la ley de Little (N = X * R) con tus tres medidas.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C01_observar.txt
Respuesta: Comprobando la ley de Little ($N = X \cdot R$, convirtiendo la latencia media MS_MEDIO de milisegundos a segundos):Para 1 sesión (C01_N1): $N = 3,6 \times 0,2663 = 0,96 \approx 1,0$ sesión activa (CONCURRENCIA_LITTLE = 1.0).Para 2 sesiones (C01_N2): $N = 7,3 \times 0,2714 = 1,98 \approx 2,0$ sesiones activas (CONCURRENCIA_LITTLE = 2.0).Para 8 sesiones (C01_N8): $N = 7,6 \times 1,0263 = 7,80 \approx 7,8$ sesiones activas (CONCURRENCIA_LITTLE = 7.8), confirmando que al saturar las 2 CPU el throughput apenas pasa de 7,3 a 7,6 llamadas/s mientras la latencia media se multiplica casi por cuatro (de 271,4 ms a 1026,3 ms).
Parte C · 6.2 Procesamiento de operaciones
Caso C03 · La web concatena literales: tormenta de hard parse

4. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C03_<fase>.txt
Respuesta: Para las 5000 llamadas de ficha de cliente:
Con literales (LITERAL): 5065 análisis completos (hard parses), 3850 ms en total (0,77 ms por ficha; de los cuales 3300 ms o el 86 % fueron de análisis).
Con variables de enlace (BIND): 29 hard parses, 280 ms en total (0,056 ms por ficha, casi 14 veces más rápido) y un único cursor reutilizado en la shared pool.
Con CURSOR_SHARING = FORCE (FORCE): 28 hard parses, 460 ms en total (0,092 ms por ficha), reescribiendo el literal a :"SYS_B_0".

5. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C03_<fase>.txt
Respuesta: CURSOR_SHARING = FORCE es solo un parche temporal porque sustituye todos los literales por variables del sistema (:"SYS_B_0"), incluyendo aquellos que aportan información de selectividad al optimizador (como columnas sesgadas o con histogramas), sigue obligando a Oracle a reescribir cada sentencia (460 ms frente a 280 ms con variables reales) y oculta el defecto de diseño en la aplicación. En V$SQL se detecta porque aparecen cientos o miles de SQL_ID distintos con EXECUTIONS = 1 (en mi caso 829 cursores distintos de 1 ejecución, ocupando 21 743 KB) que comparten exactamente la misma FORCE_MATCHING_SIGNATURE (14573098645096361820), demostrando que el texto es idéntico salvo los literales.
Caso C04 · El informe mensual se desborda a TEMP

6. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C04_<fase>.txt
Respuesta: Con el escenario legado (LEGADO, 1 000 000 de filas), el informe tardó 3750 ms, escribió 5456 bloques y leyó 5456 bloques en TEMP (unos 42,6-43,0 MB) ejecutándose en 1 pasada a disco (1 PASS, necesitando ~48,0 MB óptimos pero usando solo 1016 KB por sort_area_size = 1048576). Al eliminar el disparador T6.C04_LEGADO y pasar a política automática (AUTO), el informe completo bajó a 1210 ms con 0 bloques escritos/leídos en TEMP (OPTIMAL, ~63,7 MB óptimos), y el informe de 100 filas (AUTO_TOP100) tardó 130 ms con 0 bloques en TEMP (OPTIMAL). El disparador T6.C04_LEGADO se ejecutaba AFTER LOGON ON t6_inf.SCHEMA forzando workarea_size_policy = MANUAL y sort_area_size = 1048576 (1 MB), impidiendo usar la PGA automática de la instancia.

7. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C04_observar.txt
Respuesta: Porque al pedir solo las 100 primeras filas (AUTO_TOP100), Oracle puede aplicar una ordenación TOP-N (SORT ORDER BY STOPKEY) reteniendo únicamente el top de filas en lugar de materializar y ordenar todas las filas en un bloque grande de memoria, requiriendo apenas ~0,0 MB óptimos frente a los 63,7 MB óptimos del informe completo (o los ~48,0 MB óptimos del escenario legado con 1 000 000 de filas).
Parte D · 6.3 Optimización y planes de ejecución
Caso C07 · EXPLAIN PLAN dice índice; la ejecución real recorre la tabla

8. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C07_diagnosticar.txt
Respuesta: En el plan real de ejecución (DBMS_XPLAN.DISPLAY_CURSOR, SQL_ID 0dbx7196jdajy, operación Id 2 TABLE ACCESS FULL sobre PEDIDO) el predicado es:filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
Sale de que la columna CODIGO_POSTAL está definida como carácter/texto mientras que la variable de enlace :B1 se envía como NUMBER (Peeked Binds: :B1 (NUMBER): 30038). Para poder comparar ambos lados en CODIGO_POSTAL = :B1, Oracle aplica una conversión implícita TO_NUMBER sobre la columna CODIGO_POSTAL, lo que impide usar el índice IX_T6_PED_CP mediante INDEX RANGE SCAN y obliga a hacer un TABLE ACCESS FULL.
9. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

Evidencia: docs/bitacora/lab7/evidencia/casos/..._C07_<fase>.txt
Respuesta: En V1 (0dbx7196jdajy, plan 2571571058 con TABLE ACCESS FULL), tuve 5227 lecturas por ejecución (GETS_EJEC = 5227, con MS_EJEC = 78.15 ms) y una latencia p95 de 71.7 ms en la primera tanda (72.2 ms frente a .8 ms en la validación final). En V2 (53mx77snb43uw, plan 2982358210 con INDEX RANGE SCAN sobre IX_T6_PED_CP), bajó a 107 lecturas por búsqueda frente a 5227 en V1, y la latencia p95 bajó a .8 ms frente a 72.2 ms. EXPLAIN PLAN no lo vio porque no ejecuta la sentencia ni evalúa el tipo de dato real de la variable bind en tiempo de ejecución (trata la variable como texto en su estimación estática y predice INDEX RANGE SCAN con coste 94).
Caso C08 · El optimizador cree 3 filas y son 56 (E-Rows frente a A-Rows)

10. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C08_<fase>.txt
Respuesta: Antes de crear el grupo de columnas (CIUDAD, COMUNIDAD) en T6.CLIENTE, la estimación era de 3 filas (E-Rows = 3) frente a 56 filas reales (A-Rows = 56, y 599 filas devueltas en total frente a las 28 estimadas en el join). Tras crear la extensión SYS_STUBJHRJ63BYYQ61EBQAQU2TM_ y recoger estadísticas, la estimación pasa a 50 filas (E-Rows = 50, y 496 en el join) frente a las 56 reales. Se separan por primera vez en la operación Id 3 (TABLE ACCESS BY INDEX ROWID BATCHED sobre CLIENTE con filter("C"."COMUNIDAD"='COM09')), donde E-Rows = 3 y A-Rows = 56 (Starts = 1).

11. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C08_entender.txt
Respuesta: Porque CIUDAD y COMUNIDAD están correlacionadas (MAX_COMUNIDADES_POR_CIUDAD = 1, cada ciudad pertenece a una única comunidad), pero sin estadísticas extendidas el optimizador asume independencia estadística y multiplica las selectividades por separado (100 000 × 1/2 000 × 1/17 ≈ 2,9 filas), subestimando fuertemente el resultado real (56 clientes).
Parte E · 6.4 Índices, estadísticas y selectividad
Caso C12 · Tras la carga nocturna el plan se equivoca (estadísticas obsoletas)

12. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C12_<fase>.txt
Respuesta: En CARRITO, antes de recoger estadísticas la tabla marcaba NUM_ROWS = 100 (STALE = YES, 200 000 inserciones desde la última recogida) frente a 200 100 filas reales, usando NESTED LOOPS (plan 3942147839, E-Rows = 100 frente a A-Rows = 200K) con 212 399 lecturas lógicas (212K buffers). Tras ejecutar DBMS_STATS.GATHER_TABLE_STATS('T6', 'CARRITO', no_invalidate => FALSE), las estadísticas reflejan 200 100 filas (STALE = NO), el plan pasa a HASH JOIN (plan 582079594, E-Rows = 200K y A-Rows = 200K) y las lecturas lógicas bajan a 5925 (5907 buffers en la ejecución medida).

13. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C12_observar.txt
Respuesta: La tarea automática (auto optimizer stats collection, con STALE_PERCENT = 10) solo corre en las ventanas de mantenimiento programadas (por ejemplo, MONDAY_WINDOW a partir de las 22:00 con duración de 4:00:00, o SUNDAY_WINDOW), por lo que si una carga nocturna ocurre fuera o después de esa ventana (como a las 3:00 de la madrugada) el informe de primera hora se ejecuta con estadísticas obsoletas. Según el runbook RB-2, debe recoger estadísticas el propio proceso o job que realiza la carga (DBMS_STATS.GATHER_TABLE_STATS) justo al terminar la carga y antes de que arranquen las consultas del día.
Caso C13 · Cambiar estadísticas con red: pendientes, publicar, restaurar y bloquear

14. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C13_<fase>.txt
Respuesta: En T6.PEDIDO (tras actualizar 135 277 filas a estado = 'E', con 185 277 reales frente a 250 000 estimadas sin histograma), seguí este ciclo:
Pendientes: puse PUBLISH = FALSE (DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'PUBLISH', 'FALSE')) y recogí estadísticas con histograma en ESTADO (SIZE 254). Se comprueba con DBA_TAB_PENDING_STATS (frente a DBA_TAB_STATISTICS, que mantiene las publicadas anteriores).
Probar: activé optimizer_use_pending_statistics = TRUE en la sesión y ejecuté EXPLAIN PLAN para estado = 'E', obteniendo 185 277 filas estimadas (coincidiendo con las reales). Se comprueba con PLAN_TABLE (y/o DBMS_XPLAN.DISPLAY / V$SQL en la sesión de prueba).
Publicar: ejecuté DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'PEDIDO') y devolví PUBLISH a TRUE (STALE_STATS = NO, con histograma FREQUENCY en ESTADO). Se comprueba en DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS (y verificando que ya no queden filas en DBA_TAB_PENDING_STATS).
Restaurar: consulté el historial (31 días de retención) y restauré con DBMS_STATS.RESTORE_TABLE_STATS('T6', 'PEDIDO', SYSTIMESTAMP - INTERVAL '60' SECOND, no_invalidate => FALSE), volviendo ESTADO a HISTOGRAM = NONE. Se comprueba con DBA_TAB_STATS_HISTORY y DBA_TAB_COL_STATISTICS.
Bloquear: bloqueé con DBMS_STATS.LOCK_TABLE_STATS('T6', 'PEDIDO') (STATTYPE_LOCKED = ALL) y luego desbloqueé con UNLOCK_TABLE_STATS. Se comprueba con DBA_TAB_STATISTICS (STATTYPE_LOCKED).

15. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C13_observar.txt
Respuesta: Al ejecutar DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO') con las estadísticas bloqueadas (STATTYPE_LOCKED = ALL), obtuve el error ORA-20005: object statistics are locked (stattype = ALL). Si realmente hace falta recoger estadísticas sobre una tabla bloqueada, se puede desbloquear primero con DBMS_STATS.UNLOCK_TABLE_STATS (y volver a bloquear después si procede) o forzar la recogida pasando force => TRUE en DBMS_STATS.GATHER_TABLE_STATS como decisión consciente.
Caso C14 · Un índice nuevo sin riesgo: invisible, probar, publicar y medir

16. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C14_<fase>.txt
Respuesta: Antes de crear IX_T6_C14_PEND (TABLE ACCESS FULL sobre PEDIDO), cada apertura del panel requería 5260 lecturas lógicas y 30.6 ms (para 2056 filas reales frente a 23135 estimadas). Tras crear el índice compuesto (estado, canal, fecha_pedido) en estado INVISIBLE y publicarlo como VISIBLE, bajó a 118 lecturas lógicas y .42 ms por apertura (116 buffers en la prueba de sesión). Para probarlo sin que lo viera nadie más, creé el índice con INVISIBLE y activé ALTER SESSION SET optimizer_use_invisible_indexes = TRUE; únicamente en mi sesión de prueba (dejándolo después a FALSE antes de hacerlo VISIBLE para el resto).

17. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C14_observar.txt
Respuesta: Al cambiar el canal de 20 000 pedidos, el redo generado fue 10403 KB tanto con el índice INVISIBLE como con el índice VISIBLE (frente a 9007 KB sin mantener el índice). Esto demuestra que un índice INVISIBLE no es utilizado por el optimizador en las consultas, pero sigue manteniéndose en cada operación DML (INSERT, UPDATE, DELETE) con el mismo coste de escritura y redo que si estuviera VISIBLE.
Parte F · 6.5 Observabilidad y metodología de tuning
Caso C17 · INC-604 de principio a fin: AWR, ASH, ADDM y un solo cambio

18. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C17_<fase>.txt
Respuesta: El SLI es la latencia de búsqueda de código postal (P95_MS) y el SLO exige p95 < 20 ms. Con C17_V1 (2806 llamadas a 7.8 llamadas/s/sesión) el P95_MS era 110.2 ms (INCUMPLE (< 20)), y tras pasar a C17_V2 (33621 búsquedas en la validación final, frente a 2806) el p95 bajó a .46 ms (.48 ms y .47 ms en las pruebas anteriores), cumpliendo el SLO holgadamente. Para el intervalo inicial de C17_V1 usé las instantáneas AWR SNAP_ID 20 (01:52:20) y SNAP_ID 21 (01:54:22).

19. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C17_<fase>.txt
Respuesta: ASH mostró que la actividad de C17_V1 se concentraba en ON CPU (206 muestras) y resmgr:cpu quantum (37 muestras en 0dbx7196jdajy y 64 en 4hyvggxmf6usw). AWR (deltas del intervalo 20 → 21) cuantificó que 0dbx7196jdajy (SELECT /*+ t6_cp_v1 */ ..., plan 2571571058) acumuló 2731 ejecuciones, 234.9 s y 5134 lecturas lógicas por ejecución (GETS_POR_EJEC = 5134, MS_POR_EJEC = 86.01 ms). ADDM señaló Top SQL Statements (2.08 sesiones activas, 82.76 % de actividad, recomendando SQL Tuning Advisor sobre 0dbx7196jdajy) y Resource Manager CPU Throttling (.82 sesiones activas, 32.89 %). Sin embargo, ASH, AWR y ADDM por sí solos no explican el motivo de las 5134 lecturas ni el TABLE ACCESS FULL: solo el plan real con predicados revela filter(TO_NUMBER("CODIGO_POSTAL")=:B1) por pasar P_CP como NUMBER frente a una columna VARCHAR2. El ÚNICO cambio aplicado fue cambiar la llamada en la web a APP.BUSCAR_CP_V2(TO_CHAR(:cp)) (con argumento P_CP de tipo VARCHAR2), logrando plan 2982358210 (INDEX RANGE SCAN sobre IX_T6_PED_CP) y 108 lecturas por ejecución.
Caso C18 · El plan bueno no se pierde: SQL Plan Management

20. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C18_<fase>.txt
Respuesta: En la consulta SELECT /* t6_c18_pendientes */ COUNT(*), SUM(importe), MAX(fecha_pedido) FROM t6.pedido WHERE estado = 'P' (SQL_ID 8hn59jfgw00y7), el lunes (con histograma en ESTADO) usó el PLAN_HASH_VALUE 1767728868 (INDEX RANGE SCAN sobre IX_T6_PED_ESTADO) con 196 lecturas/ejecución (6.2 ms). El martes (sin histograma tras la recogida nocturna) cambió a PLAN_HASH_VALUE 2571571058 (TABLE ACCESS FULL sobre PEDIDO) con 5227 lecturas/ejecución (25.6 ms). Con la línea base cargada desde AWR (SQL_PLAN_0a27u7nan424ba00b9863), volvió a usar PLAN_HASH_VALUE 1767728868 con 192 lecturas/ejecución (18.3 ms).

21. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
Evidencia: docs/bitacora/lab7/evidencia/casos/..._C18_observar.txt
Respuesta: La evolución de SPM (DBMS_SPM.EVOLVE_SQL_PLAN_BASELINE, tarea TASK_152) no aceptó el plan nuevo (SQL_PLAN_0a27u7nan424b95a18d93, capturado con AUTO-CAPTURE), manteniéndolo con ACCEPTED = NO (It failed the benefit criterion because its verified performance was 0.11089 times worse than that of the baseline plan). Queda pendiente corregir la preferencia METHOD_OPT de T6.PEDIDO (que estaba en FOR ALL COLUMNS SIZE 1, eliminando el histograma de ESTADO en cada recogida) para que recoja el histograma adecuado en ESTADO y la causa raíz quede resuelta junto con la protección de la línea base.
Parte G · Tus tres incidentes
INC-605 · Informe de cestas abandonadas tras carga masiva en CESTA
Síntoma (con números): El informe de cestas abandonadas (módulo de informes) cambió respecto al día anterior tras sumar 238000 filas nuevas en CESTA (238100 filas reales).
Playbook y pasos seguidos: Revisión de estadísticas y plan del informe en docs/bitacora/lab7/evidencia/herramientas/20261207T042908Z_t6-estad.txt y 20261207T042908Z_t6-top.txt, comprobando filas reales vs. estadísticas y método de unión (HASH JOIN frente a bucles anidados por cada cesta).
Causa raíz: Incremento de 238000 filas en CESTA que requería estadísticas actualizadas (238100 filas) para elegir HASH JOIN en vez de bucles anidados por fila.
Arreglo aplicado (órdenes exactas y por qué ese): Recogida de estadísticas de T6.CESTA (DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', ...)), manteniendo el bloqueo de estadísticas en NO dado que las estadísticas están al día.
Verificación: docs/bitacora/lab7/evidencia/incidentes/20261207T043134Z_INC-605_verificar.txt (todo OK: 238100 filas frente a 238100 reales y HASH JOIN).
Prevención: Recoger estadísticas en el propio proceso de carga de CESTA al terminar el lote (RB-2).

INC-608 · Informe de pedidos por estado de la mañana (estado = 'D')
Síntoma (con números): El informe de pedidos por estado (estado = 'D') de la mañana presentaba desviación frente al día anterior.
Playbook y pasos seguidos: Revisión de estadísticas y preferencias en docs/bitacora/lab7/evidencia/herramientas/20261207T043132Z_t6-estad.txt y 20261207T043244Z_t6-estad.txt, validando estimación y filas reales para estado = 'D'.
Causa raíz: Falta de histograma adecuado en ESTADO y preferencia METHOD_OPT sin configurar para conservar el histograma en próximas recogidas.
Arreglo aplicado (órdenes exactas y por qué ese): Recogida de estadísticas con histograma FREQUENCY en ESTADO y fijación de METHOD_OPT = FOR ALL COLUMNS SIZE AUTO para conservar el histograma en futuras recogidas.
Verificación: docs/bitacora/lab7/evidencia/incidentes/20261207T043245Z_INC-608_verificar.txt (todo OK: 28007 estimadas frente a 28007 reales, histograma FREQUENCY y METHOD_OPT = FOR ALL COLUMNS SIZE AUTO).
Prevención: Mantener METHOD_OPT = FOR ALL COLUMNS SIZE AUTO y verificar estimaciones tras cargas/recogidas.

INC-611 · Estimación de clientes por ciudad y comunidad (Ciudad1164 / COM09)
Síntoma (con números): En Ciudad1164 / COM09, la estimación inicial era de 3 clientes frente a 37 reales (FALLO inicial en la extensión (CIUDAD, COMUNIDAD) con estadísticas).
Playbook y pasos seguidos: Consulta de estadísticas y extensiones en docs/bitacora/lab7/evidencia/herramientas/20261207T043330Z_t6-estad.txt y 20261207T043358Z_t6-estad.txt, junto con las ejecuciones de verificación de INC-611.
Causa raíz: Correlación entre CIUDAD y COMUNIDAD sin extensión estadística con estadísticas recogidas para la combinación.
Arreglo aplicado (órdenes exactas y por qué ese): Creación/recogida de estadísticas sobre el grupo de columnas (CIUDAD, COMUNIDAD) en T6.CLIENTE para reflejar la correlación real.
Verificación: docs/bitacora/lab7/evidencia/incidentes/20261207T043659Z_INC-611_verificar.txt (todo OK: 50 estimados frente a 37 reales y extensión (CIUDAD, COMUNIDAD) con estadísticas).
Prevención: Incluir la extensión (CIUDAD, COMUNIDAD) en las recogidas de estadísticas de T6.CLIENTE.

Parte H · Reflexión

22. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
Respuesta: Corregir el tipo de dato en la búsqueda por código postal (C07 / C17: pasar P_CP como VARCHAR2 / TO_CHAR(:cp) para evitar TO_NUMBER("CODIGO_POSTAL")=:B1). En C07 bajó de 5227 a 107 lecturas por búsqueda y de 72.2 ms a .8 ms de p95; en C17 bajó de 110.2 ms a .46 ms de p95 y subió de 2806 a 33621 búsquedas con la misma carga, sin añadir índices nuevos ni cambiar parámetros globales.

23. Un caso no evaluable (sin estrella) que hayas hecho y qué aprendiste de él (opcional).
Respuesta: En C14 (20261207T015010Z_C14_observar.txt), al actualizar 20 000 filas el redo fue 10403 KB con el índice INVISIBLE y 10403 KB con el índice VISIBLE (frente a 9007 KB sin mantener índice), lo que demuestra que un índice INVISIBLE no se usa en consultas pero sí mantiene el coste de escritura y redo en cada DML.

