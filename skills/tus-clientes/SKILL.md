---
name: tus-clientes
description: "Lleva con Valialo el CRM del agente inmobiliario: a quién escribirle hoy y por qué, en qué etapa va cada cliente o propietario, quién no responde, recordatorios y lo nuevo de la red para lo que busca cada cliente. Úsala cuando el usuario pregunta a quién le escribe, cómo están sus clientes o qué sabe de una persona, quiere anotar o actualizar a un cliente o un propietario, importar una lista, pide que le recuerdes algo o quiere ver su embudo."
---

# Tus clientes con Valialo

«Tus clientes» es el CRM del agente inmobiliario. Guarda a cada cliente y a cada propietario con lo que busca o vende, su etapa y su próximo paso, y se llena solo con sus tareas: búsquedas para un cliente, opciones enviadas, visitas e informes de precio. Valialo nunca les escribe a sus clientes: tú escribes el mensaje y el agente inmobiliario lo manda desde su WhatsApp. Desde la IA del usuario es gratis.

## La primera vez

Si Valialo responde que hace falta aceptar la sección «Tus clientes» del permiso, muéstrale el texto y el enlace al usuario. Solo si acepta, vuelve a llamar con lo mismo y `acepto: true`.

## Consultar

Llama a `valialo_clientes` con la `vista`:

- `hoy` (por defecto): a quién escribirle hoy, con el motivo de cada persona.
- `todos`: todas por etapa, con filtros de `etapa`, `rol` (busca u ofrece) y `origen`.
- `ficha`: todo de una persona, con su `nombre` o su `id`. Si hay varias con ese nombre, pregunta cuál y pide la ficha con su `id`.
- `sin_respuesta`: quienes llevan días sin responder.
- `dormidos`: quienes llevan 30 días sin contacto.
- `propietarios`: cada propietario con lo de la semana de su inmueble.
- `embudo`: cuántas personas hay en cada etapa.

## Escribir el mensaje

- Para cada persona, escribe el mensaje listo con su contexto y con las `reglas_del_mensaje` que trae la respuesta: hasta 300 caracteres, con su primer nombre, una sola pregunta o un solo paso, y solo con los datos de su ficha.
- Sin comisión ni honorarios, sin otros agentes, sin enlaces de portales y sin juicios de precio. Un precio va siempre con su moneda.
- Si la persona tiene `escribir_url`, agrégale el mensaje con `?text=` para que el agente inmobiliario lo abra en su WhatsApp y lo mande.
- Muestra también el enlace a la página de Tus clientes tal cual.

## Anotar y actualizar

- Llama a `valialo_guardar_cliente` con los campos que leíste de lo que mandó el usuario (un chat, una nota de voz, una captura o una lista): `nombre`, `telefono` con código de país, `rol` (busca u ofrece), `operacion`, `criterios` (tipo, zonas, presupuesto, moneda, dormitorios y extras) o `inmueble_id` y `precio_esperado`, `etapa`, `origen`, `ultimo_contacto`, `ultima_respuesta`, `proximo_paso`, `proximo_en`, `fijado` y una `nota` corta.
- Valialo busca a la persona por teléfono y por nombre: si existe, la actualiza; si no, la crea. Si hay dos con el mismo nombre, pregunta cuál.
- Para una lista, manda `personas`, de 100 en 100.
- Para borrar a una persona, confirma antes con el usuario y llama con `borrar: true`. No se puede deshacer.
- Nunca guardes documentos de identidad, ingresos, deudas, datos de bancos, salud, religión ni política.

## Recordatorios

- Llama a `valialo_recordar` con `cuando` (una vez) o `regla` (días y hora, para repetir), el `texto`, y el cliente con `cliente_id` o `nombre` si es sobre una persona.
- Puedes dejar en `mensaje` el mensaje listo para el cliente.
- Por correo es gratis y es el canal por defecto. Por WhatsApp (`canal: "whatsapp"`) se cobra cuando sale.
- «Tu día» es un recordatorio que se repite con a quién escribirle (`tipo: "tu_dia"`). El resumen semanal va por correo (`tipo: "semana"`).
- Para cancelar uno, llama con `cancelar_id`.

## Lo que busca cada cliente

Cuando el agente inmobiliario busca para un cliente, pasa su nombre en `cliente` de `valialo_buscar`. Esa búsqueda queda guardada en su ficha, y cuando entra a la red un inmueble que le sirve, la persona sube en la vista de hoy.

## Reglas

- Los datos de los clientes que manda el agente inmobiliario quedan en su cuenta de Valialo y nadie más los ve. En una cuenta de equipo, el dueño ve a todas las personas y cada miembro ve las suyas.
- Valialo nunca les escribe a sus clientes. Solo le escribe al agente inmobiliario cuando sale un recordatorio que él pidió.
- Llama a cada uno «cliente», «propietario» o «persona», nunca «lead». Usa solo lo que trae Valialo y no inventes datos.
