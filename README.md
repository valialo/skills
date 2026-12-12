# Valialo para Claude

Valialo hace tus tareas inmobiliarias desde la IA que ya usas. Con este plugin, Claude sabe cuándo y cómo usar el conector de Valialo para averiguar el precio de mercado de un inmueble, buscar inmuebles en venta y alquiler para ti o para tu cliente, armar una página de opciones con la marca de tu inmobiliaria, preguntarle al colega que publicó un inmueble y revisar tus tareas y tu saldo.

Valialo trabaja con inmuebles de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú, y responde en español.

## Qué trae

| Skill | Para qué sirve |
|---|---|
| precio-de-mercado | El precio de mercado de un inmueble, con rango, comparables e informe |
| buscar-inmuebles | Buscar casas, departamentos, oficinas, locales y terrenos, ver más y afinar |
| enviar-opciones | Una página con hasta 12 inmuebles para tu cliente, con tu marca |
| preguntar-al-colega | Preguntar por WhatsApp al colega si un inmueble sigue disponible, pedir una visita o un dato |
| mis-tareas | Tus tareas, sus entregas, sus recibos y tu saldo |

Además declara el conector remoto de Valialo en `https://valialo.com/mcp`, el mismo que está publicado en el directorio de Claude.

## Qué hace y qué envía

- El plugin solo contiene instrucciones en texto (las skills) y la dirección del conector. No trae scripts, hooks, comandos ni programas.
- Las herramientas corren en el servidor de Valialo, en `https://valialo.com/mcp`. Claude le envía lo que el usuario pide para cada tarea: por ejemplo, la dirección y las áreas de un inmueble, o la zona y el presupuesto de una búsqueda.
- La tarea de preguntar al colega le escribe por WhatsApp a una persona real, la que publicó el inmueble, y solo después de que el usuario lo confirma.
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

Valialo is an AI agent for real estate agencies and agents in Latin America. This plugin teaches Claude to use the Valialo connector (`https://valialo.com/mcp`) to get the market price of a property, search listings for sale and rent, send a branded page of options to a client, ask the listing agent a question over WhatsApp and review past tasks. It covers Argentina, Chile, Colombia, Ecuador, Mexico, Panama and Peru and works in Spanish. The plugin contains only text skills and the connector address, with no scripts or hooks.
