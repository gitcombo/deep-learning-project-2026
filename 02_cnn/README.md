# 02 · CNN para estimar la condición corporal de gatos

El modelo estima, a partir de una foto, el grupo de condición corporal del gato. La demo muestra una clase y los cuatro puntajes del modelo.

![Foto de un gato → CNN → Delgaducho, Peso ideal, Gordito u Obeso](flujo-cnn.svg)

## Dataset

Se usaron 10,000 imágenes de [Cat BCS 10K](https://huggingface.co/datasets/vhboyr/cat_bcs_10k). Los BCS del catálogo fueron estimados por Gemini. Las particiones se estratificaron por clase con semilla 42 y se verificó que no compartieran huellas MD5. El catálogo no identifica cada gato, por lo que distintas fotos de un mismo animal podrían aparecer en más de una partición.

| Clase | BCS | Entrenamiento | Validación | Prueba |
|---|---|---:|---:|---:|
| Delgaducho | 1–3 | 221 | 48 | 47 |
| Peso ideal | 4–5 | 4,829 | 1,035 | 1,035 |
| Gordito | 6–7 | 1,528 | 327 | 328 |
| Obeso | 8–9 | 422 | 90 | 90 |
| **Total** | | **7,000** | **1,500** | **1,500** |

El [CSV de etiquetas y particiones](data/etiquetas_particiones.csv) conserva `id`, `md5`, BCS, clase y partición. El notebook descarga las imágenes desde el catálogo, que reúne fotos con condiciones de uso de sus fuentes originales.

## Modelo y entrenamiento

La CNN de la clase 7 se adaptó a fotos RGB de 128 × 128. Usa dos bloques de convolución 3 × 3, ReLU y MaxPool 2 × 2, con 24 y 48 filtros, seguidos de Flatten y una salida densa de cuatro clases. Se usaron entropía cruzada, Adam con tasa de 0.001 y lotes de 64 imágenes. Se compararon pérdida ponderada, muestreo balanceado y redimensionamiento con proporción conservada.

## Resultados

| Configuración | Mejor F1 macro en validación |
|---|---:|
| Pérdida ponderada | 0.2446 |
| Muestreo balanceado hasta la época 12 | 0.3294 |
| Muestreo balanceado hasta la época 30, checkpoint de la época 24 | **0.3376** |
| Proporción conservada, hasta la época 12 | 0.3047 |

En las 1,500 imágenes de prueba, el checkpoint balanceado obtuvo **60.07 % de exactitud** y **0.3395 de F1 macro**. Clasificó correctamente 15 de 90 imágenes **Obeso** y 7 de 47 **Delgaducho**. Como referencia, predecir siempre **Peso ideal** daría 69.00 % de exactitud y 0.2041 de F1 macro. El detalle por clase y las matrices están en [metricas_checkpoint.json](resultados/metricas_checkpoint.json).

## Instalación y ejecución

1. Abrí [02_cnn.ipynb](02_cnn.ipynb) en Colab o usá el [notebook de trabajo](https://colab.research.google.com/drive/1_mcNOJMEQzF6vC-K86xXjfGG6NM7XygR). Usa Python 3, PyTorch, torchvision, Pillow, pandas y scikit-learn. Para entrenar se usó una NVIDIA T4.
2. Para usar los pesos entrenados, subí [cnn_bcs_muestreo_balanceado.pt](modelos/cnn_bcs_muestreo_balanceado.pt) a `/content/`. Ejecutá **4.1 CNN de la clase 7 adaptada a cuatro clases** y luego **Demo: subí una foto de tu gato**. Seleccioná un JPG, PNG o WebP.
3. Para reproducir el entrenamiento, subí también el CSV a `/content/etiquetas_particiones.csv`, configurá el secreto `HF_TOKEN` para descargar el catálogo y ejecutá el notebook en orden.

## Pruebas con fotos propias

Las referencias son las clases reportadas en el [reporte de la demo](reporte_pruebas_demo_cnn.md). Las seis fotos se clasificaron con el checkpoint balanceado de la época 24. El número de cada prueba enlaza a la imagen utilizada.

| Foto | Predicción | Puntaje | Referencia reportada | Resultado |
|---|---|---:|---|---|
| [1](fotos-demo/foto-01.png) <img src="fotos-demo/foto-01.png" alt="Gato blanco y gris de perfil junto a su plato" width="150"> | Peso ideal | 89.2 % | Gordito | Discrepancia |
| [2](fotos-demo/foto-02.png) <img src="fotos-demo/foto-02.png" alt="Gato blanco y negro recostado" width="150"> | Peso ideal | 100.0 % | Peso ideal | Correcto |
| [3](fotos-demo/foto-03.png) <img src="fotos-demo/foto-03.png" alt="Gato claro sentado sobre el piso" width="150"> | Peso ideal | 98.4 % | Peso ideal | Correcto |
| [4](fotos-demo/foto-04.png) <img src="fotos-demo/foto-04.png" alt="Gato gris y blanco sentado junto a una malla" width="150"> | Peso ideal | 79.2 % | Peso ideal | Correcto |
| [5](fotos-demo/foto-05.png) <img src="fotos-demo/foto-05.png" alt="Gato gris recostado sobre gradas de terracota" width="150"> | Obeso | 76.1 % | Delgaducho | Discrepancia |
| [6](fotos-demo/foto-06.png) <img src="fotos-demo/foto-06.png" alt="Gato blanco y gris recostado con collar naranja" width="150"> | Gordito | 61.2 % | Peso ideal | Discrepancia |

## Conclusiones y aprendizajes

- **Peso ideal** representa la mayoría de las fotos. El muestreo balanceado subió el F1 macro frente a la pérdida ponderada, aunque repitió ejemplos minoritarios y la detección de **Delgaducho** y **Obeso** siguió baja.
- Con proporción conservada, la pérdida de validación subió de 1.209 a 1.522 entre las épocas 3 y 12 mientras el F1 de una muestra de entrenamiento pasó de 0.3766 a 0.6644. Es una señal de sobreajuste.
- La postura, el encuadre y las etiquetas estimadas por Gemini pudieron contribuir a los errores. Su efecto individual quedó sin medir. Las fotos propias mostraron confusiones con puntajes altos y tres referencias siguen pendientes. La evaluación mide el acuerdo con el catálogo y las referencias reportadas en la demo.

[Volver al índice](../README.md)
