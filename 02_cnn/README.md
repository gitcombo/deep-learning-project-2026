# 02 · CNN para clasificar la condición corporal de gatos

Adaptamos la CNN de clasificación de la clase 7 de DS405. La demo recibe una foto, la convierte a RGB de 128 × 128 y estima uno de cuatro grupos de condición corporal (BCS, por sus siglas en inglés). La CNN tiene dos bloques de convolución 3 × 3, ReLU y MaxPool 2 × 2, con 24 y 48 filtros. Luego usa Flatten y una capa densa de cuatro salidas.

![Foto de un gato → CNN → Delgaducho, Peso ideal, Gordito u Obeso](flujo-cnn.svg)

## Datos

Se usaron 10,000 imágenes de [Cat BCS 10K](https://huggingface.co/datasets/vhboyr/cat_bcs_10k). Gemini generó las etiquetas BCS del catálogo. Las métricas miden el acuerdo con esas etiquetas. Las particiones se estratificaron por clase con semilla 42 y se verificó que no compartieran huellas MD5. El catálogo no incluye un identificador por gato, así que podría haber distintas fotos de un mismo animal en más de una partición.

| Clase | BCS | Entrenamiento | Validación | Prueba |
|---|---|---:|---:|---:|
| Delgaducho | 1–3 | 221 | 48 | 47 |
| Peso ideal | 4–5 | 4,829 | 1,035 | 1,035 |
| Gordito | 6–7 | 1,528 | 327 | 328 |
| Obeso | 8–9 | 422 | 90 | 90 |
| **Total** | | **7,000** | **1,500** | **1,500** |

El [CSV de etiquetas y particiones](data/etiquetas_particiones.csv) conserva `id`, `md5`, BCS, clase y partición en el orden de la corrida. El notebook descarga las imágenes desde Hugging Face. Se distribuyen aquí las etiquetas utilizadas y los artefactos del experimento. La fuente reúne imágenes de varios catálogos con condiciones de uso propias.

## Notebook y demo

1. Abrí [02_cnn.ipynb](02_cnn.ipynb) en Colab. También podés consultar el [notebook de trabajo](https://colab.research.google.com/drive/1_mcNOJMEQzF6vC-K86xXjfGG6NM7XygR).
2. Subí [cnn_bcs_muestreo_balanceado.pt](modelos/cnn_bcs_muestreo_balanceado.pt) al panel **Archivos** de Colab, en `/content/`.
3. Ejecutá la celda **4.1 CNN de la clase 7 adaptada a cuatro clases** y luego **Demo: subí una foto de tu gato**. Seleccioná un archivo JPG, PNG o WebP para obtener la clase estimada y los cuatro puntajes. Para otra foto, volvé a ejecutar la celda de demo.

Para repetir el entrenamiento, subí también el CSV de etiquetas a `/content/etiquetas_particiones.csv`, configurá el secreto `HF_TOKEN` para descargar las imágenes y ejecutá el notebook en orden. Las celdas de entrenamiento guardan sus propios pesos en el entorno de Colab. En la corrida original se usó una NVIDIA T4.

## Evaluación

Se compararon pérdida ponderada, muestreo balanceado y un redimensionamiento que conserva la proporción. El muestreo balanceado con redimensionamiento directo obtuvo el mejor F1 macro en validación. Se entrenó hasta la época 30 y se seleccionó la **época 24**.

| Configuración | Mejor F1 macro en validación |
|---|---:|
| Pérdida ponderada | 0.2446 |
| Muestreo balanceado hasta la época 12 | 0.3294 |
| Muestreo balanceado hasta la época 30 | **0.3376** |
| Proporción conservada, 12 épocas | 0.3047 |

El checkpoint seleccionado obtuvo **60.07 % de exactitud** y **0.3395 de F1 macro** en las 1,500 imágenes de prueba. Identificó **15 de 90** etiquetas **Obeso** y **7 de 47** etiquetas **Delgaducho**. Un clasificador que siempre devuelve **Peso ideal** alcanzaría por sí solo **69.00 % de exactitud** y **0.2041 de F1 macro** en esa partición. Por eso conviene revisar el F1 macro y los resultados por clase.

- [Métricas de validación y prueba por clase, con matrices de confusión](resultados/metricas_checkpoint.json).
- [Reporte de las seis pruebas con fotos propias y diagnóstico de errores](reporte_pruebas_demo_cnn.md).

El redimensionamiento con proporción conservada mostró sobreajuste. De la época 3 a la 12, su F1 macro pasó de 0.3766 a 0.6644 en una muestra de entrenamiento y de 0.2661 a 0.3047 en validación, mientras la pérdida de validación subió de 1.209 a 1.522. El desbalance del catálogo y el uso de etiquetas generadas a partir de fotos limitan el alcance de la evaluación. La demo es experimental.
