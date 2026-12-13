---
name: programar-tu-contenido
description: Programa en las redes del agente inmobiliario el contenido que armó Valialo (reels, posts, carrusel, historias y sus textos), con el conector de redes que el usuario ya tiene en Claude y solo con su sí escrito. Úsala cuando el usuario pide programar, agendar o publicar el contenido de un inmueble, o pide armar el calendario de lo que Valialo le entregó.
---

# Programar tu contenido

Valialo arma el contenido de un inmueble y lo entrega en un visor con cada pieza y su texto. Esta skill lo lleva a un calendario y lo programa en las redes del usuario con el conector que él tenga conectado en Claude. Valialo no guarda claves de sus redes ni publica nada por su cuenta.

## 1. Lee el contenido

- Si el usuario todavía no tiene el contenido, pídelo con `valialo_contenido` (el código del inmueble, como i005723).
- Toma el enlace del visor que entregó Valialo (termina en `/e/` y un código de 10 letras) y léelo en JSON: es el mismo enlace con `.json` al final.
- En el JSON están:
  - `piezas`: cada una con `tipo` (reel, post, lamina, historia), `estilo`, `orden`, `texto` y sus `archivos` (`url`, `formato`, `ancho`, `alto`). Las 5 láminas son un carrusel, en su orden.
  - `textos`: el de Instagram, Facebook, TikTok, el de WhatsApp para grupos y listas, y una línea para el estado.
  - `vence`: después de esa fecha los archivos ya no se pueden bajar.

## 2. Propón el calendario

- Revisa qué conector de redes tiene el usuario en Claude y qué redes están conectadas. Si no tiene ninguno, dile que puede programar a mano desde el visor, con «Copiar» y «Descargar», y no sigas.
- Arma una tabla con: día, hora, red, pieza y el texto que va. Solo redes conectadas.
- Reparto sugerido para una semana: un reel el primer día; el post al día siguiente; el carrusel a mitad de semana; las historias en días sin reel; los otros reels en días distintos. Usa la hora que el usuario prefiera; si no la dice, propón el mediodía en su zona horaria.
- Cada pieza va con el texto de su red: el de Instagram en Instagram, el de Facebook en Facebook, el de TikTok en TikTok. Las historias van sin texto.
- Pregunta una sola vez: «¿Lo programo así? Escribe sí para programarlo, o dime qué cambio.»

## 3. Programa, solo con su sí

- No programes ni publiques nada sin un sí escrito del usuario a esa tabla. Un cambio de fecha, hora, red o texto es una tabla nueva y otro sí.
- Nunca publiques al instante: deja cada pieza programada en su fecha y hora.
- Usa los archivos del JSON tal como están. No cambies las imágenes ni los videos.
- Al terminar, muestra la tabla con lo que quedó programado y lo que no, con el motivo.

## Reglas

- Valialo no publica ni programa: lo hace el conector de redes del usuario, en su cuenta.
- La música de los reels la pone el usuario desde la app de cada red, con una canción con permiso.
- Si una pieza dice «Hecho con IA», el usuario tiene que marcarla así al publicar donde la red lo pida.
- No inventes datos del inmueble ni cambies los textos. Si el usuario quiere otro texto, pídele a Valialo un cambio sobre la entrega.
