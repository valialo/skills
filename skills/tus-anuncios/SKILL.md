---
name: tus-anuncios
description: Arma, enciende y cuida con Valialo los anuncios pagados de Facebook e Instagram de un agente inmobiliario, usando el conector oficial de Meta Ads de su IA, y prepara el reporte para el propietario. Úsala cuando el usuario quiere anunciar un inmueble, captar propietarios o su marca con anuncios pagados, revisar cómo van sus anuncios, pausar, subir o cambiar una campaña, o pide el reporte de anuncios para el propietario.
---

# Tus anuncios en Facebook e Instagram con Valialo

La IA del usuario trabaja en Meta con el conector oficial de Meta Ads. Valialo guarda el plan y las reglas de corte que el agente inmobiliario aprobó, dice qué hacer con las cifras, liga cada persona que escribe con su anuncio y arma los reportes. Valialo nunca toca Meta y no guarda tokens, claves ni permisos de Meta: solo ids y cifras.

## Antes de llamar

1. **El conector de Meta.** Revisa que el usuario tenga el conector oficial de Meta Ads en su IA. Si no lo tiene, dile que lo agregue y lo autorice con su Facebook. Sin él, esta tarea no corre.
2. **Conectar, una vez.** Con las herramientas de Meta, lee sus cuentas de anuncios (`ads_get_ad_accounts`), sus páginas (`ads_get_ad_account_pages`) y sus Instagram (`ads_get_ig_accounts`). Si tiene varias, pregúntale cuál. Confirma que el WhatsApp del anuncio está vinculado a la página. Manda lo leído a `valialo_anuncios_registrar` con `evento: "conexion"`. Si Valialo responde que algo traba, muéstrale cómo arreglarlo y no sigas.
3. **Lo mínimo.** Qué anuncia (`fin`: vender, alquilar, captar o marca, con los inmuebles por su código) y cuánto por día. Pregunta en una sola pregunta lo que falte. Lo demás toma su valor por defecto: 14 días, la zona del inmueble con 17 km, destino WhatsApp y solo Facebook e Instagram.
4. **Las piezas.** Si el usuario no tiene piezas, pídelas con `valialo_contenido` y `variante: "campana"`.

## El plan

- Llama a `valialo_anuncios_plan` con `fin`, `presupuesto_dia`, `moneda` y lo que dijo el usuario: `inmuebles`, `anuncios`, `zona`, `termina`, `destino`, `costo_cliente_max`.
- Valialo devuelve la tabla del plan, las reglas de corte con sus cifras, el mensaje ya escrito de cada anuncio con su código (como A12) y los textos que Meta rechazaría, con el cambio propuesto. No toca Meta.
- Muestra la tabla y las reglas, y pide su sí. Registra su respuesta con `valialo_anuncios_registrar` (`evento: "si"` o `"no"`, con el `cambio_id`).

## Crear y encender

1. **Crear, todo apagado,** solo después del sí al plan, en este orden: `ads_create_campaign`; `ads_create_creative` por cada anuncio, antes del conjunto; `ads_create_ad` con el conjunto y el anuncio en una sola llamada. Si el usuario trae una pieza propia hecha con IA, se declara así al crear el creativo. Las mejoras automáticas que cambian las fotos se apagan.
2. **Registra lo creado** con `valialo_anuncios_registrar` (`evento: "creada"`): el modo que devolvió Meta (pausa o borrador), los ids de la campaña y del conjunto, y qué anuncio de Meta es cada código.
3. **Muestra la vista previa** de cada anuncio con `ads_get_ad_preview` y pregunta si la enciende. Si Meta la dejó como borrador, dile que publicar enciende y gasta en ese momento.
4. **Encender, solo con su sí escrito en este chat.** Regístralo con `evento: "si"` y enciende los tres niveles (campaña, conjunto y anuncio) con `ads_activate_entity`. Después registra lo hecho con `evento: "hecho"`.
5. Si Meta da un error, léelo con `ads_get_errors` y dile al usuario qué hacer. Un borrador no se lee con `ads_get_errors`: sus errores vienen en `active_errors` de `ads_get_ad_entities` con `object_state: "draft"`. Los que ya conocemos: el WhatsApp sin vincular a la página (subcodes 1487246 y 2446886) y `advantage_audience` sin declarar (subcode 1870227).

## Revisar y cuidar

- Para revisar, lee en Meta las cifras de cada anuncio (gasto, impresiones, clics del enlace, conversaciones, frecuencia, entrega y revisión) y mándalas a `valialo_anuncios_revisar`. Usa `modo: "diagnostico"` para revisar campañas que ya existen y `modo: "diaria"` para la revisión de cada día. Sin `campana_id`, revisa todas las campañas vivas.
- Valialo devuelve `ejecutar`, `avisos` y, una vez por semana, una propuesta.
  - Haz en Meta solo lo que viene en `ejecutar`, con `ads_update_entity`, y registra cada uno con `evento: "hecho"`. Las pausas de una regla aprobada van sin preguntar.
  - Dile al usuario los `avisos` y la propuesta. Su respuesta a la propuesta se registra con `evento: "si"` o `"no"`.
- Si el usuario pide un cambio (pausar, reanudar, subir, alargar, terminar, cambiar una pieza o un anuncio nuevo), regístralo con `evento: "pedido"`, el `tipo` y el `detalle`, haz el cambio en Meta y regístralo con `evento: "hecho"`.
- Si su IA tiene tareas programadas, ofrécele una diaria: «Revisa mis anuncios de Facebook con Valialo».

## Los reportes

- `valialo_anuncios_reporte` con `tipo: "semana"` (lo gastado, quiénes escribieron y los clientes de verdad por anuncio) o `tipo: "cierre"` (toda la campaña).
- Si el reporte pregunta cuántos de los que escribieron eran clientes de verdad, regístralo con `evento: "clientes"`.
- **Para el propietario:** `tipo: "propietario"` con el `inmueble`, el nombre del propietario en `para` y la `nota` del agente inmobiliario si la da. Sale una página de usted con la marca del agente inmobiliario, sin nombres ni teléfonos de los interesados. Lo gastado sale solo con `mostrar_gasto: true`, si él lo pide. Entrega el enlace y el PDF tal cual: es un informe de usted con su marca, listo para reenviar.

## Reglas

- Se confirman siempre antes, uno por uno: crear, encender, reanudar, subir el presupuesto, alargar la fecha, poner un anuncio nuevo y cambiar un texto, una pieza, la zona o el destino. Registra un sí solo con una respuesta explícita del usuario en este chat.
- Nunca pases el tope de su cuenta, toques su medio de pago, uses otra cuenta, página o WhatsApp, ni borres campañas.
- Usa el mensaje ya escrito de cada anuncio con su código: así cada persona que escribe queda ligada a su anuncio en Tus clientes.
- No prometas un costo por cliente.
- Es una tarea para agentes inmobiliarios. No des montos del costo de memoria.
