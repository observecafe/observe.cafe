---
title: "Qué es el desarrollo guiado por observabilidad"
date: 2026-12-26T15:00:00+08:00
draft: false
translationKey: observability-driven-development
summary: "El desarrollo guiado por observabilidad (ODD) incorpora la evidencia de producción al proceso de desarrollo: define primero las preguntas y los datos necesarios, entrega la instrumentación junto con el código, verifica con señales reales tras el despliegue y alimenta la siguiente iteración con los resultados. Este artículo explica su ciclo, sus límites y por qué importa aún más en la era del desarrollo con IA."
tags: [observability-driven-development, odd, ai-coding, engineering-culture, observability]
categories: [deep-dive]
---

## En una frase

El desarrollo guiado por observabilidad (ODD, Observability-Driven Development) consiste en decidir antes de escribir el código cómo vas a observarlo cuando esté en producción.

En concreto: anotas las preguntas que debería responder este cambio, defines qué campos hacen falta, escribes la instrumentación junto con la funcionalidad y, tras el despliegue, compruebas tus hipótesis con datos reales antes de decidir qué mejorar después. El comportamiento en producción se convierte en una entrada del desarrollo, no solo en un informe de operaciones a posteriori.

## Partiendo de la brecha entre desarrollo y monitorización

Un flujo habitual es este: desarrollo construye y lanza una funcionalidad; operaciones añade monitorización y alertas después, a menudo solo cuando algo ya se ha roto.

Eso funciona en sistemas sencillos. Pero en sistemas distribuidos, muchos fallos nacen de condiciones que únicamente coinciden en producción: tráfico real, volumen de datos, variabilidad de servicios aguas abajo, mezcla de versiones. Los entornos de pruebas no pueden reproducir todo eso. Esos "desconocidos desconocidos" se escapan tanto de los tests como de las alertas por umbrales.

ODD invierte el orden: la observabilidad empieza en la fase de diseño, y quien escribe el código también es responsable de ver cómo se comporta en producción.

## Qué es realmente ODD

El término apareció hacia 2018–2019 junto con las prácticas de sistemas distribuidos y DevOps. Se diferencia de la monitorización tradicional en varios puntos:

- La monitorización llega tras el despliegue y vigila fallos conocidos contra umbrales pensados de antemano.
- ODD describe el comportamiento del sistema mediante eventos estructurados y usa esos eventos para explorar problemas que nadie previó: una especie de "pruebas basadas en eventos" en producción.

"Guiado" significa dos cosas: las preguntas deciden qué datos recoger (instrumentación guiada por preguntas) y los datos de producción deciden si una funcionalidad realmente funciona (decisiones guiadas por evidencia), en lugar de dar el trabajo por terminado con "pasaron los tests y no hubo errores". Es la misma idea de [Qué es la observabilidad](/es/posts/what-is-observability/), convertida en un hábito diario de desarrollo.

## Un ciclo: de la pregunta a la revisión

ODD es un ciclo continuo de cinco pasos:

1. **Pregunta**: ¿qué quiero verificar sobre todo tras el despliegue? Por ejemplo, "¿reduce la nueva ruta la tasa de timeouts?".
2. **Datos**: ¿qué campos hacen falta? Ruta, canal, código de estado, duración aguas abajo, tipo de error.
3. **Construcción**: escribir la instrumentación dentro del código y hacer commit, revisión y despliegue junto con la funcionalidad.
4. **Uso**: consultar los datos tras el despliegue para responder a la pregunta original.
5. **Revisión**: ¿bastaron los datos? ¿Hay que añadir campos, cambiar dimensiones o ajustar el plan? Y vuelta a empezar.

Encaja de forma natural con los [wide events](/es/posts/wide-events/): las preguntas definen campos, los campos forman un wide event y cualquier segmentación es posible al consultar. La nomenclatura de campos sigue el estándar de [OpenTelemetry](/es/posts/open-telemetry/) para no tener que reconstruir el ciclo cada vez.

## No consiste en "añadir paneles después de desplegar"

ODD no trata de montar paneles una vez que algo se rompe. Los paneles añadidos a posteriori suelen reflejar únicamente lo que pareció útil vigilar en aquel momento y quedan atrapados en los problemas ya conocidos.

ODD trata de adelantarse: la instrumentación se planifica en el diseño como parte de la funcionalidad y la revisión de código pregunta "¿cómo vamos a verificar esto en producción?". Los campos se versionan con el código; los paneles y las alertas son subproductos de consultar eventos que ya existen, no vistas vacías construidas de antemano.

En otras palabras: al desplegar no solo entregas el código de negocio, sino también la instrumentación necesaria para comprobar si se comporta bien en producción.

## ODD, TDD y SLO: diferencias y conexiones

Los tres ponen énfasis en "definir primero el criterio y comprobar después el feedback", pero actúan en momentos distintos de la entrega.

TDD (desarrollo guiado por pruebas) sigue el ciclo rojo–verde–refactor. Se ejecuta antes del despliegue y responde "¿cumple el código la especificación que definí de antemano?" mediante casos deterministas, rápidos y repetibles. ODD se ejecuta en producción y responde "¿cómo se comporta realmente el sistema bajo tráfico y dependencias reales?" frente a lo desconocido, con feedback que llega como eventos para consultar e interpretar, no como aserciones binarias de aprobado/suspenso.

| Dimensión | TDD | ODD |
|---|---|---|
| Etapa de feedback | Pre-despliegue (desarrollo, pruebas) | Post-despliegue (producción) |
| Pregunta que responde | ¿Cumple la especificación esperada? | ¿Qué está pasando en el mundo real? |
| Forma del feedback | Pasa/falla, determinista | Eventos, métricas y trazas para consultar e interpretar |
| Cobertura | Casos previstos de antemano | Comportamientos y combinaciones imprevistas |
| Artefacto principal | Código de pruebas | Instrumentación, eventos y datos consultables |

Comparten raíz: ambos son bucles cortos de feedback que adelantan la verificación —pruebas antes de implementar, diseño de observabilidad antes de desplegar—. Pero se complementan en lugar de competir. TDD evita regresiones en caminos conocidos; ODD cubre las realidades de producción a las que los tests no llegan. A la inversa, un error que una prueba unitaria detectaría de forma barata resulta mucho más caro de descubrir a través de telemetría tras el despliegue.

Los [SLOs](/es/posts/service-level-objectives/) ocupan la tercera posición: fijan objetivos y una vara de medir, no un paso de verificación. ODD es la práctica cotidiana para cumplir un SLO: el SLO define "tasa de éxito ≥ 99,9%", y ODD recoge esa tasa y comprueba si el código nuevo la afectó. Sin un SLO, las preguntas de ODD pierden el norte; sin ODD, el SLO carece de una fuente de datos estable.

Vistos dentro del proceso de entrega, cada uno cubre una etapa: TDD protege los caminos conocidos antes de desplegar, el despliegue pone el cambio en marcha, ODD ayuda al equipo a ver cómo se comporta realmente en producción y el SLO utiliza el presupuesto de errores para decidir si pausar los lanzamientos. La IA puede ayudar a escribir pruebas y añadir instrumentación, pero qué verificar, qué campos recoger y cuán alto fijar el objetivo siguen siendo decisiones humanas.

## Un ejemplo concreto

Un servicio de pagos va a desplegar una nueva ruta de canal. El camino tradicional es construir, probar, lanzar y esperar a ver si salta alguna alerta.

Con ODD:

- Antes de programar, se escriben las preguntas: ¿sube la tasa de éxito con la nueva ruta? ¿Qué ocurre con los timeouts y el p95? ¿Se concentran los fallos en un canal o una versión?
- Se definen los campos y se agrupan en un wide event —`payment.route`, `http.response.status_code`, `downstream.duration.ms`—, entregados junto con el código y verificados en la revisión.
- Se despliega a un porcentaje reducido de tráfico y se segmenta por ruta y versión: los timeouts bajan, pero un canal concreto en la nueva versión muestra una tanda de errores 502.
- Una traza apunta a un caso límite del protocolo de ese canal; se corrige, se vuelve a desplegar y se confirma la recuperación con los mismos datos.

Sin quejas de clientes ni instrumentación de última hora. Esos mismos datos alimentan el presupuesto de errores del SLO.

## Qué cambia el desarrollo con IA

La programación con IA automatiza la parte de "escribir código" del ciclo. Antes, la producción de código estaba ligada al entendimiento que el desarrollador tenía de él; hoy asistentes y agentes generan grandes volúmenes de código, pruebas y commits en minutos, acelerando la frecuencia de despliegues.

De ahí salen dos consecuencias: más cambios implican mayor probabilidad de fallos y combinaciones imprevistas; y el código pasa a ser fruto de una mezcla humano–modelo, con gran parte nunca escrita línea a línea por un ingeniero, lo que debilita la intuición sobre su comportamiento interno cuando algo falla.

## El punto ciego del código generado por IA

Un estudio de 2026 pidió a varios modelos generar servicios con fallos inyectados. El código funcionaba y producía abundantes logs, pero solo una pequeña fracción de los fallos inyectados podía localizarse con las señales que emitía; incluso pedir explícitamente al modelo que mejorara la observabilidad arrojó mejoras limitadas.

Esto coincide con la experiencia diaria: la IA resuelve bien el camino feliz, pero a menudo no sabe dónde ni cómo registrar los caminos de excepción. Sus logs suelen ser texto sin estructura, sin trace IDs ni contexto de negocio, y siguen sin poder consultarse cuando algo sale mal. La IA aumenta la producción de código, no la calidad de la observabilidad. Si a eso sumas el no determinismo —una misma petición puede producir implementaciones distintas—, las pruebas no alcanzan a cubrir cada variante, de modo que la telemetría real en producción pasa a ser la única capa de verificación que abarca todo el comportamiento.

## La observabilidad como capa de feedback para los ciclos de IA

El ciclo de desarrollo se transforma en:

```text
Planificar → Generar → Desplegar → Probar → Observar → Alimentar el siguiente plan con lo observado
```

La primera mitad se acelera con la IA; la parte posterior al despliegue debe sostenerse con observabilidad. Cuando los agentes pueden leer trazas, logs y métricas y ajustar la siguiente iteración, la telemetría se convierte en su entrada de autocorrección: evidencia estructurada sobre qué petición, ruta, dependencia y tasa de error fallaron, en lugar de un mensaje de error que un humano tenga que traducir.

Esto eleva el listón de la instrumentación: las señales destinadas a la IA deben ser estructuradas, usar nombres coherentes y llevar contexto completo, o el agente se perderá entre el ruido igual que un humano. Las convenciones semánticas, los wide events y la propagación de contexto cobran todavía más peso porque humanos y máquinas leen los mismos hechos consultables.

Sin una capa de observación fiable, ejecutar ese ciclo de forma autónoma es peligroso: un agente puede iterar sobre feedback equivocado y amplificar un problema pequeño en un cambio enorme. Hace falta ver con claridad antes de dejar que modifique cosas por su cuenta.

## Observar a la propia IA y el nuevo papel de ingeniería

ODD también implica observar al agente: qué herramientas invoca, qué archivos lee, cuántos tokens consume, si cruza límites permitidos. El enfoque práctico consiste en acotar primero el radio de impacto —un responsable por tarea, un directorio por espacio de trabajo, confirmación obligatoria para empujar a ramas compartidas— y luego usar métricas para seguir comportamiento y coste frente a esos límites.

El papel del ingeniero se desplaza. Escribir a mano cada línea deja de ser el valor central; cobra más importancia:

- definir qué cuenta como éxito y qué como fallo;
- diseñar SLI/SLOs y modelos de campos utilizables tanto por humanos como por máquinas;
- leer evidencia para juzgar si un cambio de la IA mejoró el sistema o introdujo riesgo;
- fijar límites y presupuestos para los agentes.

A medida que se dedica menos tiempo a escribir código a mano, saber formular buenas preguntas y diseñar bien los campos y los SLOs gana peso; las convenciones de instrumentación pasan a ser un trabajo de diseño tan relevante como las interfaces y las estructuras de datos.

## Cómo implementarlo

1. **Empieza cada requisito con una pregunta que responder tras el despliegue**, aunque sea una sola frase; si no puedes formularla, aún no tienes claro para qué lo lanzas.
2. **Convierte la instrumentación en criterio de aceptación**: los eventos clave, los campos y el contexto de traza deben estar presentes, o la tarea no está terminada.
3. **Reutiliza wide events y convenciones semánticas** con nomenclatura y granularidad unificadas, sobre todo cuando esos datos vayan a alimentar a la IA.
4. **Verifica al desplegar, empezando en pequeño**: consulta los datos predefinidos justo tras un despliegue canario, como un paso fijo y no esperando a que salten alertas.
5. **Devuelve las revisiones a la siguiente iteración**: añade instrumentación si faltan datos, revisa las hipótesis si el diagnóstico fue erróneo.
6. **Restringe el código generado por IA**: exige eventos estructurados con contexto de traza en los estándares de código y prompts de agentes; dota a los agentes de herramientas de consulta para autocorregirse, manteniendo aprobación humana para cambios clave.

## Malentendidos comunes

- **ODD es solo más monitorización y más paneles**: los paneles son un resultado; el núcleo son las preguntas previas, la instrumentación entregada con el código y las decisiones basadas en evidencia.
- **Si la IA escribe el código, los humanos no necesitan observabilidad**: cuanto más código generado y no determinista exista, más evidencia de producción hace falta.
- **La instrumentación automática lo resuelve todo**: cubre frameworks estándar; los caminos de excepción y los campos de negocio siguen requiriendo diseño deliberado.
- **ODD es solo para grandes empresas**: equipos pequeños pueden adoptarlo con el hábito de definir preguntas antes de instrumentar, usando herramientas ligeras.
- **ODD sustituye a las pruebas**: los tests cubren los caminos conocidos y ODD cubre las combinaciones imprevistas en producción; ambos se complementan.
- **La observabilidad es trabajo de operaciones**: ODD se la devuelve a desarrollo; quien escribe el código debe poder ver cómo se comporta en producción.

## En resumen

ODD adelanta el ciclo "pregunta–instrumentación–verificación–revisión" a la fase de desarrollo para que los datos reales de producción guíen los cambios posteriores. Complementa a las pruebas y sirve de base de datos para los SLOs. Con la IA el código se produce más rápido y resulta más difícil revisarlo todo línea por línea, de modo que la telemetría de producción se convierte en la referencia común para validar cambios y acotar el comportamiento de los agentes. Primero hace falta ver con claridad qué ocurre en el sistema antes de automatizar cambios de código.

En próximos artículos abordaremos propagación de contexto y muestreo, cómo conectar logs estructurados con wide events, cómo operar el Collector en producción y el gobierno de la observabilidad para agentes de IA.

## Lecturas recomendadas

- [Martin Fowler — TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [InfoQ — Observability-Driven Development (edición china)](https://www.infoq.cn/article/l*miqlqk3jkagq2bsivt)
- [Can Large Language Models Generate Observability-Aware Code? (arXiv, 2026)](https://arxiv.org/html/2607.05785)
- [Thoughtworks — What agents do when you're not looking](https://www.thoughtworks.com/insights/blog/generative-ai/what-agents-do-when-you-arent-looking)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/concepts/)
