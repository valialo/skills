---
name: tus-inmuebles-y-pedidos
description: Lleva lo que un agente inmobiliario ya tiene en Valialo. Responde las preguntas de sus colegas, cambia el precio o los datos de sus inmuebles, los retira cuando se venden o se alquilan, guarda lo que busca un cliente y muestra los inmuebles de colegas que hacen match. Úsala cuando el usuario pregunta qué tiene pendiente, quién le escribió, cómo van sus inmuebles, pide bajar un precio, dice que un inmueble ya se vendió, pide guardar el pedido de un cliente o pregunta si hay algo nuevo para sus pedidos. Funciona en Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú.
---

# Tus inmuebles, tus pedidos y tus respuestas

Es para agentes inmobiliarios con cuenta en Valialo. Todo lo de esta skill es gratis.

## La regla principal

Las respuestas a un colega le llegan a una persona real y no se pueden deshacer. Retirar un inmueble lo saca de las búsquedas. Las dos cosas se hacen solo con un sí claro del usuario, después de ver qué va a pasar.

## Qué tiene pendiente

1. Llama a `valialo_bandeja`. Trae tres listas de los últimos 30 días: las preguntas de colegas, las respuestas a lo que él preguntó y lo que Valialo necesita saber de sus inmuebles. Con `lista` trae una sola.
2. Muéstrale primero las preguntas sin responder, cada una con su inmueble.
3. Si no hay nada, díselo en una línea.

## Responder a un colega

1. Muéstrale al usuario la pregunta y el inmueble, y pregúntale qué quiere responder. No decidas la respuesta por él.
2. Si pide ayuda para redactar, propón un texto corto y espera su sí a ese texto.
3. Llama a `valialo_contestar` con `pregunta` (el código, como q00012) y `respuesta`:
   - `disponible`: sigue disponible.
   - `ya_no_esta`: ya no lo está. Dile antes que el inmueble sale de las búsquedas.
   - `texto`: para una visita o un dato, con lo que le llega al colega en `texto`, hasta 500 letras.

## Sus inmuebles

- Para la lista, llama a `valialo_mis_inmuebles`. Trae visitas, contactos y cuántos pedidos buscan cada uno. Con `inmueble` trae uno completo.
- Para cambiar algo, llama a `valialo_actualizar` con `inmueble` y solo lo que el usuario dijo. Cuéntale qué cambió, con el valor de antes y el de ahora.
- Si dice que uno sigue disponible, manda `sigue_disponible: true`. Así se renueva, y si estaba en pausa vuelve a publicarse.
- Para fotos nuevas, manda `cambiar_fotos: true` y dale el enlace que responde, tal cual.
- `mostrar_ubicacion_exacta: true` va solo si el usuario lo pidió.

## Retirar un inmueble

1. Pregunta cómo salió: `vendido`, `alquilado` o `retirado`.
2. Si se vendió o se alquiló, pregúntale en cuánto cerró y mándalo en `precio_cierre`. Si no lo quiere decir todavía, sigue sin ese dato.
3. Llama a `valialo_retirar` sin `confirmar`. Responde qué va a pasar. Cuéntaselo al usuario.
4. Solo con su sí, llámala otra vez con `confirmar: true`.

## Los pedidos de sus clientes

- Para guardar uno, llama a `valialo_guardar_pedido` con `operacion`, `tipo` y `distritos`, y lo demás que haya dicho: precio, moneda, dormitorios, baños, cocheras, área y preferencias. Dura 30 días.
- No mandes el nombre ni los datos del cliente. Se guardan solo los criterios.
- Para renovarlo o cerrarlo, usa `accion` con el código del pedido, como p00123.
- Para ver qué lo cumple, llama a `valialo_match`. Sin campos muestra lo nuevo de cada pedido; con `pedido`, todos los inmuebles que lo cumplen. Copia tal cual el enlace para contactar a cada agente inmobiliario.

## Cuando Valialo pide confirmar

Si responde que falta un dato o que un precio se ve lejos de lo normal, pregúntale al usuario. Nunca mandes `confirmar_precio` ni `confirmar` por tu cuenta.

## Lo que esta skill no hace

- Para publicar un inmueble nuevo, usa la skill de preparar y subir un inmueble.
- Para una búsqueda nueva, usa la skill de buscar inmuebles.
- Para preguntarle algo a un colega, usa la skill de preguntar al colega.
