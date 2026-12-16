---
name: documentos-inmobiliarios
description: "Arma con Valialo los documentos de un agente inmobiliario con su marca, listos para reenviar: la presentación para captar un inmueble con su precio de mercado, la comparación de 2 a 5 opciones para un cliente, el informe mensual para el propietario, el folleto de un inmueble publicado y la presentación de su inmobiliaria. Úsala cuando el usuario pide una presentación para la cita con un propietario, comparar opciones para su cliente, un informe o reporte mensual para el propietario de un inmueble publicado, un folleto o «mi presentación»."
---

# Documentos inmobiliarios con Valialo

Valialo arma documentos con la marca del agente inmobiliario: una página, un PDF y, en las presentaciones, un PowerPoint para cambiar lo que quiera. Las cifras salen de los datos de Valialo. Tú escribes los textos de cada lámina y Valialo los revisa antes de armar. Los documentos no llevan ninguna marca de Valialo.

## Usted o tú

- Lo que lee el propietario o el cliente va de usted.
- Si el agente inmobiliario prefiere que sus documentos le hablen de tú, llama con `registro: "tu"`. También lo puede elegir en Tu cuenta, en «Tu presentación», donde además cambia su logo y sus colores. La elección queda en su perfil y vale para todos sus documentos.

## Presentación para captar

1. **El precio.** Pide el código del informe de precio de mercado del inmueble (como t000123), de los últimos 90 días. Si no lo tiene, junta los datos del inmueble como en la skill de precio de mercado y pásalos en `inmueble`: Valialo saca el precio primero y lo cobra como un informe de precio de mercado. Si responde que falta un dato, pregúntaselo al usuario y vuelve a llamar.
2. **Lo opcional, en una sola pregunta:** el nombre del propietario (`propietario`), por qué vende (`situacion`: cambio_etapa, dinero, mudanza, separacion, herencia, mejor, invertir o dificil) y su propuesta (`propuesta`: comision, exclusiva e incluye). Si no lo sabe, sigue sin eso.
3. **El plan.** Llama a `valialo_documento` con `tipo: "captar"`, el `informe` o el `inmueble`, y lo opcional. Si el usuario la pidió, llámala de una vez, sin consultar el saldo ni pedir otra confirmación.
4. **Los textos.** El plan trae el código del `borrador` y cada lámina con su título, sus datos, sus textos base y sus notas, más las `reglas`. Escribe los textos de cada lámina con esas reglas y llama de nuevo con `borrador` y `textos: [{n, textos, notas}]`. Si el usuario no pidió cambios, llama con `textos: "base"`.
5. **Si vuelven fallas,** corrige solo esas frases y llama otra vez con el mismo `borrador`.

## Comparar opciones para un cliente

- Llama a `valialo_documento` con `tipo: "comparar"`, `opciones` con los códigos de 2 a 5 inmuebles (como i005723) y `cliente` con su nombre. Si las opciones vienen de una búsqueda, usa los códigos de esas opciones.
- Cada opción sale con su precio de mercado, así que esta tarea se cobra.
- Sigue los pasos 4 y 5 de la presentación para captar.

## Informe mensual para el propietario

- Llama a `valialo_informe_propietario` con el código del inmueble (como i000123), el nombre del propietario y los `meses` (3 si no lo dice). Sirve solo para un inmueble que el agente inmobiliario publicó y sigue publicado.
- El primero sale el mismo día y después el mismo día de cada mes. Trae las visitas, las consultas, su precio de mercado del mes, lo que pasó en su zona y lo que hizo el agente inmobiliario. Cada informe se cobra al entregarse.
- Para sumar lo que hizo el agente inmobiliario en el mes, usa `accion: "nota"` con la `nota`. Para ver cuándo sale, `accion: "estado"`. Para apagarlo, `accion: "apagar"`.

## Folleto, perfil y presentación de la inmobiliaria

- **Folleto:** `valialo_documento` con `tipo: "folleto"` y el `codigo` del inmueble publicado.
- **Perfil:** para guardar los años, las zonas, la especialidad, las cifras, los testimonios, la propuesta y la web del agente inmobiliario, llama con `tipo: "perfil"` y `perfil`, con lo que él te dio.
- **Presentación de su inmobiliaria:** llama con `tipo: "inmobiliaria"` y sigue los pasos 4 y 5 de la presentación para captar.

## Las reglas de los textos

- Sigue las `reglas` que trae el plan.
- Usa solo las cifras de `datos`, tal como vienen. No agregues otras.
- El precio se llama «precio de mercado» y va como un hecho, con su rango.
- Sin juicios como barato, caro u oportunidad, y sin promesas de plazo o de precio.
- No nombres a Valialo, a portales ni a otras inmobiliarias. El documento es del agente inmobiliario.
- Frases cortas: cada texto debe caber en su lámina.

## Cómo dar el resultado

- Muestra los enlaces que entrega Valialo tal cual: la página, el PDF y el PowerPoint.
- Recuérdale que el documento es suyo y que lo reenvía desde su número.
- Si Valialo avisa que se llegó al tope de documentos gratis del mes y pregunta si lo arma con cobro, pásale la pregunta al usuario. Solo si dice que sí, llama de nuevo con lo mismo y `confirmar_cobro: true`.
- No des montos del costo de memoria. Al terminar cada tarea que se cobra, Valialo indica cuánto costó.
