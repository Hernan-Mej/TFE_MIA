# Carpeta de ejecución en Google Drive (copia filtrada)

Esta carpeta copia lo que el cuaderno guardó en Google Drive (`/content/drive/MyDrive/TFE_comparativa`) durante el piloto y la ejecución completa. Se ha filtrado para que pueda publicarse. La estructura de carpetas y los nombres de archivo son los originales.

## Qué contiene

| Ruta | Contenido |
|---|---|
| `completo/salidas/inferencia.jsonl` | Las 13 500 respuestas de la ejecución completa: 900 preguntas × 5 configuraciones × 3 repeticiones. Cada línea recoge la respuesta y la justificación generadas, si el formato es válido, los identificadores de los fragmentos recibidos, la latencia en lote y los tokens. En function calling se añaden las consultas formuladas, el número de llamadas y las llamadas inválidas. |
| `completo/salidas/latencia.jsonl` | Las 1 000 mediciones de latencia sin lotes: 100 preguntas × 5 configuraciones × 2 benchmarks. |
| `completo/juez/cache.jsonl` | Los 11 812 juicios únicos del modelo juez: equivalencia en FRAMES y afirmaciones respaldadas o no para F_ref y F_ctx. |
| `completo/juez/mapa.jsonl` | Asignación de cada respuesta a sus juicios y a los fragmentos de evidencia usados para verificarla. |
| `completo/analisis/` | Tablas que generó el cuaderno (sección 9) y la clasificación manual de 42 errores (`errores_clasificados.csv`). |
| `completo/figuras/` | Figuras que generó el cuaderno (sección 12). |
| `completo/logs/` | `budget.jsonl` (horas y unidades de cómputo por etapa), `ft.jsonl` (entrenamientos), `tiempos_inferencia.jsonl`, `manifiesto.jsonl` (configuración, GPU y paquetes de cada sesión) y los registros del servidor vLLM (`.log.gz`). |
| `piloto/…` | Lo mismo para el piloto (50 preguntas por benchmark), con sus resultados definitivos tras las correcciones de la versión 3.1. |
| `piloto/analisis/anotacion_manual.csv` | La anotación manual de 100 respuestas que sirvió para validar el juez: si todas las afirmaciones están respaldadas y, en FRAMES, si la respuesta es correcta. |
| `piloto/_descartado/` | Salidas que el cuaderno apartó al repetir etapas (`REINICIAR_DESDE`), conservadas como evidencia de las correcciones del apartado 5.2 de la memoria. |

## Cómo leer los resultados del piloto y del juez

- `piloto/_descartado/v3.1_desde4_…` es la **primera ejecución del piloto**, con las instrucciones en español. En `salidas/inferencia.jsonl` se ven las respuestas en español, que motivaron la corrección de la versión 3.1 (Tabla 12 de la memoria).
- `piloto/_descartado/v3.1_desde8_…` guarda el **juez con las instrucciones v3.1**: `analisis/kappa.json` da κ = 0,533 en fidelidad y κ = 1,000 en la exactitud de FRAMES. Esas instrucciones se mantuvieron para la ejecución completa.
- `piloto/juez` y `piloto/analisis/kappa.json` corresponden a la **revisión v3.2 del juez**, con κ = 0,482. Se descartó por obtener menos acuerdo, y por eso sus salidas son las últimas del piloto pero no se usaron después.

## Qué se ha excluido y por qué

| Excluido | Motivo |
|---|---|
| `datos/` (subconjuntos de preguntas) y `corpus/` (artículos de Wikipedia y párrafos troceados) | Texto de los benchmarks y de Wikipedia. No se redistribuye (ver el Anexo A de la memoria); el cuaderno lo regenera desde las fuentes originales. Los identificadores de las preguntas están en `../subconjuntos/`. |
| `ft/` (datos sintéticos y conjuntos de entrenamiento) | Texto derivado del corpus de Wikipedia. |
| `indice/` (índice FAISS y metadatos de los fragmentos) | Codifica el corpus y pesa demasiado para GitHub. Se regenera en la etapa 3. |
| `adaptadores/` (6 adaptadores LoRA y sus *checkpoints*, unos 4 GB) | Superan los límites de GitHub. Los adaptadores derivan de Llama 3.1 y se distribuyen bajo su licencia, por lo que, si se publican, debe ser en un servicio adecuado como Hugging Face Hub. |
| `completo/resultados_para_memoria.zip` | Duplica el contenido de `completo/analisis`, `figuras` y `logs`. |
| Columnas con texto de terceros | De `anotacion_manual.csv` y `errores_clasificados.csv` se han quitado la pregunta, la respuesta de referencia y la evidencia. Se conservan los identificadores, la respuesta y la justificación generadas por el modelo y las etiquetas manuales. |
| Plantillas vacías | `completo/analisis/anotacion_manual.csv` y `kappa.json`: la validación del juez se hizo en el piloto. |
| `piloto/analisis/errores_para_clasificar.csv` | Sin clasificar: la clasificación de errores se hizo sobre la ejecución completa. |

## Nota sobre el coste

`completo/analisis/coste.csv` es el que calculó el cuaderno. Ese cálculo infravalora el coste fijo del fine-tuning en FRAMES, porque el tramo inicial de la semilla 13 se interrumpió a mano y no quedó en `budget.jsonl`. El valor corregido, con las dos semillas entrenadas sin interrupción, es el que usa la memoria y está en `../resultados/analisis/coste.csv`.
