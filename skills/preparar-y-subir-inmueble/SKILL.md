---
name: preparar-y-subir-inmueble
description: Prepara un inmueble del agente inmobiliario y lo publica gratis en la red de Valialo, desde su aviso, un enlace o sus notas. Junta los datos, pide en una sola lista lo que falta, escribe el título y la descripción sin teléfonos ni correos, ayuda a elegir las fotos y publica solo con su sí. Úsala cuando el usuario quiere publicar, subir o anunciar en Valialo un departamento, una casa, una oficina, un local o un terreno suyo, o pasa un aviso suyo para publicarlo. Funciona en Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú.
---

# Preparar y subir un inmueble

Publicar en Valialo es gratis. El inmueble sale en las búsquedas de otros agentes inmobiliarios de su país, con el número del usuario en el botón de contacto. Valialo publica solo cuando el usuario vio el resumen y dijo que sí.

## La regla principal

No inventes datos. Lo que el aviso o el usuario no dicen, se pregunta. Esto vale también para el título y la descripción: solo llevan lo que está en los datos o se ve en sus fotos.

## 1. Junta los datos

1. Lee lo que te dio el usuario: el texto de su aviso, un enlace, un documento, sus notas o sus fotos. Si el enlace no abre, pídele el texto.
2. Saca estos campos:
   - `operacion`: venta o alquiler. Si el inmueble se vende y también se alquila, son dos publicaciones: haz una y después la otra.
   - `tipo`: departamento, casa, oficina, local (comercial), local_industrial (galpón, nave, bodega o almacén) o terreno.
   - `precio` y `moneda`. En alquiler, el precio de un mes. Si el aviso dice «$» y en su país se usan dos monedas, pregunta cuál es.
   - `zona`: distrito, colonia, barrio, comuna, sector o corregimiento. Si hay varias con ese nombre, con su ciudad.
   - `direccion`: su dirección con número, o `enlace_maps`: el enlace de Google Maps del inmueble, en ese orden. Pide primero la dirección, que queda en privado.
   - `area_construida`, `area_terreno` y `area_total`, en m².
   - `dormitorios` y `banos`, obligatorios en departamentos y casas.
   - `estacionamientos`, `piso`, `anio` y `mantenimiento`, si los tiene.
3. Si el aviso es de otro agente inmobiliario, pregúntale al usuario si tiene permiso para publicarlo. Sin ese permiso, no sigas.

## 2. Pide lo que falta en una sola lista

Antes de preguntar, llama a `valialo_publicar` con todo lo que ya tienes. Guarda un borrador y responde con `faltan` y `detalle`: todo lo que falta, de una vez. Pásale esa lista al usuario en un solo mensaje, con sus palabras. No preguntes dato por dato.

Guarda el código del borrador, como i000123, y mándalo en `inmueble` en cada llamada siguiente. El borrador dura 7 días.

Algunas respuestas piden una decisión del usuario:

- `zona` con `zonas_parecidas`: muéstrale esas zonas y que elija.
- `zona` porque el punto del mapa cae en otra: pregúntale cuál es la correcta y manda la zona o el enlace corregido.
- `es_otro`: ya tiene publicado uno muy parecido. Muéstrale `parecido_pagina`. Si es otro inmueble, llama con `es_otro: true`. Si es el mismo, para ahí.
- `confirmar_precio`: el precio queda lejos de lo que se publica en la zona. Que revise el precio, la moneda y el área. Si están bien, llama con `confirmar_precio: true`.

Nunca mandes `es_otro` ni `confirmar_precio` por tu cuenta.

## 3. Escribe el título y la descripción

- Título: hasta 80 letras, con el tipo, la zona y un dato que lo distinga. Por ejemplo: «Departamento con terraza en Roma Norte».
- Descripción: hasta 1,000 letras. Primero lo que más pesa al elegir (ambientes, luz, vista, estado), después el edificio y la zona.
- Sin teléfonos, correos, enlaces ni nombres de portales. Los colegas escriben con el botón de la página.
- Sin decir para qué personas es: ni edad, ni familia, ni origen, ni religión.
- Sin promesas de ganancia ni juicios sobre el precio.

Si el usuario ya tiene un título y una descripción, respétalos y quita solo los contactos.

## 4. Ayuda a elegir las fotos

Hacen falta 5 fotos o más, y hasta 10. Deben ser horizontales y de 1,024 píxeles de ancho o más. No pasan las que muestran un teléfono, la cara de una persona, un documento o una captura de pantalla, ni las repetidas, las borrosas y las muy oscuras.

Si puedes ver las fotos, propón el orden: primero la que mejor muestra el inmueble (la sala, la fachada o la vista), después sala, comedor, cocina, dormitorios, baños y áreas comunes. Que el usuario elija la portada.

Hay dos formas de mandarlas:

- Si son enlaces que empiezan con https y abren sin clave, van en `fotos`, en orden. La primera es la portada.
- Si están en el celular o en la conversación, dale al usuario `subir_fotos_url`, tal cual. Ahí las sube, las ordena y también puede publicar. El enlace dura 48 horas y es solo para ese inmueble: que no lo comparta.

Si Valialo responde `fotos_rechazadas`, dile cuáles son y por qué, y cuántas faltan. Si responde que sigue revisando las fotos, espera un minuto y llama de nuevo con el mismo código.

## 5. Muestra el resumen y pide el sí

1. Cuando todo está completo, Valialo responde `confirmar_datos` con el resumen. Muéstralo entero, tal como llega, con el enlace a los términos si lo trae.
2. Pregunta: «¿Lo publico?».
3. Solo con un sí claro del usuario a ese resumen, llama a `valialo_publicar` con `inmueble` y `confirmar: true`.
4. Si el usuario cambia algo, manda el cambio sin `confirmar`, muéstrale el resumen nuevo y pregunta otra vez.

Un «publícalo» dicho antes de ver el resumen no cuenta como el sí.

## 6. Entrega la página

Con `entregada`, dale al usuario el enlace de la página de su inmueble y cuántos pedidos activos lo buscan, si los hay. Si Valialo responde `no_disponible`, dile el motivo tal como llega y no insistas.

## Lo que esta skill no hace

- Para saber el precio de mercado antes de publicar, usa la skill de precio de mercado.
- Para el contenido de sus redes, usa la skill de contenido.
- No publica en otros portales.
- Fuera de los siete países, dile al usuario que Valialo no publica ahí.
