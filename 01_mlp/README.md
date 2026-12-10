# 01 · MLP para detectar letras explícitas

El modelo ayuda a revisar canciones en inglés antes de un set de DJ. Clasifica la letra como **CLEAN** o **EXPLICIT** y la demo permite obtener esa letra directamente de un MP3.

## Flujo de la demo

![MP3 → Whisper en inglés → MLP → EXPLICIT o CLEAN](flujo-deteccion.svg)

## Dataset

El [CSV de LyricWiki anotado](data/lyricwiki_anotado.csv) combina letras recuperadas del [archivo de LyricWiki](https://archive.org/details/wiki-lyricsfandomcom) y [anotaciones humanas de contenido explícito](https://github.com/rospocher/explicit-lyrics-detection/tree/main/english-reasons). El CSV contiene 3,618 registros recuperados. La columna `Explicit` es la referencia (0 = CLEAN, 1 = EXPLICIT).

Después de limpiar las letras y resolver duplicados y etiquetas contradictorias, quedaron **3,610 letras**. Se usaron 2,166 para entrenamiento, 722 para validación y 722 para prueba. El vectorizador se ajustó con el conjunto de entrenamiento.

## Modelo y entrenamiento

Se vectorizaron las letras con TF-IDF de unigramas y bigramas, hasta 20,000 características. El MLP de PyTorch tiene una capa oculta de 128 neuronas, ReLU, dropout de 0.3 y dos salidas. Se entrenó con entropía cruzada y AdamW a una tasa de aprendizaje de 0.001. El modelo de referencia fue una regresión logística sobre la misma representación.

## Resultados

| Modelo | Exactitud en prueba | F1 macro en prueba | Recall EXPLICIT en prueba |
|---|---:|---:|---:|
| Regresión logística | 76.87 % | 0.7413 | 56.74 % |
| MLP | 75.35 % | 0.7417 | 69.15 % |

En la **época 4**, el MLP obtuvo **0.7574 de F1 macro en validación** y una pérdida de **0.4958**. En la época 12, la pérdida de validación subió a 0.5947. Se restauraron los pesos de la época 4 para la evaluación de prueba.

La tabla de prueba usa la clase con mayor logit. Para la demo se eligió un umbral de **0.35** usando solo validación. Con ese umbral se detectaron **265 de 315 letras explícitas (84.13 % de recall)** y se marcaron **149 de 407 letras CLEAN** para revisión. Los resultados de prueba de la tabla corresponden al criterio original.

## Instalación y ejecución

1. Abrí el [notebook en Colab](https://colab.research.google.com/drive/1PXpJPfcaP5ii--Pt16gVat7bNijMv0ef). Usa Python 3, pandas, scikit-learn, PyTorch, OpenAI Whisper y FFmpeg. La demo requiere `openai-whisper` y verifica que FFmpeg esté disponible.
2. Subí el [CSV procesado](data/lyricwiki_anotado.csv) a `/content/lyricwiki_anotado.csv`. Cargalo como `corpus` con pandas para saltar la descarga del archivo histórico y ejecutá el notebook desde **3. Preprocesamiento**.
3. Ejecutá las secciones de definición, entrenamiento y evaluación. Luego ejecutá **6.5 Demo de audio en inglés** y seleccioná un MP3. El notebook genera `mlp_lyricwiki.pt` y `tfidf_lyricwiki.joblib` en la sesión.

## Pruebas con MP3

Las ocho primeras referencias corresponden a la tabla consolidada del [reporte de la demo](reporte_pruebas_demo_mlp.md). El último ejemplo quedó visible en el notebook y su referencia está pendiente. Los puntajes corresponden a **EXPLICIT**, incluso cuando el resultado fue CLEAN.

| Archivo o versión | Predicción | Puntaje EXPLICIT | Referencia registrada |
|---|---|---:|---|
| 50 Cent · In Da Club (Quinoa Jones Edit, Clean Short Edit) | EXPLICIT | 0.674 | EXPLICIT |
| Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson) | EXPLICIT | 0.604 | EXPLICIT |
| Ed Sheeran · Shape Of You (Bpm Supreme Remix, Clean Extended) | CLEAN | 0.142 | CLEAN |
| Like Glue | EXPLICIT | 0.576 | EXPLICIT |
| Doo Wop (That Thing) | EXPLICIT | 0.818 | EXPLICIT |
| Linkin Park · Somewhere I Belong | EXPLICIT | 0.540 | EXPLICIT |
| P.O.D. · Goodbye for Now | CLEAN | 0.065 | CLEAN |
| P.O.D. · Youth of the Nation | EXPLICIT | 0.474 | EXPLICIT |
| A Perfect Circle · 3 Libras | EXPLICIT | 0.397 | Pendiente |

## Conclusiones y aprendizajes

- El MLP dejó **87 de 282 letras explícitas** como CLEAN en prueba. Bajar el umbral priorizó la detección en validación y aumentó la cantidad de letras limpias marcadas para revisión.
- El aumento de la pérdida de validación después de la época 4 sugiere sobreajuste. TF-IDF también representa solo patrones del vocabulario aprendido y puede perder parte del contexto.
- La demo clasifica lo que transcribe Whisper. Errores por jerga, voces difíciles de distinguir o versiones editadas pueden cambiar la predicción. El caso de In Da Club mostró que el nombre del archivo puede decir Clean y aun así requerir revisión. Las pruebas de MP3 son ejemplos de uso y las métricas principales corresponden a letras de LyricWiki.

[Volver al índice](../README.md)
