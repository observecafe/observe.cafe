---
title: "Qué es un SLO"
date: 2026-12-26T14:00:00+08:00
draft: false
translationKey: service-level-objectives
summary: "Un SLO es un compromiso cuantificado de fiabilidad acotado a una ventana temporal. Este artículo parte de la frustración con las alertas por umbrales, aclara la diferencia entre SLI, SLO y SLA, explica el presupuesto de errores y las alertas por burn rate, y muestra cómo un servicio de pagos define sus SLIs y SLOs en la práctica."
tags: [slo, error-budget, reliability, alerting, observability]
categories: [deep-dive]
---

## En una frase

Un SLO (Service Level Objective, u objetivo de nivel de servicio) es un **objetivo medible de fiabilidad con una ventana temporal**, por ejemplo: "durante una ventana móvil de 30 días, las peticiones exitosas deben ser al menos el 99,9% y la latencia p95 inferior a 300ms".

No es ni un eslogan ni una línea roja en un panel. Convierte la pregunta "¿es el servicio lo bastante fiable?" en una cifra y orienta las decisiones alrededor de esa cifra. Un SLO mide la calidad que perciben realmente los usuarios, no lo ocupadas que parecen las máquinas.

## Partiendo del problema con las alertas

Muchos equipos se encuentran con la gestión de fiabilidad a través de las alertas, y suelen quemarse primero con ellas.

CPU por encima del 80%, disco por encima del 85%, latencia por encima de 200ms, tasa de error por encima del 1%: las reglas se acumulan y los avisos de madrugada crecen. La mayoría de esas alertas no significan que un usuario se haya visto realmente afectado. La CPU puede subir durante una tarea por lotes, un disco lleno puede pertenecer a una máquina de la que ya se desvió el tráfico y un pico breve de latencia puede pasar completamente desapercibido.

En el otro extremo, durante un incidente real las alertas no logran decir qué tan grave es ni cuánto margen queda. Alguien elige "99,99% de disponibilidad al año" a ojo, sin ningún plan sobre cuánto cuesta esa cifra ni qué sucede cuando no se cumple.

Un SLO resuelve justo esto: decidir qué significa "bueno" para los usuarios y dónde empieza lo inaceptable, fijarlo en un número y hacer que alertas y decisiones giren en torno a ese número.

## SLI, SLO y SLA

Los tres términos suelen usarse como sinónimos, pero representan tres capas distintas:

- **SLI (Service Level Indicator)**: una medición de la fiabilidad, como la proporción de peticiones exitosas, la latencia p95 o las tareas procesadas correctamente por minuto. Es el valor medido.
- **SLO (Service Level Objective)**: el objetivo que un SLI debe cumplir dentro de una ventana temporal, como "disponibilidad ≥ 99,9% en una ventana móvil de 30 días". Es el listón interno de aprobado.
- **SLA (Service Level Agreement)**: un compromiso formal, habitualmente contractual, frente a clientes, con compensaciones como créditos o reembolsos si se incumple. Es el acuerdo con consecuencias.

La relación es directa: mides con SLIs, fijas objetivos internos con SLOs y plasmas el compromiso externo en un SLA. El SLO suele ser más estricto y detallado que el SLA, dejando margen de seguridad para la promesa externa. Un SLA del 99,95% puede apoyarse en un SLO interno más exigente —conviene recordar que, cuanto menor es el porcentaje, más laxo es el objetivo—.

En resumen: el SLI es la regla de medir, el SLO es la nota de corte y el SLA es el contrato con los clientes.

## Elegir buenos SLIs

La mitad de un buen SLO depende de elegir bien el SLI. Un error frecuente consiste en usar métricas de infraestructura como SLIs: uso de CPU, I/O de disco o memoria. Son importantes, pero describen el estado de la máquina y no la experiencia del usuario. Un servicio puede responder sin problemas al 100% de CPU y, al contrario, fallar con CPU baja porque un servicio aguas abajo ha agotado el tiempo de espera.

Los mejores SLIs parten de la perspectiva del usuario y suelen expresarse como una proporción entre eventos buenos y eventos totales:

- Disponibilidad: peticiones exitosas / peticiones totales. Hay que definir con precisión qué es "éxito": si los códigos 5xx cuentan como fallo y si los códigos de error de negocio cuentan debe alinearse con lo que percibe el usuario.
- Latencia: peticiones dentro de un umbral de latencia / peticiones totales, por ejemplo "el 95% de las peticiones responden en menos de 300ms".
- Tasa de error: la fracción de peticiones fallidas, que es en esencia el reverso de la disponibilidad.
- Rendimiento (throughput): tareas procesadas correctamente por unidad de tiempo, habitual en pipelines asíncronos.

Dos principios ayudan mucho. Primero, mantenerlos pocos y enfocados: dos o tres SLIs para un servicio central bastan; tener decenas significa no tener prioridades reales. Segundo, deben ser medibles y recogerse de forma automática: un SLI seguido a mano rara vez sobrevive a un trimestre.

Conviene distinguir los dos contextos. Los servicios orientados a peticiones giran en torno a tasa de éxito y latencia. Los pipelines de datos no tienen una "petición de usuario", así que miran la frescura y el rendimiento, como "que el retraso entre que se produce un mensaje y es consultable se mantenga por debajo de cinco minutos".

## Qué tan alto debe ser el objetivo

El reflejo clásico de quien empieza es apuntar al 99,99% o incluso al 99,999%. La fiabilidad no es "cuanto más alta mejor" en abstracto; es un equilibrio entre la satisfacción del usuario y el coste de mantenimiento.

Empieza por lo que usuarios y negocio pueden tolerar. Los flujos de pago, inicio de sesión y pedidos son muy sensibles a fallos y justifican objetivos más estrictos; los informes internos y trabajos offline toleran lentitud puntual o reintentos y no necesitan cuatro nueves. Mira también el historial: si el servicio lleva tiempo operando al 99,92%, exigir un 99,99% mañana provocará incumplimientos constantes y el objetivo perderá credibilidad. Un enfoque realista consiste en fijar un objetivo ligeramente por encima del nivel actual e ir ajustándolo con el tiempo, en lugar de saltar de golpe.

Traducir los porcentajes a tiempo de inactividad hace tangible el compromiso:

| Objetivo de disponibilidad | Inactividad permitida en 30 días |
|---|---|
| 99% | unas 7,2 horas |
| 99,9% | unos 43 minutos |
| 99,95% | unos 21,6 minutos |
| 99,99% | unos 4,3 minutos |

Así que un 99,9% parece estar a solo un 0,1% de la perfección, pero presupuesta aproximadamente 43 minutos de caída al mes. Si eso es suficiente o no es una decisión que el equipo debe tomar con conocimiento de causa.

## Presupuesto de errores: donde los SLOs se ganan su valor

El concepto complementario más valioso es el **presupuesto de errores (error budget)**, que se calcula de forma muy sencilla:

```text
Presupuesto de errores = 1 − SLO
```

Para un objetivo del 99,9%, el presupuesto es del 0,1%: unos 43 minutos de indisponibilidad (o un volumen equivalente de peticiones fallidas) a lo largo de 30 días. Esa es la cuota de imperfección que el equipo tiene permiso explícito para gastar.

Con un presupuesto, la tensión entre velocidad de desarrollo y fiabilidad cuenta con un árbitro objetivo. Cuando queda presupuesto de sobra, puedes lanzar nuevas funcionalidades y hacer cambios de arquitectura con agilidad; cuando está cerca de agotarse, congelas cambios arriesgados y priorizas la estabilidad. En lugar de discutir por intuición si conviene desplegar, el equipo mira el presupuesto restante: cuánto riesgo puede permitirse todavía.

El presupuesto también ancla el SLO a datos reales. No es una estimación; se calcula a partir del SLI durante la ventana. Más peticiones fallidas significan menos presupuesto disponible.

## Elegir la ventana temporal

Un SLO siempre debe llevar una ventana temporal; sin ella, "99,9%" no significa nada: cumplirlo un día dice muy poco sobre el mes.

La opción más habitual es una ventana móvil de 28 o 30 días, en la que en cualquier instante se evalúan los últimos 28 o 30 días. Es suave, de modo que un fallo no se "reinicia" artificialmente al cambiar de mes natural, y encaja bastante bien con el ciclo mensual de percepción del usuario. Las ventanas de mes natural o trimestre son otra alternativa: sus cortes limpios facilitan los informes externos, pero un fallo pequeño a principios de mes tiñe todo el mes y el comportamiento resulta rígido en las fronteras.

Las ventanas móviles son más comunes en la práctica. Una ventana larga hace que el SLO sea más difícil de romper, pero las alertas reaccionan más despacio; una ventana corta es más sensible, pero salta ante fluctuaciones normales. Este equilibrio vuelve a aparecer al diseñar las alertas.

## Del SLO a las alertas: burn rate

Muchos equipos definen SLOs pero nunca los usan para alertar y vuelven a los umbrales de CPU. Eso desperdicia el SLO. Las alertas guiadas por SLO vigilan la **tasa de consumo del presupuesto de errores (burn rate)**:

```text
burn rate = tasa de error real / tasa de error permitida por el SLO
```

Un burn rate de 1 significa que el presupuesto se está consumiendo exactamente al ritmo previsto; por encima de 1 significa más rápido de lo previsto; cuanto mayor sea el número, más urgente es el incidente. Si la tasa de error permitida es del 0,1% y la tasa actual es del 1%, el burn rate es de 10.

Alertar directamente sobre "SLO incumplido" tiene dos problemas. Una ventana larga reacciona tarde al inicio de un incidente; una ventana corta se dispara con el ruido normal. El enfoque maduro, popularizado en *The Site Reliability Workbook*, son las **alertas con múltiples ventanas y múltiples burn rates**: se evalúa una ventana larga para confirmar persistencia y gravedad, y una ventana corta para que la alerta se cierre rápido tras la recuperación; ambas deben superar el umbral para notificar.

Para un SLO del 99,9% en 30 días, unos parámetros iniciales típicos son:

| Nivel de alerta | Ventana larga | Ventana corta | Burn rate | Presupuesto consumido al dispararse |
|---|---|---|---|---|
| Aviso de guardia (Page) | 1 hora | 5 minutos | 14,4× | cerca del 2% |
| Aviso de guardia (Page) | 6 horas | 30 minutos | 6× | cerca del 5% |
| Ticket | 3 días | 6 horas | 1× | cerca del 10% |

Un 14,4× significa que a ese ritmo se consumiría alrededor del 2% del presupuesto mensual en una hora: un incidente grave en curso que merece despertar a quien está de guardia de inmediato. Un 6× corresponde a cerca del 5% en una ventana más larga y sigue siendo urgente. La regla de 1× en tres días detecta la erosión lenta ("con esta tendencia el presupuesto se agotará"), que amerita un ticket y no una llamada a medianoche. Ajusta estas cifras a la ventana de tu SLO y al ritmo de tu equipo.

Como resultado, las alertas cambian de naturaleza: dejan de decir "un recurso cruzó un umbral" para decir "la experiencia de usuario está consumiendo el presupuesto de fiabilidad que prometimos", y cada aviso corresponde a un impacto real.

## Un ejemplo concreto

Tomemos el servicio de pagos. El equipo fija dos SLOs orientados al usuario:

- Disponibilidad: en una ventana móvil de 30 días, tasa de éxito de `POST /v1/payments` ≥ 99,9% (los errores 5xx y los códigos de fallo explícito de negocio de pago cuentan como fallos);
- Latencia: el 95% de las peticiones de pago por debajo de 500ms en la misma ventana.

Los datos del SLI no necesitan un sistema aparte. Los [wide events](/es/posts/wide-events/) del servicio de pagos ya incluyen `http.response.status_code` y `duration.ms`, y las convenciones semánticas de [OpenTelemetry](/es/posts/open-telemetry/) mantienen coherentes los nombres de campo entre servicios; agregar éxitos y totales por ruta en el momento de consulta produce el SLI y permite compararlo con el SLO y calcular el presupuesto restante.

Durante el incidente de tasa de fallos, la nueva versión junto con un timeout de canal elevó los errores al 1% —diez veces el 0,1% permitido, un burn rate cercano a 10—. Puede que la regla de 14,4× en una hora todavía no se hubiera disparado, pero la de 6× en seis horas avisa primero, y la persona de guardia aplica el método de [Qué es la observabilidad](/es/posts/what-is-observability/) —segmentar métricas, saltar por la Trace, leer los logs— para aislar el timeout del canal aguas abajo. Después, la revisión del incidente puede citar cuánto presupuesto de SLO se consumió y si se activó la política de congelación de despliegues, en vez de un vago "parecía grave".

## Cómo implementarlo

**1. Empieza con uno o dos servicios centrales y sus SLIs.** Comienza por los recorridos más sensibles para el usuario, como pagos, inicio de sesión y pedidos. Deja por escrito qué cuenta exactamente como éxito para que todos los equipos calculen el mismo número.

**2. Calibra los objetivos con datos históricos.** Revisa la tasa de éxito y la latencia reales del último mes o dos y fija un objetivo alcanzable, endureciéndolo cada trimestre si hace falta.

**3. Reutiliza la telemetría existente.** Deriva los SLIs de métricas o wide events siempre que sea posible; no mantengas un pipeline paralelo de estadísticas de SLO que inevitablemente acabará discrepando del principal.

**4. Define una política de presupuesto de errores.** Permite la iteración normal cuando hay presupuesto holgado; congela lanzamientos arriesgados y prioriza trabajo de estabilidad cuando escasea. Acuerda la política con ingeniería y negocio por adelantado, no en medio de un incidente.

**5. Alerta por burn rate, según gravedad.** El consumo rápido genera aviso de guardia; el consumo lento crea tickets. Usa múltiples ventanas para reducir el ruido y revisa periódicamente si cada alerta se correspondió realmente con impacto en usuarios.

**6. Revisa y ajusta de forma continua.** Una vez por trimestre comprueba si el SLO sigue siendo adecuado: ajústalo al alza si es demasiado laxo, relájalo si el equipo lo incumple constantemente y aclara definiciones de SLI ambiguas. Los SLOs son documentos vivos.

## Malentendidos comunes

- **"Un SLO es solo una línea de umbral en un panel."** Un umbral es monitorización; un SLO es un objetivo con ventana temporal, presupuesto de errores y decisiones asociadas. Uno vigila una métrica aislada; el otro gobierna la fiabilidad global durante un periodo.
- **"Una disponibilidad del 99,99% siempre es mejor."** Un objetivo demasiado alto paraliza los despliegues, dispara el coste y pierde credibilidad si es inalcanzable. Ajusta el objetivo a las necesidades del usuario y a la realidad actual.
- **"El SLA es el SLO."** El SLA es el contrato externo con consecuencias; el SLO es un objetivo interno de gestión. Usar directamente el SLA como meta interna suele ser demasiado laxo y carece de presupuesto y diseño de alertas.
- **"La CPU y el disco pueden ser SLIs."** Son causas y medios, no experiencia de usuario. Las métricas de infraestructura sirven para alertas de recursos, pero no deben sustituir a SLIs orientados a peticiones.
- **"Definir un SLO evita caídas."** No impide los fallos; mide su impacto y da una base a presupuestos y alertas. Los fallos seguirán ocurriendo: el objetivo es responder más rápido y tomar decisiones mejor fundamentadas.
- **"Más alertas significan más seguridad."** Las alertas desconectadas del SLO suelen ser ruido que ahoga las señales importantes. Las alertas por burn rate valen precisamente porque son pocas y precisas.

## En resumen

Un SLO convierte la fiabilidad en un objetivo medible y acotado en el tiempo: el SLI mide la experiencia de usuario, el SLO fija el listón de aprobado, el presupuesto de errores otorga un margen gastable de imperfección y las alertas por burn rate notifican solo cuando se acumula impacto real. No sustituye a la monitorización ni a las trazas; organiza esas señales para que despliegues, alertas y revisiones decidan a partir de los mismos números. Empezar con uno o dos servicios centrales, un par de SLIs y datos de wide events y métricas ya existentes resulta mucho más práctico que diseñar un sistema perfecto de SLOs para toda la empresa desde el primer día.

En próximos artículos trataremos la propagación de contexto y el muestreo, cómo estructurar logs y conectarlos con wide events y cómo operar el Collector en producción; la política de presupuesto de errores y la configuración concreta de alertas multiventana pueden ampliarse por separado.

## Lecturas recomendadas

- *Site Reliability Engineering: How Google Runs Production Systems*, capítulos 3, 4 y 6 (Embracing Risk, Service Level Objectives, Monitoring Distributed Systems)
- *The Site Reliability Workbook*, capítulos SLO y Alerting on SLOs (las tablas originales de parámetros de múltiples ventanas y múltiples burn rates)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
