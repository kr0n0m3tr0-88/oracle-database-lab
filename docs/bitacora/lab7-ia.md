He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E088

## Entrada 1
- **Herramienta:** Asistente IA (tutoría técnica en consola)
- **Prompt (literal, copiado tal cual):**
Revisar las salidas de los incidentes INC-605, INC-608 e INC-611 y demás evidencias del Laboratorio 7 (E088) para responder las preguntas y dar formato a docs/bitacora/lab7-respuestas.md y docs/bitacora/lab7-ia.md.
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE AUTO');
DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', cascade => TRUE);
SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)') FROM dual;
DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 1 (CIUDAD, COMUNIDAD)', no_invalidate => FALSE);
- **Dónde lo usé (parte, script o pregunta):** Partes B a H (incluyendo INC-605, INC-608 e INC-611) y redacción/formato de docs/bitacora/lab7-respuestas.md y docs/bitacora/lab7-ia.md.
- **Propósito (para qué lo necesitaba):** Enviar los ficheros/salidas .txt de los incidentes y evidencias para contrastar datos, redactar las respuestas de la bitácora y dar formato a lab7-ia.md y lab7-respuestas.md.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - `DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE AUTO');`: configura la preferencia para que futuras recogidas de estadísticas en `T6.PEDIDO` conserven histogramas automáticamente.
  - `DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', cascade => TRUE);`: recoge estadísticas de `T6.PEDIDO` y propaga el análisis a sus índices asociados.
  - `SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)') FROM dual;`: crea una extensión estadística sobre el par de columnas `(CIUDAD, COMUNIDAD)` en `T6.CLIENTE` para modelar su correlación.
  - `DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 1 (CIUDAD, COMUNIDAD)', no_invalidate => FALSE);`: recoge estadísticas de `T6.CLIENTE` incluyendo la extensión `(CIUDAD, COMUNIDAD)` e invalida cursores dependientes (`no_invalidate => FALSE`).
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):**
  - docs/bitacora/lab7/evidencia/incidentes/20261207T043134Z_INC-605_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261207T043245Z_INC-608_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261207T043659Z_INC-611_verificar.txt
