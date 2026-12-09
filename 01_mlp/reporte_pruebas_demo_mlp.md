# Reporte de pruebas del demo MLP

**Proyecto final DS405 · Introducción a Deep Learning**
**Fecha de consolidación:** 9 de diciembre de 2026
**Fuente:** salidas de la [celda 6.5 de 01_MLP.ipynb](https://colab.research.google.com/drive/1PXpJPfcaP5ii--Pt16gVat7bNijMv0ef#scrollTo=I2PoNtYbGU41).

## Objetivo

Probar el flujo que recibe un MP3 y clasifica su contenido lírico como **CLEAN** o **EXPLICIT**. El caso de uso es el filtrado de música local para preparar sets de DJ en eventos que requieren versiones limpias. Se registraron ocho ejecuciones con archivos distintos.

## Método

1. Se cargó un MP3 en Colab por ejecución.
2. Whisper `small.en` transcribió el audio con el idioma configurado en inglés.
3. El MLP recibió el texto de la transcripción y devolvió un puntaje para **EXPLICIT**. El umbral fue **0.35** en las ocho pruebas.
4. Se registraron la predicción, el puntaje y la vista previa de la transcripción impresa por Colab. Cada resultado corresponde al archivo procesado y a la versión específica indicada en la evidencia.

## Resultados

| Prueba | Archivo o versión | Predicción | Puntaje EXPLICIT | Etiqueta en el nombre | Clase de referencia |
|---|---|---|---:|---|---|
| 01 | 50 Cent — In Da Club (Quinoa Jones Edit) (Clean Short Edit) | EXPLICIT | 0.674 | Clean Short Edit | EXPLICIT (confirmado por el usuario) |
| 02 | Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson) | EXPLICIT | 0.604 | Sin etiqueta | EXPLICIT (confirmado por el usuario) |
| 03 | Ed Sheeran — Shape Of You (Bpm Supreme Remix) (Clean) (Extended) | CLEAN | 0.142 | Clean | CLEAN (confirmado por el usuario) |
| 04 | Like Glue | EXPLICIT | 0.576 | Sin etiqueta | EXPLICIT (confirmado por el usuario) |
| 05 | Doo Wop (That Thing) | EXPLICIT | 0.818 | Sin etiqueta | EXPLICIT (confirmado por el usuario) |
| 06 | Linkin Park — Somewhere I Belong (Official Music Video) [4K UPGRADE] | EXPLICIT | 0.540 | Sin etiqueta | EXPLICIT (confirmado por el usuario) |
| 07 | P.O.D. — Goodbye for Now (Official Music Video) | CLEAN | 0.065 | Sin etiqueta | CLEAN (confirmado por el usuario) |
| 08 | P.O.D. — Youth of the Nation (Official Music Video) [HD] | EXPLICIT | 0.474 | Sin etiqueta | EXPLICIT (confirmado por el usuario) |

## Análisis

- **Ejecución del demo.** Los ocho archivos produjeron una predicción. Seis quedaron como EXPLICIT (75 %) y dos como CLEAN (25 %). Estos porcentajes describen la distribución de las predicciones.
- **Versiones etiquetadas como limpias.** En la prueba 01, el usuario confirmó que la versión es explícita aunque el nombre diga «Clean Short Edit». La predicción EXPLICIT fue correcta. En la prueba 03, la predicción CLEAN coincide con el nombre de la versión y su verificación sigue pendiente.
- **Distancia al umbral.** La prueba 08 fue la más cercana al umbral, con un puntaje de 0.474, es decir, 0.124 por encima de 0.35.
- **Alcance de la evaluación.** La prueba 01 tiene una clase de referencia confirmada por el usuario. Las otras siete tienen pendiente la verificación manual. Para calcular exactitud, precisión, recall o F1 del flujo completo hace falta una etiqueta de referencia para cada MP3. La vista previa de Colab cubre solo el comienzo del texto y el MLP usa la transcripción completa.
- **Idioma.** Esta configuración fuerza inglés. El reporte no incluye pruebas del flujo multilingüe. Para evaluar canciones en español con el MLP actual habría que validar la transcripción multilingüe y la traducción al inglés, especialmente en fragmentos con jerga.

## Conclusión

El demo completó el recorrido de MP3 a predicción en los ocho casos y produjo ambas clases. La prueba 01 muestra que el filtro detectó contenido explícito en un archivo etiquetado como limpio. Para evaluar el rendimiento en el conjunto, queda por verificar la clase de las otras siete versiones.

## Anexo — Salidas de Colab

### Prueba 01 — In Da Club

**Predicción:** EXPLICIT. **Puntaje:** 0.674. **Umbral:** 0.35.
**Verificación manual:** el usuario confirmó que esta versión es EXPLICIT. La predicción del MLP fue correcta.

#### Salida original de Colab

    50 Cent - In Da Club (Quinoa Jones Edit) (Clean Short Edit).mp3(audio/mpeg) - 7731735 bytes, last modified: 9/12/2026 - 100% done

    Saving 50 Cent - In Da Club (Quinoa Jones Edit) (Clean Short Edit).mp3 to 50 Cent - In Da Club (Quinoa Jones Edit) (Clean Short Edit).mp3 Transcribiendo en inglés con Whisper small.en…

    100%|███████████████████████████████████████| 461M/461M [00:05<00:00, 82.9MiB/s]

    Resultado: EXPLICIT | puntaje EXPLICIT: 0.674 | umbral: 0.35 Vista previa de la transcripción: Go, go, go, go, go, go, go. Go, go, go, go, go, go, go. Go, shawty, it's your birthday. We gon' party like it's your birthday. We gon' sit for Cardi like it's your birthday. And you know we don't give a fuck, it's not your birthday. You can find me in the club, bottle full of bull. My mouth got what you need if you need to feel the buzz. I'm gonna have a sense I ain't in to make it love. So come g

### Prueba 02 — Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson)

**Predicción:** EXPLICIT. **Puntaje:** 0.604. **Umbral:** 0.35.
**Verificación manual:** pendiente. La transcripción de Whisper incluye una palabra explícita.

#### Salida original de Colab

    1. Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson).mp3(audio/mpeg) - 12002605 bytes, last modified: 2/1/2025 - 100% done

    Saving Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson).mp3 to Beautiful (feat. Pharrell Williams & Uncle Charlie Wilson).mp3 Transcribiendo en inglés con Whisper small.en… Resultado: EXPLICIT | puntaje EXPLICIT: 0.604 | umbral: 0.35 Vista previa de la transcripción: Oh, oh, oh, oh Hey, hey, hey, game Oh, yeah, oh, oh, oh Hey, hey, hey, game Oh, yeah, there's something about you Beautiful Just want you to know About my favorite girl I'll hit a something about you, beautiful I just want you to know you're my favorite girl I'll hit a something about you I know you gon' lose it, this new Snoop shit Come on baby boo, you gots to get into it Goin' full with the pl


### Prueba 03 — Ed Sheeran, Shape Of You (Bpm Supreme Remix) (Clean) (Extended)

**Predicción:** CLEAN. **Puntaje EXPLICIT:** 0.142. **Umbral:** 0.35.
**Verificación manual:** pendiente. La predicción coincide con la etiqueta «Clean» del nombre del archivo.

#### Salida original de Colab

    Saving Ed Sheeran - Shape Of You (Bpm Supreme Remix) (Clean) (Extended).mp3 to Ed Sheeran - Shape Of You (Bpm Supreme Remix) (Clean) (Extended).mp3
    Transcribiendo en inglés con Whisper small.en…
    Resultado: CLEAN | puntaje EXPLICIT: 0.142 | umbral: 0.35
    Vista previa de la transcripción:
    I'm gonna start up a conversation with just me and trust me I'll give it a just bounce My hands stop and I'm hand on the jukebox and then we start to dance And now I'm singing like girl you know I want your love Your love will turn eight for somebody like me I'm coming now, follow my lead I may be crazy, don't mind me Say, boy, let's not talk too much That boy my waist and put that body on me I'm


### Prueba 04 — Like Glue

**Predicción:** EXPLICIT. **Puntaje EXPLICIT:** 0.576. **Umbral:** 0.35.
**Verificación manual:** pendiente. Conviene cotejar la transcripción con el audio antes de determinar si la predicción es correcta.

#### Salida original de Colab

    1. Like Glue.mp3(audio/mpeg) - 9364212 bytes, last modified: 12/13/2023 - 100% done

    Saving Like Glue.mp3 to Like Glue.mp3 Transcribiendo en inglés con Whisper small.en… Resultado: EXPLICIT | puntaje EXPLICIT: 0.576 | umbral: 0.35 Vista previa de la transcripción: Yeah, yeah, yeah, yeah, yeah, yeah, yeah Feel that chair now, yeah, yeah Shound up all, so me go so lean But I don't really care what people say I don't really watch what them quads do Still I got the sticks to my guns like glue And I'm under play number two All I know is that time is just getting jed Need a lot of the trees up in my head Had a lot of them jail in my bed to run that rear end Well


### Prueba 05 — Doo Wop (That Thing)

**Predicción:** EXPLICIT. **Puntaje EXPLICIT:** 0.818. **Umbral:** 0.35.
**Verificación manual:** pendiente.

#### Salida original de Colab

    1. Doo Wop (That Thing).mp3(audio/mpeg) - 12885892 bytes, last modified: 2/1/2025 - 100% done

    Saving Doo Wop (That Thing).mp3 to Doo Wop (That Thing).mp3 Transcribiendo en inglés con Whisper small.en… Resultado: EXPLICIT | puntaje EXPLICIT: 0.818 | umbral: 0.35 Vista previa de la transcripción: Remember back on the bully when Kat used to harmonize like Yo, my men and my women don't forget about the day This is not the most of king, it's about a thing Feel real good when you come up and lick two shots on the app I put in my whip, I give, I give, I give, I give Three weeks since you were looking for your friend The one you left hidden and never called you again Remember when he told you he


### Prueba 06 — Linkin Park, Somewhere I Belong

**Predicción:** EXPLICIT. **Puntaje EXPLICIT:** 0.540. **Umbral:** 0.35.
**Verificación manual:** pendiente.

#### Salida original de Colab

    1. Somewhere I Belong (Official Music Video) [4K UPGRADE] – Linkin Park - Linkin Park.mp3(audio/mpeg) - 7229022 bytes, last modified: 12/8/2026 - 100% done

    Saving Somewhere I Belong (Official Music Video) [4K UPGRADE] – Linkin Park - Linkin Park.mp3 to Somewhere I Belong (Official Music Video) [4K UPGRADE] – Linkin Park - Linkin Park.mp3 Transcribiendo en inglés con Whisper small.en… Resultado: EXPLICIT | puntaje EXPLICIT: 0.540 | umbral: 0.35 Vista previa de la transcripción: When this began I had nothing to say and I'd get lost in the nothingness inside of me I was confused and I let it all out of mind that I'm not the only person with these things in mind But all of me can see the words revealed as the only real thing that I've got left to feel Just stuck, hollow and alone in the bones, it's my own in the bones It's my own I wanna heal, I wanna feel what I thought wa


### Prueba 07 — P.O.D., Goodbye for Now

**Predicción:** CLEAN. **Puntaje EXPLICIT:** 0.065. **Umbral:** 0.35.
**Verificación manual:** pendiente.

#### Salida original de Colab

    1. P.O.D. - Goodbye for Now (Official Music Video) - P.O.D. Videos.mp3(audio/mpeg) - 9468865 bytes, last modified: 12/8/2026 - 100% done

    Saving P.O.D. - Goodbye for Now (Official Music Video) - P.O.D. Videos.mp3 to P.O.D. - Goodbye for Now (Official Music Video) - P.O.D. Videos.mp3 Transcribiendo en inglés con Whisper small.en… Resultado: CLEAN | puntaje EXPLICIT: 0.065 | umbral: 0.35 Vista previa de la transcripción: I can still see the light at the end of the tunnel shine through the dark times even when I lose my mind but it feels like no one in the world is listening and I can't ever seem to make the right decisions. I walk around in the same haze, I'm still caught in my same ways. I'm losing time in these strange days but somehow I always know the right things to say. I don't know what time it is or who's


### Prueba 08 — P.O.D., Youth of the Nation

**Predicción:** EXPLICIT. **Puntaje EXPLICIT:** 0.474. **Umbral:** 0.35.
**Verificación manual:** pendiente.

#### Salida original de Colab

    1. P.O.D. - Youth of the Nation (Official Music Video) [HD] - P.O.D. Videos.mp3(audio/mpeg) - 7854288 bytes, last modified: 12/8/2026 - 100% done

    Saving P.O.D. - Youth of the Nation (Official Music Video) [HD] - P.O.D. Videos.mp3 to P.O.D. - Youth of the Nation (Official Music Video) [HD] - P.O.D. Videos (1).mp3 Transcribiendo en inglés con Whisper small.en… Resultado: EXPLICIT | puntaje EXPLICIT: 0.474 | umbral: 0.35 Vista previa de la transcripción: Last day of the rest of my life I wish I wouldn't know Cause I didn't kiss my mama goodbye I didn't tell her that I loved her How much I care to fake my pulse for all the talks and all the wisdom he shared Unaware I just did what I always do Every day the same routine before I skate off to school But who knew that this day wasn't like the rest Instead of taking the test off to two to the chest Cal
