# 03 · LSTM para clasificar géneros musicales

La demo sugiere etiquetas para una biblioteca de DJ. Recibe un MP3 o WAV, analiza hasta los **primeros 30 segundos** y muestra el género principal y los tres puntajes más altos.

## Flujo de la demo

```mermaid
flowchart LR
    A["MP3 o WAV"] --> B["Segmentos de 5 segundos"]
    B --> C["MFCC, chroma y ritmo"]
    C --> D["LSTM híbrida"]
    D --> E["Género y tres mejores opciones"]
```

## Dataset

[GTZAN](https://huggingface.co/datasets/marsyas/gtzan) contiene 1,000 fragmentos de unos 30 segundos, repartidos en diez clases: blues, clásica, country, disco, hip-hop, jazz, metal, pop, reggae y rock. Usamos las [particiones filtradas publicadas por Bob Sturm](https://github.com/boblsturm/GTZAN). De las 930 pistas de ese protocolo, se descartó `jazz.00054.wav` de entrenamiento porque no se pudo leer.

| Partición | Pistas |
|---|---:|
| Entrenamiento | 442 |
| Validación | 197 |
| Prueba | 290 |

Se conservaron los segmentos de cada pista en su propia partición. La normalización se ajustó con entrenamiento y todas las métricas se calcularon por pista.

## Modelo y entrenamiento

Se compararon una regresión logística sobre estadísticas de MFCC, una LSTM con estado final, una LSTM con promedio temporal y dos variantes híbridas. La variante final suma a los logits de una rama logística una corrección aprendida por una **LSTM bidireccional**. La entrada conserva el orden temporal y tiene 41 características por ventana: 20 MFCC, 12 chroma, 3 señales de ataque de percusión y 6 medidas de periodicidad de pulso. Se usaron entropía cruzada, AdamW y parada temprana según F1 macro de validación.

## Resultados

| Configuración | F1 macro en validación | Exactitud en prueba | F1 macro en prueba |
|---|---:|---:|---:|
| Regresión logística sobre MFCC | 0.5201 | 54.14 % | 0.5187 |
| LSTM con estado final | 0.3988 | 34.48 % | 0.3542 |
| LSTM con promedio temporal | 0.4240 | 36.21 % | 0.3315 |
| LSTM híbrida con MFCC | 0.5287 | 54.14 % | 0.5191 |
| **LSTM híbrida con MFCC, chroma y ritmo** | **0.5392** | **57.59 %** | **0.5667** |

El checkpoint de la **época 10** se eligió por el F1 macro de validación. En esa época, la pérdida fue **0.0837** en entrenamiento y **1.8804** en validación. Al finalizar en la época 18, la pérdida de entrenamiento bajó a 0.0408 y la de validación subió a 2.1027. El Colab incluye las curvas, el reporte por clase y la matriz de confusión.

## Instalación y ejecución

1. Abrí [03_RNN.ipynb en Colab](https://colab.research.google.com/drive/1jj8q3PLAIKGBDSFzZ4exVhjEh5KYW1bW). Usa Python 3, PyTorch, librosa, SoundFile, NumPy, pandas y scikit-learn. La corrida se completó en CPU.
2. En una sesión nueva, ejecutá las celdas en orden para descargar GTZAN y sus particiones, extrayendo las características y entrenando los modelos. El notebook guarda el checkpoint seleccionado y los CSV de métricas, particiones y predicciones en `/content/gtzan_ds405/`.
3. Para analizar una canción propia, desmarcá **USAR_EJEMPLO_GTZAN** y ejecutá **6.2 Demo**. Seleccioná un MP3 o WAV. Con la casilla marcada podés repetir la prueba con un WAV de GTZAN.

## Pruebas con canciones propias

Se usó el checkpoint ampliado de la época 10. Las referencias son las indicadas para cada versión de la canción. Los puntajes están redondeados y sin calibrar.

| Archivo o versión | Referencia | Tres primeras predicciones | Resultado |
|---|---|---|---|
| 50 Cent · P.I.M.P. (Cesar Castilla Acapella Intro, Dirty Extended) | hip-hop | hiphop 83.3 %, country 13.1 %, rock 1.6 % | Acierto |
| Tha Dogg Pound & Snoop Dogg · Smoke Up (Cesar Castilla Blend Jump Off Edit, Dirty) | hip-hop | hiphop 100.0 %, disco 0.0 %, reggae 0.0 % | Acierto |
| Pound of Rice | dancehall / reggae | hiphop 82.3 %, disco 9.7 %, country 7.8 % | Discrepancia. Hip-hop se consideró cercano. |
| Linkin Park · Somewhere I Belong | rock / nu metal | disco 48.5 %, rock 33.1 %, clásica 6.0 % | Discrepancia. Rock en segundo lugar. |
| P.O.D. · Goodbye for Now | nu metal | hiphop 33.5 %, reggae 28.8 %, country 24.8 % | Discrepancia. Hip-hop y reggae coinciden con influencias señaladas. |
| 05-Bob Marley - Bad Boys.mp3 | reggae | reggae 54.8 %, pop 21.4 %, hiphop 11.3 % | Acierto |
| 13-bob marley - everything is gonna be alright.mp3 | reggae | reggae 92.7 %, disco 5.7 %, hiphop 0.9 % | Acierto |
| 018 WITHOUT ME.mp3 | hip-hop | hiphop 88.5 %, pop 8.6 %, disco 2.6 % | Acierto |
| ABBA · Dancing Queen (Intro Clean) | pop / disco | pop 92.1 %, disco 5.3 %, rock 2.2 % | Pop aceptado. Disco en segundo lugar. |
| Bee Gees · Stayin Alive (Intro Clean) | disco | disco 84.1 %, jazz 6.9 %, pop 5.3 % | Acierto |

Hubo **siete primeras predicciones aceptadas y tres discrepancias** en estas diez pruebas. El total incluye Dancing Queen porque se aceptó pop como una de sus dos etiquetas. Los casos de la demo se reportan por separado de la prueba de GTZAN.

## Conclusiones y aprendizajes

- Las LSTM iniciales quedaron por debajo de la regresión logística. La entrada con armonía y ritmo mejoró el resultado global de la híbrida. En validación subió el F1 de hip-hop y reggae, mientras blues, disco y rock bajaron.
- El tamaño de entrenamiento y la brecha entre las pérdidas son límites importantes. La brecha indica sobreajuste. Las comparaciones sobre prueba son exploratorias porque esa partición ya se había consultado al diseñar las mejoras.
- El modelo elige una sola etiqueta de GTZAN. Dancehall y nu metal quedan fuera de esas clases. En las canciones con fusiones o intros editadas, los primeros 30 segundos pueden resaltar influencias distintas al género principal. Las tres sugerencias permiten revisar esos casos antes de etiquetar la biblioteca.

[Volver al índice](../README.md)
