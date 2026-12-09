# Proyecto final DS405 · Introducción a Deep Learning

El proyecto explora tres arquitecturas de redes neuronales en tareas de clasificación. El MLP revisa letras de canciones antes de un set de DJ y la CNN estima la condición corporal de un gato a partir de una foto.

| Modelo | Aplicación | Estado |
|---|---|---|
| [01 · MLP](01_mlp/README.md) | Clasificación **CLEAN** o **EXPLICIT** de letras en inglés con TF-IDF, PyTorch y una demo de audio con Whisper | Implementado |
| [02 · CNN](02_cnn/README.md) | Clasificación de fotos de gatos en cuatro grupos de condición corporal | Entrenado y evaluado, con demo en Colab |
| [03 · RNN](03_rnn/README.md) | Experimento con una red recurrente | Planificado |

## Clasificación de fotos de gatos

![Foto de un gato → CNN → Delgaducho, Peso ideal, Gordito u Obeso](02_cnn/flujo-cnn.svg)

La CNN obtuvo **0.3395 de F1 macro** en la partición de prueba. El [README de la CNN](02_cnn/README.md) incluye el notebook, las etiquetas, los pesos del modelo y el análisis de los errores.
