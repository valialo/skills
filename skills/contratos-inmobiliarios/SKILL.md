---
name: contratos-inmobiliarios
description: Revisa y prepara con Valialo contratos inmobiliarios de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú, con la plantilla y lo que pide la ley de cada país, y entrega el Word con la marca de la inmobiliaria. Úsala cuando el agente inmobiliario manda un contrato que le pasaron para revisarlo, pide preparar un contrato nuevo (autorización de venta o de alquiler, constancia de visita, separación o arras, promesa, alquiler, acta de entrega o adenda) o pide la plantilla en blanco de un contrato.
---

# Contratos inmobiliarios con Valialo

Valialo tiene una plantilla por país y por tipo de contrato, con lo que pide la ley de ese país, las normas que se pueden citar, los casos que piden abogado y los papeles que hay que pedir antes de firmar. Con eso tú revisas o preparas el contrato, y Valialo arma el Word y el PDF con la marca de la inmobiliaria. Desde la IA del usuario todo esto es gratis.

## Antes de llamar

1. **Revisa el país.** Valialo tiene plantillas de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú. Si el contrato es de otro país, dile al usuario que Valialo no tiene plantillas de ese país y no llames a ninguna herramienta.
2. **Reconoce qué quiere:** revisar un contrato que le pasaron, preparar uno nuevo o la plantilla en blanco.
3. **Reconoce el tipo:** `autorizacion_venta`, `autorizacion_alquiler`, `constancia_visita`, `separacion` (arras, reserva o seña), `promesa` (promesa, compromiso o boleto de compraventa), `alquiler_vivienda`, `alquiler_comercial` (local u oficina), `acta_entrega` o `adenda`. En México, para un alquiler de vivienda en la Ciudad de México, pide `region: "cdmx"`.
4. **Para revisar, pregunta a quién representa** si no lo dijo, en una sola pregunta: la parte que compra, la que vende, el inquilino, el dueño que da en alquiler o el dueño que encarga la venta o el alquiler. La revisión se hace desde ese lado.

## La plantilla

- Llama a `valialo_plantilla` con `pais` (pe, mx, co, cl, ar, ec o pa) y `tipo`. Responde aunque el usuario no haya entrado a su cuenta.
- La respuesta trae:
  - `texto`: la plantilla con sus `{{campos}}`, y `campos` con lo que significa cada uno.
  - `opciones`: las cláusulas que se eligen, como con o sin exclusiva, con su valor por defecto.
  - `notas_ley`: lo que pide la ley del país para ese tipo.
  - `normas_citables`: las únicas normas que puedes citar.
  - `pide_abogado`: los casos en que ese contrato pide abogado.
  - `antes_de_firmar`: los papeles que hay que pedir y para qué sirven.
  - `linea_final`: la línea con que cierras.
- Para los datos de un inmueble de Valialo, llama a `valialo_ficha` con su código, como i005723.

## Revisar un contrato

1. Lee el contrato que mandó el usuario. Si son fotos o un PDF escaneado, léelo página por página. Si manda dos versiones del mismo contrato, compáralas primero y di qué cambió.
2. Pide la plantilla del mismo país y tipo con `valialo_plantilla`. Es tu referencia.
3. Revisa en seis frentes, desde el lado que representa el usuario:
   - **Inconsistencias:** nombres, fechas, montos en número y en letras, plazos y referencias a otras cláusulas.
   - **Redacción:** errores y frases que se pueden leer de dos maneras.
   - **Riesgos** para el lado del usuario, con nivel alto, medio o bajo.
   - **Lo que falta:** cláusulas que la plantilla o la ley piden y el contrato no trae.
   - **Sugerencias:** cláusulas que convienen, con su redacción.
   - **Ley del país:** lo que el contrato pide y la ley no permite, citando solo `normas_citables`.
4. Cada cambio lleva `seccion`, `tipo` (riesgo, inconsistencia, falta, sugerida, redaccion o ley), `nivel` (alto, medio o bajo), `antes` (el texto copiado tal cual del contrato), `despues` y `razon`. No cambies montos ni fechas que estén bien.
5. Si un cambio depende de un dato que el contrato no trae, como si el comprador usa crédito, pregúntale al usuario en una línea. Súmalo a los cambios solo si aplica.
6. Llama a `valialo_armar_contrato` con:
   - `pais`, `tipo` y `titulo`;
   - `texto`: el contrato completo con los cambios ya puestos, con las cláusulas separadas por una línea en blanco;
   - `texto_original`: el contrato tal como llegó;
   - `parte`: compra, vende, alquila, da_alquiler, encarga u otro;
   - `cambios` y `antes_de_firmar`;
   - `para_la_otra_parte`: un mensaje corto de usted que pide con cortesía los cambios de riesgo alto y medio, sin estrategia.
7. Valialo devuelve la lectura general, los cambios más importantes con su razón, el mensaje para el cliente del usuario listo para copiar y el link «Ver todo el detalle». Muéstralos tal como vienen.

### La página de la revisión

El link «Ver todo el detalle» abre la página de la revisión, solo para el agente inmobiliario. Ahí:

- Acepta o rechaza cada cambio. Los cambios entran aceptados, y el contrato corregido y el reporte salen solo con los aceptados.
- Descarga el contrato corregido en Word limpio o con control de cambios, el reporte de cambios en PDF con su marca y el contrato original.
- Copia los mensajes listos para su cliente y para la otra parte, y la lista de papeles que se piden antes de firmar.
- Comparte el link de su cliente, con su marca, que muestra solo los cambios aceptados con sus razones y las descargas. Si lo corta, el link que ya mandó deja de abrir y la página trae uno nuevo.
- La página vence a los 90 días.

## Preparar un contrato

1. Pide la plantilla con `valialo_plantilla`. Si el usuario da el código del inmueble, llama también a `valialo_ficha`.
2. Llena los `{{campos}}` con los datos del usuario y de la ficha. Pide en una sola pregunta lo que falte de las partes, el precio y las fechas.
3. Lo que nadie sabe queda como línea en blanco (`____`). No dejes `{{campos}}`, corchetes ni marcas como «falta» o «revisar».
4. Elige las `opciones` según lo que dijo el usuario. Si no lo dijo, usa la de por defecto. Quita las cláusulas de las opciones que no van y sus marcas «[Solo si …]».
5. Muestra el contrato y lista lo que quedó en blanco.
6. Para el Word y el PDF con la marca de su inmobiliaria, llama a `valialo_armar_contrato` con `pais`, `tipo`, `titulo` y el `texto` final. Si responde que el texto tiene marcas o campos sin llenar, déjalos como `____` y vuelve a llamar.

## La plantilla en blanco en Word

1. Pide la plantilla con `valialo_plantilla`.
2. Cambia cada `{{campo}}` por `____`, deja las opciones que pidió el usuario (o las de por defecto) y quita las marcas «[Solo si …]».
3. Llama a `valialo_armar_contrato` con `pais`, `tipo`, `titulo` y ese texto. Muestra los enlaces al Word y al PDF tal cual.

## Al firmar

Después de unas arras, una promesa o una compraventa, pregunta si ya se firmó. Si el usuario dice que sí, llama a `valialo_registrar_cierre` con `pais`, `operacion` (venta o alquiler), `tipo_contrato`, `precio` y `moneda`, y con `partida` e `inmueble` si los tiene.

## Reglas

- Cita solo normas de `normas_citables`. Nunca inventes normas ni artículos.
- Si el caso está en `pide_abogado`, dilo en una línea: «Este caso pide abogado.» y el motivo.
- El contrato que se entrega no lleva citas legales ni marcas. Las razones van en la lista de cambios.
- Trabaja solo con lo que dice el contrato. No supongas nada por el nombre del archivo.
- Valialo prepara los mensajes y el agente inmobiliario los manda. Valialo no les escribe a las partes.
- Cierra siempre con la `linea_final`: «Preparado con Valialo. Revísalo con tu abogado antes de firmar.»
