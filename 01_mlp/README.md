# 01 · MLP para detectar letras explícitas

El modelo procesa letras con TF-IDF (unigramas y bigramas, hasta 20 000 características) y una red en PyTorch con 128 neuronas ocultas, ReLU, dropout de 0.3 y dos salidas. La clase de referencia del corpus se toma de la columna `Explicit` (0 = CLEAN, 1 = EXPLICIT).

## Flujo de la demo

![Flujo de clasificación: MP3 → Whisper (transcripción en inglés) → MLP → EXPLICIT o CLEAN](flujo-deteccion.svg)

## Datos y resultados

- [CSV procesado de LyricWiki](data/lyricwiki_anotado.csv). Combina letras recuperadas de [LyricWiki](https://archive.org/details/wiki-lyricsfandomcom) y [anotaciones humanas](https://github.com/rospocher/explicit-lyrics-detection/tree/main/english-reasons). El notebook aplica deduplicación y filtrado adicional antes de entrenar.
- [Notebook de Colab](https://colab.research.google.com/drive/1PXpJPfcaP5ii--Pt16gVat7bNijMv0ef). Incluye extracción, preprocesamiento, entrenamiento, evaluación y demo.
- [Reporte de las pruebas con MP3](reporte_pruebas_demo_mlp.md).

## Cómo ejecutar la demo

1. Abrí el notebook en Colab y subí el CSV a `/content/lyricwiki_anotado.csv`. Eso permite usar el corpus recuperado y saltar las celdas de descarga y extracción del volcado histórico.
2. Cargá el CSV como `corpus` con pandas y ejecutá las celdas de preprocesamiento, definición, entrenamiento y evaluación hasta inicializar la función de inferencia.
3. Ejecutá la celda 6.5 y seleccioná un MP3 en inglés. La demo usa un umbral de 0.35 para marcar **EXPLICIT**.

El checkpoint `mlp_lyricwiki.pt` y el vectorizador `tfidf_lyricwiki.joblib` se generan en Colab. El notebook documenta las métricas sobre el conjunto de letras. El reporte documenta las pruebas del flujo de audio por separado.

## Otros modelos del proyecto

- [Índice del proyecto](../README.md)
- [02 · CNN para clasificar fotos de gatos](../02_cnn/README.md)
- [03 · RNN](../03_rnn/README.md)
