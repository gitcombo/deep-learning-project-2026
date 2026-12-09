# Pruebas de la demo CNN con fotos propias

Se probaron seis fotos con el checkpoint balanceado de la época 24. Los puntajes corresponden a la clase predicha. La clase de referencia procede de la clasificación reportada por el dueño.

| Foto | Predicción | Puntaje | Clase reportada | Resultado |
|---|---|---:|---|---|
| 1 | Peso ideal | 89.2 % | Gordito | Discrepancia |
| 2 | Peso ideal | 100.0 % | Pendiente | Pendiente |
| 3 | Peso ideal | 98.4 % | Pendiente | Pendiente |
| 4 | Peso ideal | 79.2 % | Pendiente | Pendiente |
| 5 | Obeso | 76.1 % | Delgaducho | Discrepancia |
| 6 | Gordito | 61.2 % | Peso ideal | Discrepancia |

Las fotos 1 y 6 muestran confusión en ambos sentidos entre Peso ideal y Gordito. En la foto 6, el segundo puntaje fue 38.3 % para Peso ideal. El error de la foto 5 abarca los extremos de la escala. La prueba es exploratoria, faltan tres clases de referencia y los puntajes no se calibraron, por lo que estos resultados se presentan por caso.

En comparación, el [conjunto de prueba del catálogo](resultados/metricas_checkpoint.json) contiene 1,500 fotos con etiquetas estimadas por Gemini. Allí el checkpoint obtuvo 0.3395 de F1 macro. El desempeño en las clases minoritarias y las discrepancias en las fotos propias muestran que el modelo tiene capacidad limitada para distinguir las cuatro clases en fotos nuevas.

[Volver al modelo CNN](README.md)
