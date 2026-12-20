# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Una persona (uso individual) que planifica su año financiero de julio a junio
con un objetivo principal: reunir la entrada de su vivienda. La usa sobre todo
en el móvil, en momentos cortos: apuntar un gasto al pagar, mirar cómo va el mes
y cerrarlo a final de mes. En ordenador hace la revisión larga (proyección,
ajustes del plan).

## Product Purpose
Responder de un vistazo «¿llego a la entrada de la casa y cuándo?» y ayudar a
mantener el rumbo cada mes. El éxito es: saber la fecha estimada de la entrada,
ver si este mes suma o resta a esa fecha, y cerrar cada mes en menos de un
minuto.

## Positioning
No es una app de gastos genérica: todo el plan gira alrededor de un objetivo
con fecha (la entrada). Los gastos por categoría, el fondo de emergencia y las
inversiones importan en la medida en que acercan o alejan esa fecha.

## Operating Context
- Ciclo anual julio → junio, con horizonte de proyección hasta 2050.
- Ritual mensual: apuntar movimientos → revisar categorías → cerrar el mes
  (aviso el día 28).
- Origen: un Excel propio «Plan Financiero Anual/Trimestral»; la app puede
  importar ese formato, pero ya no depende de él.
- Datos solo en el dispositivo (localStorage), con copia JSON/CSV/PDF.

## Capabilities and Constraints
- Partidas de ahorro (entrada, emergencia, inversiones) y de gasto (fijos,
  experiencias, suscripciones, ocio) con % sobre ingresos; partidas propias.
- Movimientos con fecha (una sola forma de apuntarlos: el botón +), cierre y
  reapertura de mes, alertas de presupuesto.
- Proyección con subidas de sueldo, rentabilidad, inflación, mes de compra de
  la casa y comparación «¿Y si ahorro más?».
- App instalable (PWA), sin servidor ni cuenta, PIN opcional, un solo archivo
  HTML. Idioma: español (España), euros.
- Logros y puntos: función secundaria; nunca compiten con la entrada por la
  atención en la pantalla principal.

## Product Principles
1. La entrada de la casa es la respuesta principal; todo lo demás la explica.
2. Apuntar un gasto: una sola forma, en segundos, con el pulgar.
3. Lenguaje de persona, no de hoja de cálculo.
4. Una pantalla vacía enseña qué hacer, nunca muestra ceros.
5. Privacidad por defecto: datos locales, modo discreto, PIN.

## Accessibility & Inclusion
Móvil y táctil primero (objetivos ≥ 44 px), legible al sol (modo claro),
respeta reducir movimiento.
