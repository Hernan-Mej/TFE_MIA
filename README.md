# Evaluación comparativa de RAG, fine-tuning y function calling en tareas de recuperación de información con LLM

Código y resultados del Trabajo Fin de Máster de **Hernán David Mejía Martínez** (Máster Universitario en Inteligencia Artificial, Universidad Internacional de La Rioja, 2026).

El trabajo compara tres maneras de aportar a un LLM el conocimiento que le falta: recuperación aumentada (**RAG**), ajuste fino con QLoRA (**fine-tuning**) e invocación de una herramienta de búsqueda (**function calling**). Las tres se miden en igualdad de condiciones sobre preguntas multisalto: mismo modelo base, mismo corpus, mismo recuperador y mismo formato de respuesta. Se comparan en cuatro dimensiones: precisión, fidelidad a la evidencia, latencia y coste.

## Diseño en una tabla

| Elemento | Valor |
|---|---|
| Modelo generador | `meta-llama/Llama-3.1-8B-Instruct` (bfloat16, servido con vLLM) |
| Benchmarks | FRAMES (400 preguntas, estratificadas por tipo) y HotpotQA *distractor* (500 preguntas de validación) |
| Configuraciones | B0 (sin conocimiento externo), RAG (k = 6), FT (QLoRA r = 16, 2 épocas, semillas 13/42/2026), FC (≤ 3 llamadas × 2 fragmentos), OR (evidencia de referencia) |
| Recuperador | BGE-M3 + FAISS exacto; fragmentos de 256 tokens con solape de 32 |
| Juez | `Qwen/Qwen2.5-14B-Instruct-AWQ` (exactitud de FRAMES y fidelidad) |
| Repeticiones | 3 por configuración (13 500 respuestas en total) |
| Estadística | McNemar, bootstrap pareado (10 000 remuestreos) y Wilcoxon, con corrección de Holm; dominancia de Pareto |
| Plataforma | Google Colab, GPU NVIDIA L4 |

## Resultados principales

| Configuración | HotpotQA: EM | FRAMES: exactitud | Latencia mediana HotpotQA / FRAMES (s) |
|---|---|---|---|
| Línea base (B0) | 0,242 | 0,093 | 3,36 / 3,98 |
| RAG | **0,516** | **0,193** | 3,33 / 4,28 |
| Fine-tuning (FT) | 0,250 | 0,086 | 2,37 / 3,11 |
| Function calling (FC) | 0,479 | 0,192 | 8,61 / 10,38 |
| Oráculo (OR) | 0,653 | 0,253 | 2,99 / 4,12 |

* **RAG** es la estrategia más precisa y su latencia es igual a la del modelo sin recuperación.
* **Function calling** iguala a RAG en precisión, sin diferencia significativa. Pero agota sus tres búsquedas en el 99 % de las preguntas, con consultas a menudo repetidas (reúne de media unos 3 fragmentos distintos frente a los 6 de RAG), así que tarda unas 2,5 veces más y cuesta casi el doble por consulta.
* **Fine-tuning** no mejora a la línea base y en FRAMES reduce la fidelidad a la evidencia. Es la opción más rápida y solo resulta más barata que RAG a partir de unas 19 300 consultas (HotpotQA) o 57 400 (FRAMES).
* La fidelidad se presenta de forma **descriptiva**: el juez no alcanzó el acuerdo mínimo con la anotación manual (κ = 0,533 frente a 0,60).

El análisis completo y la guía de decisión están en los capítulos 5 y 6 de la memoria.

## Contenido del repositorio

```
TFE_experimentos.ipynb        Cuaderno de experimentos (versión 3.4, la usada para los resultados)
subconjuntos/                 Identificadores de las preguntas evaluadas (FRAMES: índice de la fila; HotpotQA: _id)
resultados/
  analisis/
    por_respuesta.csv         Métricas por pregunta, configuración y repetición (sin el texto de los benchmarks)
    resumen.csv               Media y desviación típica por benchmark y configuración
    pruebas.csv               Comparaciones pareadas con IC 95 % y p corregido (Holm)
    coste.csv                 Coste fijo y variable (UC de Colab) y C(N) para N = 10³ … 10⁶
    pareto.json               Configuraciones dominadas y no dominadas por benchmark
    exactitud_por_tipo.csv    Precisión por tipo de pregunta
    comportamiento_fc.csv     Llamadas por pregunta del function calling
    errores_clasificados.csv  Categoría de error de 42 respuestas incorrectas (clasificación manual)
    presupuesto_consumido.csv Horas y UC por etapa de la ejecución completa
  figuras/                    Figuras de resultados de la memoria (Figuras 4 a 6)
drive/TFE_comparativa/        Copia filtrada de la carpeta de Google Drive de la ejecución (ver drive/README.md):
  completo/                   Las 13 500 respuestas, la latencia, los 11 812 juicios del juez, los análisis y los registros
  piloto/                     Lo mismo para el piloto, con la anotación manual que validó el juez y las ejecuciones descartadas
```

`resultados/` reúne las tablas tal como se usan en la memoria; `drive/` es la evidencia completa de lo ejecutado, sin el texto de los benchmarks ni los adaptadores.

**Nota sobre `coste.csv`.** El coste fijo del fine-tuning en FRAMES (14,19 UC por adaptador) se calcula con las dos semillas que se entrenaron sin interrupción. El tramo inicial de la semilla 13 se interrumpió a mano y no quedó registrado en `budget.jsonl`. Este es el valor que usa la memoria.

## Cómo reproducir los experimentos

Requisitos previos:
1. Aceptar la licencia de Llama 3.1 en Hugging Face.
2. Guardar el token en los *Secretos* de Colab con el nombre `HF_TOKEN`.
3. Elegir **GPU L4** como entorno. La T4 no admite bfloat16 y el cuaderno se detiene si la detecta.

En cada sesión se fija `PILOTO` y el conjunto `ETAPAS` en la celda 0.3 y se usa **Entorno de ejecución → Ejecutar todo**. Las etapas son reanudables: si una sesión se corta, basta con volver a ejecutar con el mismo `ETAPAS`.

### Ciclos de ejecución realizados

| Fase | Sesión | Entorno | `ETAPAS` | Contenido | Tiempo real |
|---|---|---|---|---|---|
| Piloto (`PILOTO = True`) | P1 | L4 | `{'1','2','3','4'}` | Subconjuntos, corpus, índice y datos sintéticos | ≈ 1 h |
| | P2 | L4 | `{'5'}` | 1 adaptador por benchmark | ≈ 1,2 h |
| | P3 | L4 | `{'6','7'}` | Inferencia y latencia | ≈ 1,2 h |
| | P4 | L4 | `{'8'}` | Juez | ≈ 0,4 h |
| | P5 | CPU | `{'9','anotar'}` → `{'9','11'}` | Anotación manual de 100 respuestas, kappa y proyección | sin GPU |
| Completo (`PILOTO = False`) | C1 | L4 | `{'1','2','3'}` | Subconjuntos, corpus (17 195 fragmentos) e índice | 0,3 h |
| | C2 | L4 | `{'4','5'}` | Datos sintéticos y 3 adaptadores de HotpotQA | 2,6 h + 3 × 2,0 h |
| | C3–C4 | L4 | `{'5'}` | 3 adaptadores de FRAMES | 3 × ≈ 6,4 h |
| | C5 | L4 | `{'6','7'}` | 13 500 respuestas y 1 000 mediciones de latencia | 2,8 h + 1,5 h |
| | C6 | L4 | `{'8'}` | 11 812 juicios únicos | 2,9 h |
| | C7 | CPU | `{'9','clasificar'}` | Clasificación manual de 42 errores | sin GPU |
| | C8 | CPU | `{'9','12'}` | Análisis, figuras y paquete de resultados | minutos |

**Consumo real:**
* Piloto: ≈ 11 UC, incluidas las repeticiones por las correcciones de la versión 3.1.
* Ejecución completa: ≈ 35 h de L4 y ≈ 60 UC.
* Total del proyecto: ≈ 72 de las 200 UC mensuales del plan Google AI Pro.

Las versiones de los paquetes están fijadas en la celda 0.2. El manifiesto completo del entorno de cada sesión está en `drive/TFE_comparativa/completo/logs/manifiesto.jsonl`. Por el no determinismo numérico de la GPU, una nueva ejecución puede dar valores ligeramente distintos.

## Datos y licencias de terceros

Los datos de los benchmarks **no se redistribuyen**: el cuaderno los descarga de sus fuentes originales.
* FRAMES ([`google/frames-benchmark`](https://huggingface.co/datasets/google/frames-benchmark)): licencia Apache 2.0. Los artículos de Wikipedia se descargan con su identificador de revisión (CC BY-SA 4.0).
* HotpotQA ([`hotpotqa/hotpot_qa`](https://huggingface.co/datasets/hotpotqa/hotpot_qa)): licencia CC BY-SA 4.0.
* Modelos: Llama 3.1 (Llama 3.1 Community License), Qwen2.5-14B-Instruct-AWQ y BGE-M3, cada uno sujeto a su licencia.

## Uso de inteligencia artificial

La primera versión del cuaderno y su adaptación a la ejecución por sesiones se elaboraron con apoyo del asistente de IA generativa Claude (Anthropic), y el autor las revisó y adaptó. La declaración completa está en el apartado 3.3.3 de la memoria.

## Cita

> Mejía Martínez, H. D. (2026). *Evaluación comparativa de RAG, fine-tuning y function calling en tareas de recuperación de información con LLM* [Trabajo Fin de Máster, Universidad Internacional de La Rioja].
