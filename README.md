# Valialo para Claude

Valialo hace tus tareas inmobiliarias desde la IA que ya usas. Con este plugin, Claude sabe cuándo y cómo usar el conector de Valialo para averiguar el precio de mercado de un inmueble, buscar inmuebles en venta y alquiler para ti o para tu cliente, armar una página de opciones con la marca de tu inmobiliaria, preguntarle al colega que publicó un inmueble, publicar y llevar tus inmuebles, guardar los pedidos de tus clientes, revisar y preparar contratos, llevar a tus clientes, armar el contenido de un inmueble para tus redes, armar tu presentación para captar, llevar tus anuncios en Facebook e Instagram y revisar tus tareas y tu saldo.

Valialo trabaja con inmuebles de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú, y responde en español.

## Qué trae

| Skill | Para qué sirve |
|---|---|
| precio-de-mercado | El precio de mercado de un inmueble, con rango, comparables e informe |
| buscar-inmuebles | Buscar casas, departamentos, oficinas, locales y terrenos, ver más y afinar |
| preparar-y-subir-inmueble | Preparar un inmueble tuyo desde su aviso o tus notas y publicarlo gratis en Valialo, con tu sí |
| tus-inmuebles-y-pedidos | Responder a tus colegas, cambiar o retirar tus inmuebles, guardar lo que busca un cliente y ver qué hace match |
| enviar-opciones | Una página con hasta 12 inmuebles para tu cliente, con tu marca |
| preguntar-al-colega | Preguntar por WhatsApp al colega si un inmueble sigue disponible, pedir una visita o un dato |
| mis-tareas | Tus tareas, sus entregas, sus recibos y tu saldo |
| contratos-inmobiliarios | Revisar el contrato que te pasaron, preparar uno nuevo o pedir la plantilla del país en Word |
| documentos-inmobiliarios | La presentación para captar, la comparación de opciones y el informe al propietario, con tu marca |
| programar-tu-contenido | Programar en tus redes el contenido que Valialo arma con las fotos reales de tu inmueble, con los conectores de tu propia IA y tu sí |
| tus-anuncios | Armar, encender con tu sí y revisar tus anuncios de Facebook e Instagram, con el reporte para el propietario |
| tus-clientes | Tu CRM: a quién escribirle hoy, en qué va cada cliente, tus recordatorios y lo nuevo para lo que busca cada uno |

Además declara el conector remoto de Valialo en `https://valialo.com/mcp`, el mismo que está publicado en el directorio de Claude.

## Qué hace y qué envía

- El plugin solo contiene instrucciones en texto (las skills) y la dirección del conector. No trae scripts, hooks, comandos ni programas.
- Las herramientas corren en el servidor de Valialo, en `https://valialo.com/mcp`. Claude le envía lo que el usuario pide para cada tarea: por ejemplo, la dirección y las áreas de un inmueble, o la zona y el presupuesto de una búsqueda.
- La tarea de preguntar al colega le escribe por WhatsApp a una persona real, la que publicó el inmueble, y solo después de que el usuario lo confirma.
- Publicar un inmueble guarda un borrador y lo publica solo después de que el usuario ve el resumen y lo confirma. La dirección exacta queda en privado, salvo que el usuario pida mostrarla.
- Responder a un colega le llega a una persona real, y retirar un inmueble lo saca de las búsquedas. Las dos cosas se hacen solo después de que el usuario lo confirma. De los pedidos se guardan los criterios, sin el nombre del cliente.
- Tus anuncios enciende una campaña o sube su presupuesto solo después de que el usuario ve la vista previa y lo confirma. Valialo no guarda claves ni tokens de Meta ni de tus redes: programar y anunciar usan los conectores de tu propia IA.
- Tus clientes guarda en tu cuenta de Valialo los datos de tus clientes que tú le mandas, y solo tú los ves. En una cuenta de equipo, el dueño ve a todas las personas y cada miembro ve las suyas.
- Para usar las tareas, el usuario entra con su número de WhatsApp en la pantalla de Valialo. El plugin no guarda claves ni tokens.
- Valialo trata los datos según su política de privacidad: https://valialo.com/privacidad

## Cómo empezar

1. Instala el plugin y conecta Valialo cuando Claude lo pida.
2. Entra con tu número de WhatsApp.
3. Pide una tarea con tus palabras, por ejemplo: «¿Cuál es el precio de mercado de un departamento de 90 m² en Miraflores, Lima?»

Valialo cobra por tarea y hay tareas gratis para probar. Al terminar cada tarea te dice cuánto costó y cuánto saldo te queda. Los planes están en https://valialo.com/precios.

## Quién está detrás

Valialo es un producto de Valia USA Corp. Más información y contacto: https://valialo.com/empresa

## In English

Valialo is an AI agent for real estate agencies and agents in Latin America. This plugin teaches Claude to use the Valialo connector (`https://valialo.com/mcp`) to get the market price of a property, search listings for sale and rent, send a branded page of options to a client, ask the listing agent a question over WhatsApp, publish and manage listings, save what clients are looking for, answer colleagues, review and draft contracts, keep track of clients, create social media content for a property, build listing presentations, run Facebook and Instagram ads and review past tasks. It covers Argentina, Chile, Colombia, Ecuador, Mexico, Panama and Peru and works in Spanish. The plugin contains only text skills and the connector address, with no scripts or hooks.
