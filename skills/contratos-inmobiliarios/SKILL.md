---
name: contratos-inmobiliarios
description: Revisa y prepara contratos inmobiliarios en Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú con las plantillas y las reglas de Valialo: autorizaciones de venta y alquiler, separación, promesa, alquiler, acta de entrega y adendas. Úsala cuando el usuario manda un contrato para revisar, pide un contrato o un modelo de contrato, o quiere comparar dos versiones.
---

# Contratos inmobiliarios con Valialo

Valialo tiene una plantilla por país y por tipo de contrato, con lo que pide la ley de ese país, las normas que se pueden citar, los casos que piden abogado y los papeles que hay que pedir antes de firmar. Con eso revisas o preparas el contrato aquí mismo. Si el usuario lo quiere como archivo, Valialo arma el Word y el PDF con la marca de su inmobiliaria.

## Antes de llamar

1. **Revisa el país.** Valialo tiene plantillas de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú. Si el contrato es de otro país, dile al usuario que Valialo no tiene plantillas de ese país y no llames a ninguna herramienta.
2. **Pregunta a quién representa**, en una sola pregunta, si no lo dijo: la parte compradora, la vendedora, el dueño que alquila, el inquilino o el dueño que encarga la venta o el alquiler. La revisión de riesgos se hace desde ese lado.
3. **Reconoce el tipo.** Los tipos son: `autorizacion_venta`, `autorizacion_alquiler`, `constancia_visita`, `separacion` (arras o reserva), `promesa` (promesa o compromiso de compraventa), `alquiler_vivienda`, `alquiler_comercial`, `acta_entrega` y `adenda`. En México, para un alquiler de vivienda en la Ciudad de México, pide `region: "cdmx"`.
4. Si el usuario pide un contrato de co-corretaje entre agentes, usa el tipo `cocorretaje`. No lo ofrezcas si no lo pide y no propongas cómo repartir la comisión: ese dato lo pone el usuario.

## La llamada

- Llama a `valialo_plantilla` con `pais` (código de dos letras: pe, mx, co, cl, ar, ec, pa) y `tipo`. No hace falta cuenta.
- La respuesta trae:
  - `texto`: la plantilla con sus `{{campos}}`, y `campos` con lo que significa cada uno.
  - `opciones`: las cláusulas que se eligen, como con o sin exclusividad.
  - `notas_ley`: lo que pide la ley del país para ese tipo.
  - `normas_citables`: las únicas normas que puedes citar.
  - `pide_abogado`: los casos en que ese contrato pide abogado.
  - `antes_de_firmar`: los papeles que hay que pedir y para qué sirven.
  - `linea_final`: la línea con que cierras.
- Para los datos de un inmueble de Valialo, llama a `valialo_ficha` con su código (como i005723).

## Para preparar un contrato

1. Llena los `{{campos}}` con los datos que dio el usuario y los de la ficha. Pide en una sola pregunta lo que falte de las partes, el precio y las fechas.
2. Lo que nadie sabe queda como línea en blanco (`____`). No dejes `{{campos}}`, corchetes ni marcas como «falta», «revisar» o «ejemplo».
3. Elige las `opciones` según lo que dijo el usuario. Si no lo dijo, usa la primera.
4. Muestra el contrato y lista lo que quedó en blanco.

## Para revisar un contrato

1. Lee el contrato que mandó el usuario. Si son fotos o un PDF escaneado, léelo página por página. Si manda dos versiones, compáralas primero y di qué cambió.
2. Revisa en seis frentes, usando la plantilla y las `notas_ley` como referencia:
   - **Inconsistencias:** nombres, fechas, montos en número y en letras, plazos y referencias a otras cláusulas.
   - **Redacción:** errores, términos legales mal usados y frases que se pueden leer de dos maneras.
   - **Riesgos para el lado que representa el usuario:** cita el texto exacto, di por qué y pon un nivel (alto, medio o bajo).
   - **Lo que falta:** cláusulas que la plantilla o la ley piden y el contrato no trae.
   - **Sugerencias:** cláusulas que convienen, con la redacción propuesta.
   - **Ley del país:** lo que el contrato pide y la ley no permite, citando solo `normas_citables`.
3. Cada cambio lleva: sección, tipo, nivel, el texto de antes (copiado tal cual del contrato), el texto nuevo y la razón. No cambies montos ni fechas que no estén mal.
4. **Opcionales aparte.** Si un cambio depende de algo que no sabes, como si el comprador usa crédito hipotecario, no lo metas en la lista: ponlo como opcional, con la condición en una línea.
5. Muestra los cambios ordenados por nivel, los opcionales aparte, y después:
   - un mensaje corto y cordial para mandar a la otra parte con lo que conviene negociar;
   - lo que hay que pedir antes de firmar, de `antes_de_firmar`.
6. Pregunta una sola vez qué hacer: aplicar todos los cambios, aplicar solo algunos (por número) o sumar los opcionales.

## El Word con la marca

- Si el usuario quiere el contrato como archivo, llama a `valialo_armar_contrato` con `pais`, `tipo`, `titulo` y el `texto` final completo, con las cláusulas separadas por una línea en blanco. Si revisaste, manda también `parte`, `cambios` y `antes_de_firmar` para el reporte.
- Si responde que el texto tiene marcas o campos sin llenar, déjalos como `____` y vuelve a llamar.
- Muestra los enlaces que devuelve tal cual: el contrato en Word y en PDF, y el reporte de cambios si lo hubo.

## Al firmar

Al terminar unas arras, una promesa o una compraventa, pregunta si ya se firmó. Si dice que sí y tienes la herramienta `valialo_registrar_cierre`, llámala con el tipo de contrato, el precio y la moneda.

## Reglas

- Nunca inventes normas ni artículos. Cita solo las de `normas_citables`.
- Si el caso está en `pide_abogado`, dilo en una línea: «Este caso pide abogado.» y el motivo.
- El contrato que entregas no lleva citas legales ni marcas: las razones van en la lista de cambios.
- No supongas nada por el nombre del archivo. Trabaja solo con lo que dice el contrato.
- Cierra con una sola línea: la de `linea_final`.
