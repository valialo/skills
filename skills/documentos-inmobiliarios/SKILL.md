---
name: documentos-inmobiliarios
description: Arma con Valialo los documentos de un agente inmobiliario con su marca, listos para reenviar - la presentación para captar un inmueble (para la cita con el propietario, con su precio de mercado), la presentación de su inmobiliaria y el informe mensual para el propietario. Úsala cuando el usuario pide una presentación para captar, un dossier o una presentación para el propietario, "mi presentación", o un informe o reporte mensual para el propietario de un inmueble publicado.
---

# Documentos y presentaciones con Valialo

Valialo arma documentos con la marca del agente inmobiliario: una página, un PDF y, en las presentaciones, un PowerPoint para cambiar lo que quiera. Las cifras salen de los datos de Valialo, cada una con su fuente. Tú escribes los textos de cada lámina y Valialo los revisa antes de armar.

## Presentación para captar

1. **El precio.** Pide el código del informe de precio de mercado del inmueble (como t000123), de los últimos 90 días. Si no lo tiene, pide los datos del inmueble como en la skill de precio de mercado y pásalos en `inmueble`: Valialo saca el precio primero.
2. **Lo opcional, en una sola pregunta:** el nombre del propietario, por qué vende, la comisión y si pide exclusiva. Si no lo sabe, sigue sin eso.
3. **El plan.** Llama a `valialo_documento` con `tipo: "captar"`, el `informe` (o `inmueble`) y lo opcional. Si el usuario la pidió, llámala de una vez: no hace falta consultar el saldo ni pedir otra confirmación.
4. **Los textos.** El plan trae cada lámina con sus `datos`, sus textos base y sus notas, más las `reglas`. Escribe los textos de cada lámina siguiendo las reglas y llama de nuevo con `borrador` y `textos: [{n, textos, notas}]`. Si el usuario no pidió cambios, llama con `textos: "base"`.
5. **Si vuelven fallas,** corrige solo esas frases y llama otra vez con el mismo `borrador`.

## Presentación de la inmobiliaria y perfil

- Para guardar el perfil (años, zonas, especialidad, cifras, testimonios, propuesta), llama con `tipo: "perfil"` y `perfil`. Guárdalo solo con el sí del usuario.
- Para la presentación de su inmobiliaria, llama con `tipo: "inmobiliaria"` y sigue los pasos 4 y 5.

## Informe mensual para el propietario

- Llama a `valialo_informe_propietario` con el código del inmueble publicado (como i000123), el nombre del propietario y los meses (3 si no lo dice). El primero sale ese día y después el mismo día de cada mes.
- Para sumar lo que hizo el agente inmobiliario en el mes, usa `accion: "nota"`. Para ver cuándo sale, `accion: "estado"`. Para apagarlo, `accion: "apagar"`.

## Las reglas de los textos

- El documento le habla al propietario en usted, salvo que el usuario pida tú (`registro: "tu"`).
- Usa solo las cifras de `datos`, tal como vienen. No agregues otras.
- Valialo no hace tasaciones. El precio se llama «precio de mercado» y va como un hecho, con su rango.
- Sin juicios como barato, caro u oportunidad, y sin promesas de plazo o de precio.
- No nombres a Valialo, a portales ni a otras inmobiliarias. El documento es del agente inmobiliario.
- Frases cortas: cada texto debe caber en su lámina.

## Cómo dar el resultado

- Muestra los enlaces que entrega Valialo tal cual: la página, el PDF y el PowerPoint.
- Recuérdale que el documento es suyo y que lo reenvía desde su número.
- No des montos del costo de memoria. Al terminar cada tarea, Valialo indica cuánto costó.
