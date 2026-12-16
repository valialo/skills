---
name: programar-tu-contenido
description: Pide a Valialo el contenido para redes de un inmueble del agente inmobiliario (reels, posts, carrusel, historias y los textos de cada red, con su marca) y lo programa en sus redes con los conectores de su propia IA, solo con su sí escrito. Úsala cuando el usuario pide contenido, reels, posts, un carrusel o historias de un inmueble suyo, su semana de contenido, el texto del aviso para portales, o quiere programar o agendar lo que Valialo le entregó.
---

# Contenido para tus redes y programarlo

Valialo arma el contenido de un inmueble del agente inmobiliario y lo entrega en un visor, con cada pieza y su texto para copiar y descargar. Las imágenes y los videos se arman con las fotos reales del inmueble, sus datos y plantillas de diseño: ningún modelo de IA crea imágenes, video ni voz. Las piezas llevan su marca y ninguna marca de Valialo. Valialo no publica ni programa: lo hace la IA del usuario, con el conector de redes que él tenga, y solo con su sí.

## Pedir el contenido

1. Llama a `valialo_contenido` con:
   - `inmueble`: el código del inmueble en Valialo, como i005723. Sin él, Valialo lista los inmuebles publicados del usuario.
   - `variante`: `inmueble` (todo el paquete), `pieza` (una sola), `campana` (piezas para anuncios pagados) o `semana` (7 días de contenido con su calendario, de 1 a 3 inmuebles con sus códigos separados por comas).
   - `pieza`, con la variante pieza: reel, reel_ritmo, reel_ficha, post, carrusel o historia.
   - `destacar`: lo que el usuario quiere destacar, con sus palabras.
2. Si el usuario la pidió, llámala de una vez, sin consultar el saldo ni pedir confirmación.
3. Si responde que la tarea sigue en curso, espera unos minutos y llama a `valialo_tarea` con el código de la tarea.
4. Muestra el enlace al visor tal cual, con los textos y las piezas que entrega Valialo.

Para el texto del aviso en portales (títulos, descripciones y viñetas), usa `valialo_copy_inmueble` con el código del inmueble o sus datos: tipo, operación, precio, zona y área.

## Leer lo que entregó Valialo

- El visor es un enlace que termina en `/e/` y un código de 10 caracteres. Su versión en JSON es el mismo enlace con `.json` al final.
- En el JSON están:
  - `piezas`: cada una con `tipo` (reel, post, lamina o historia), `estilo`, `orden`, `texto` y sus `archivos` (`url`, `formato`, `ancho`, `alto`). Las láminas son un carrusel, en su orden.
  - `textos`: el de Instagram, Facebook y TikTok, el de WhatsApp para grupos y listas, y una línea para el estado.
  - `calendario`, en la semana: la fecha, la hora, la pieza y la red de cada día.
  - `vence`: después de esa fecha los archivos ya no se pueden bajar.

## Proponer el calendario

1. Revisa qué conector de redes tiene el usuario en su IA y qué redes tiene conectadas. Si no tiene ninguno, dile que puede publicar a mano desde el visor, con «Copiar» y «Descargar», y no sigas.
2. Arma una tabla con día, hora, red, pieza y el texto que va. Solo con las redes conectadas.
3. Si el JSON trae `calendario`, úsalo. Si no, reparte la semana: un reel el primer día, el post al día siguiente, el carrusel a mitad de semana, las historias en días sin reel y los otros reels en días distintos. Usa la hora que prefiera el usuario; si no la dice, propón el mediodía en su zona horaria.
4. Cada pieza va con el texto de su red. Las historias van sin texto.
5. Pregunta una sola vez: «¿Lo programo así? Escribe sí para programarlo, o dime qué cambio.»

## Programar, solo con su sí

- No programes ni publiques nada sin un sí escrito del usuario a esa tabla. Un cambio de fecha, hora, red o texto es una tabla nueva y otro sí.
- Deja cada pieza programada en su fecha y hora. No publiques al instante.
- Usa los archivos del JSON tal como están, sin cambiar las imágenes ni los videos.
- Al terminar, muestra la tabla con lo que quedó programado y lo que no, con el motivo.

## Reglas

- Valialo no publica ni programa, y no guarda claves ni tokens de las redes del usuario. Lo hace el conector de redes del usuario, en su cuenta.
- La música de los reels la pone el usuario desde la app de cada red.
- No inventes datos del inmueble ni cambies los textos de Valialo.
- Para anuncios pagados en Facebook e Instagram, usa la skill de tus anuncios.
- No des montos del costo de memoria. Al terminar la tarea, Valialo indica cuánto costó.
