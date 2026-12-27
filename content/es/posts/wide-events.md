---
title: "Qué son los wide events"
date: 2026-12-26T11:00:00+08:00
draft: false
translationKey: wide-events
summary: "Un wide event (evento ancho) es un único registro estructurado que reúne tantas dimensiones como sea práctico sobre una unidad de trabajo, preservando campos de alta cardinalidad y difiriendo la agregación al momento de la consulta. Este artículo explica por qué surgieron, su origen, cómo se relacionan con métricas, logs y trazas, y cómo aplicarlos con OpenTelemetry."
tags: [wide-events, observability, structured-logging, tracing]
categories: [deep-dive]
---

## En una frase

Un evento ancho (wide event) es un único registro estructurado tan completo en columnas como resulte práctico. Cuando termina una petición, una tarea en segundo plano o el procesamiento de un mensaje, escribes en un solo registro todo lo que podría importar durante una investigación —quién la envió, qué ruta siguió, qué versión la atendió, cuánto tardó cada llamada aguas abajo, el resultado y los atributos de negocio— y dejas la agregación y el filtrado para el momento de la consulta.

"Ancho" significa muchos campos y dimensiones, no una línea de log muy larga. Comprime la fotografía completa de una petición en una única fila consultable, en lugar de obligarte a reconstruirla después a partir de una docena de líneas dispersas.

## Partiendo del problema de unir logs

Volvamos al servicio de pagos. Una petición de pago atraviesa la pasarela, autenticación, pedidos, el canal de pago, la caché y la base de datos. Los logs suelen verse así:

```text
10:00:01 auth ok user=u_88421
10:00:01 cache miss key=cart:9921
10:00:01 db query orders 12ms
10:00:02 channel timeout order=o_5561
10:00:02 request failed status=502
```

Cada línea anota un hecho local, así que al depurar tienes que volver a coserlas usando trace IDs, ventanas de tiempo e IDs de pedido. Los logs se acumulan, pero cuando preguntas "de las peticiones fallidas recientes, ¿cuántas venían de la nueva versión, de un canal concreto o de un tenant concreto?", esos campos viven en líneas distintas y solo se pueden cruzar con grep y alineación manual.

Las métricas son el extremo opuesto. Para ser baratas y rápidas, se preagregan en el momento de escritura convirtiéndose en números más unas pocas etiquetas de baja cardinalidad, como servicio y código de estado. Pueden avisarte de que sube la tasa de fallos, pero no permiten bajar por dimensiones como `user_id` u `order_id`: las combinaciones posibles son casi infinitas y harían explotar las series temporales si se usaran como etiquetas.

Los wide events cubren ese hueco: no dispersan el contexto como los logs estrechos ni eliminan el detalle de antemano mediante agregación como las métricas.

## Cómo es un wide event

Abajo tienes un wide event simplificado emitido al completarse una petición de pago:

```json
{
  "timestamp": "2026-12-26T02:15:30.120Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service.name": "payment",
  "service.version": "2.4.1",
  "deployment.environment": "prod",
  "http.method": "POST",
  "http.route": "/v1/payments",
  "http.response.status_code": 502,
  "user.id": "u_88421",
  "tenant.id": "t_7f3",
  "region": "cn-east-1",
  "order.id": "o_5561",
  "payment.channel": "acme",
  "order.amount": 199.0,
  "currency": "CNY",
  "feature.flag.routing": "v2",
  "duration.ms": 412,
  "db.duration.ms": 12,
  "cache.duration.ms": 3,
  "downstream.duration.ms": 380,
  "error.type": "channel_timeout"
}
```

Hay varios detalles clave:

- **La granularidad es una unidad de trabajo**. Este evento corresponde a una petición a `/v1/payments`; las tareas en segundo plano, webhooks y consumidores de colas funcionan igual.
- **Los campos son dimensiones**. Valores de alta cardinalidad como `user.id` y `order.id` se conservan directamente, sin agruparse de antemano.
- **Estructurado y consultable**. Cada campo tiene nombre y tipo; no hace falta parsear texto con expresiones regulares.
- **Incluye tiempos y resultado**. La duración total, el desglose por segmento, el código de estado y el tipo de error están visibles a la vez.

En la práctica suele utilizarse una estructura plana `key: value` sin anidamiento. Los atributos de OpenTelemetry también son en esencia pares clave-valor planos, donde la agrupación semántica se expresa con prefijos como `http.*` y `db.*`.

## Por qué funciona lo "ancho": alta cardinalidad y agregación en lectura

Los wide events funcionan por dos motivos.

El primero es preservar dimensiones de alta cardinalidad. La cardinalidad mide cuántos valores distintos puede tomar una dimensión. `payment.channel` quizá tenga apenas una docena de valores (baja cardinalidad, válida para etiquetas de métricas); `user.id`, `order.id` y `trace_id` son casi únicos por petición (alta cardinalidad). Los sistemas de métricas suelen admitir solo etiquetas de baja cardinalidad por eficiencia, mientras que los wide events son registros crudos en un almacén columnar sobre los que se puede hacer `GROUP BY` por cualquier campo, incluso los de cardinalidad extrema como los IDs de usuario.

El segundo es diferir la agregación al momento de la consulta. Las métricas agregan en escritura: cada petición se transforma al llegar en un contador o un histograma y el detalle se pierde en el camino. Los wide events agregan en lectura: se conservan los eventos originales y el motor de consultas calcula tasas de éxito, p95 y distribuciones de error bajo demanda. Las consultas consumen más cómputo, pero cualquier segmentación que no hubieras previsto pasa a ser respondible.

Es la misma idea de [Qué es la observabilidad](/es/posts/what-is-observability/): la monitorización responde "¿está sano el sistema?", mientras que la observabilidad debe explicar "¿por qué llegó a este estado?". Los wide events convierten el "poder cruzar cualquier combinación de dimensiones" en una decisión de modelo de datos: guarda primero los datos completos y haz las preguntas después.

Una descripción muy citada en la práctica de la observabilidad lo expresa así: los datos se almacenan como eventos de log estructurados arbitrariamente anchos (a menudo llamados "canonical logs" o "service logs"), normalmente con los IDs de traza y span adjuntos. Estos eventos pueden visualizarse en el tiempo como una traza, acotarse hasta un único evento o observarse a vista de pájaro; se interactúa con ellos mediante GROUP BY y desgloses. La agregación ocurre al leer y los eventos originales se preservan para consultas ad hoc, de modo que métricas, logs y trazas pueden derivarse de los mismos datos.

## Un conjunto de datos, tres vistas

Los wide events no fusionan métricas, logs y trazas en un único sistema monolítico. Más bien, los tres pueden verse como **vistas distintas de los mismos datos de eventos**:

- Ordenados en el tiempo y enlazados por `trace_id`, los eventos forman una traza distribuida;
- Agregar `duration.ms` y `http.response.status_code` al leer produce métricas, como tasa de éxito y percentiles de latencia;
- Inspeccionar todos los campos de un solo evento equivale a una línea de log estructurado.

Conviene entender los "tres pilares" como tres formas de usar los datos y no como tres almacenes que deban mantenerse separados a toda costa. Es una postura consolidada en el sector: la charla de USENIX LISA 2019 *Wide Event Analytics* calificó el debate entre trazas y eventos de "falsa dicotomía": un Span ya es un evento con atributos, y los wide events también pueden derivarse de las trazas.

## De dónde surgió

Los wide events no son una invención reciente; su linaje es bastante claro.

Hacia 2019, varios equipos empezaron a emitir una única línea de log muy densa en información al final de cada petición, junto a los logs dispersos habituales, resumiendo las características clave de esa petición. El patrón se aplicó a todo tipo de servicios: APIs externas, cada webhook, tokenización en bóvedas sensibles, cargas de páginas en paneles. Pronto comprobaron que reunir los datos en una sola línea densa hacía las consultas y agregaciones más fáciles de escribir y más rápidas de ejecutar. Era casi la misma idea que los wide events, solo que expresada entonces en forma de "línea de log".

A medida que maduraron el análisis de alta cardinalidad y el trazado distribuido, la idea se sistematizó y se convirtió en un formato central en las discusiones sobre Observability 2.0: conservar en un evento tantas dimensiones como sea posible y derivar todo lo demás a partir de ahí. Los almacenes columnares y los backends de trazas siguieron la misma dirección, ya que un Span raíz con atributos ricos es, por naturaleza, un wide event.

Así, el germen fue "una línea de log agregada"; conforme maduraron los motores de consulta y el trazado, evolucionó hasta convertirse en un modelo de eventos multidimensional y consultable del que derivan las demás vistas.

## Cómo se relaciona con OpenTelemetry

Los wide events abordan el modelo de datos y el diseño de campos; [OpenTelemetry](/es/posts/open-telemetry/) aborda los estándares de recolección, transporte y nomenclatura. Ambos se complementan en lugar de competir.

En el ecosistema OTel, los wide events tienen dos soportes naturales:

- **Un Span raíz (o un Span marcado como principal)**. El span raíz de una petición lleva todos los atributos estándar (`http.*`, `db.*`) más los atributos de negocio, por lo que ya es un wide event en sí mismo. La guía comunitaria *A Practitioner's Guide to Wide Events* propone añadir un atributo de convención `main=true` al Span que envuelve una petición completa; así, una sola consulta `SELECT count(*) ... WHERE main = true GROUP BY http.route` muestra el perfil de tráfico de cada servicio.
- **Un LogRecord**. Un log estructurado emitido al finalizar la petición también funciona como wide event, y resulta especialmente útil para tareas en segundo plano y mensajes asíncronos que no tienen un contexto de petición completo.

Las convenciones semánticas de OTel dan nombres coherentes a estos campos —`service.name`, `http.route`, `db.system`, etc.— evitando que el servicio A llame `user_id` a lo que el servicio B llama `uid`. OTLP y el Collector entregan los datos con fiabilidad. Pero OTel pone la tubería y el vocabulario; **qué campos incluir sigue siendo tu decisión de diseño**.

## Un ejemplo concreto

Volvamos al incidente de la tasa de fallos en el servicio de pagos.

Con wide events, el servicio de pagos deja de emitir una docena de líneas de log sueltas. Produce un único evento completo al terminar la petición o concentra los atributos en el Span raíz. La investigación transcurre aproximadamente así:

1. Agregas los eventos por `service.version` y `payment.channel`, y ves que los fallos se concentran en la versión `2.4.1` y el canal `acme`;
2. Agrupas por `http.response.status_code` y confirmas que se trata de 502 y no de errores 4xx;
3. Sacas algunos eventos con error: `downstream.duration.ms` llega a 380ms y `error.type = channel_timeout`, señalando un timeout del canal aguas abajo;
4. Para ver la cadena de llamadas, saltas mediante `trace_id` a la Trace correspondiente y revisas el Span hijo en el salto del canal de pago;
5. Para evaluar el impacto sobre un tenant concreto, filtras directamente por `tenant.id` y `user.id`: esas dimensiones de alta cardinalidad estaban en los eventos desde el principio, sin añadir instrumentación ni redesplegar.

Esos mismos eventos permiten agregar directamente tasa de éxito y latencia p95, e incluso servir como fuente de datos para los SLOs. El ahorro es directo: la información necesaria para investigar se captura al recolectar, en lugar de añadirse bajo la presión de un incidente.

## Ventajas y beneficios

Cuando los wide events se aplican en el día a día de ingeniería, los principales beneficios son:

- **Las preguntas imprevistas siguen teniendo respuesta**. Se conservan los eventos originales y las dimensiones de alta cardinalidad, así que durante un incidente puedes segmentar por cualquier combinación sin añadir instrumentación ni volver a desplegar. Esta es la diferencia de fondo frente a las métricas preagregadas.
- **Contexto reunido en un solo lugar, sin unir piezas**. Punto de entrada, llamadas aguas abajo, duraciones, resultado y atributos de negocio conviven en un mismo registro, eliminando la alineación manual de una docena de logs estrechos por trace ID y marca de tiempo; las investigaciones se acortan.
- **Las tres señales permanecen alineadas**. Métricas, logs y trazas derivan de los mismos eventos, evitando el clásico "las métricas dicen A, los logs dicen B y no hay traza para esa petición"; líneas temporales y estadísticas coinciden por construcción.
- **Consultas más simples y agregación más rápida**. La información está concentrada en una sola fila y los nombres de campo son directamente las dimensiones de consulta; en un almacén columnar, los GROUP BY y agregaciones son más cortos de escribir y más rápidos de ejecutar.
- **Correlación integrada de serie**. `trace_id`, `span_id` y `request_id` son campos normales: los eventos pueden contabilizarse de forma independiente y al mismo tiempo saltar directamente a la Trace completa, sin costura entre eventos y trazado.
- **Un único conjunto de datos, mejor control de costes**. No recoges ni almacenas el mismo hecho por separado para métricas, logs y trazas, reduciendo escrituras y retención duplicadas; combinado con muestreo por evento (conservar todos los errores y muestrear el tráfico normal), el coste puede estimarse por unidad de trabajo.
- **SLO y análisis de negocio reutilizan los mismos datos**. Tasa de éxito, latencia y presupuestos de errores se agregan directamente desde los eventos, evitando informes paralelos que acaban contradiciendo a la monitorización; los mismos datos pueden analizarse por canal, tenant o versión, casi como una capa de BI sobre datos del sistema.

Estos beneficios tienen una condición previa: los campos deben diseñarse bien y las políticas de muestreo y retención deben acompañar. Los wide events reducen la complejidad de consulta y correlación; no reducen automáticamente el coste de recolección, tema que vemos a continuación.

## Cómo implementarlo

**1. Usa una granularidad por unidad de trabajo.** Una petición, una tarea programada o un mensaje consumido corresponde a un wide event. No dividas una misma petición en varios eventos inconexos o volverás al problema de coser logs.

**2. Agrega al final.** Acumula atributos en un objeto de contexto ligado a la petición y emite una sola vez al devolver la respuesta (o al terminar el trabajo). Los detalles intermedios pueden seguir existiendo como Spans hijos o logs de depuración, pero debe haber un único "evento principal" por unidad.

**3. Diseña los campos a partir de las preguntas de investigación.** Empieza por aquello por lo que querrás segmentar y filtrar, y luego lista los campos: servicio y versión, entorno y región, ruta y estado, identificadores de alta cardinalidad como usuario o tenant, dimensiones de negocio (canal, importe, feature flags), desglose de duraciones y tipo de error. Sigue las convenciones semánticas de OTel para los nombres estándar y usa un prefijo coherente para los campos de negocio propios.

**4. Adopta una convención de main-span / evento principal.** Procura que cada servicio emita exactamente un evento o Span que marque la unidad completa de trabajo; de lo contrario, una avalancha de Spans hijos distorsionará las estadísticas de tráfico y complicará las consultas.

**5. Planifica muestreo y costes desde el inicio.** Cada wide event ocupa más espacio y retener el 100% resulta caro. Un enfoque habitual combina muestreo en cabecera (head sampling) como base, muestreo en cola (tail sampling) para conservar errores y peticiones lentas (manteniendo casi el 100% de los errores), envío por lotes mediante el Collector e índices solo en los campos más consultados. No guardes indefinidamente todo el detalle de alta cardinalidad: aplica retención escalonada.

**6. No elimines las métricas.** Las métricas estables, de alta frecuencia y baja cardinalidad —como CPU, longitud de cola o QPS por ruta fija— siguen siendo más baratas y rápidas preagregadas; los wide events se encargan de la investigación compleja, desconocida y de alta cardinalidad. Ambos conviven.

## Malentendidos comunes

- **"Un wide event es solo una línea de log extra larga."** Lo decisivo son los campos estructurados, las dimensiones de alta cardinalidad y la capacidad de consulta, no la longitud. Pegar texto en una sola línea sin nombres de campo sigue sin poder agruparse con `GROUP BY`.
- **"Los wide events sustituyen a métricas, logs y trazas."** Unifican la forma de almacenamiento y el enfoque de consulta, no las otras dos vistas. Las métricas preagregadas siguen ganando en coste y latencia, y la estructura temporal de las Traces es insustituible; la formulación precisa es "un conjunto de datos, tres vistas derivadas".
- **"Cuanto más ancho, mejor: mételo todo."** Más campos implican más coste de ingesta, almacenamiento y consulta, además de más ruido. Diseña en función de las necesidades de investigación; los detalles accesibles en Spans hijos mediante `trace_id` no necesitan duplicarse. La anchura tiene límites.
- **"Integrar OpenTelemetry te da wide events automáticamente."** OTel aporta el soporte, el protocolo y el estándar de nomenclatura; no decide los campos por ti. Las dimensiones de negocio, la agregación a nivel de petición, la marca de span principal y el muestreo siguen requiriendo diseño propio.
- **"Los wide events son solo para peticiones HTTP."** Las tareas en segundo plano, webhooks, consumo de mensajes y procesos batch programados también son unidades de trabajo; sin contexto HTTP, usa un LogRecord o evento personalizado con campos como nombre del job e ID de lote.
- **"Los wide events hacen innecesarios los logs normales."** No. Los logs de depuración finos y los logs de bibliotecas de terceros siguen teniendo valor; los wide events actúan como columna vertebral e índice, mientras que los logs detallados apoyan el análisis en profundidad.

## En resumen

Los wide events reúnen el contexto de investigación de una unidad de trabajo en un registro estructurado de alta cardinalidad, conservan los datos originales y difieren la agregación al momento de la consulta, lo que permite cruzar cualquier combinación de dimensiones; métricas, logs y trazas pueden derivarse de ese mismo conjunto de datos. Nacieron de las líneas de log canónicas y hoy cuentan con un soporte estándar en OpenTelemetry, pero el diseño de campos, el muestreo y el gobierno de costes siguen siendo trabajo de ingeniería real. La anchura no es el fin; poder hacer cualquier pregunta a posteriori sí lo es.

En próximos artículos seguiremos esta línea: cómo funcionan realmente la propagación de contexto y la correlación de trazas, cómo elegir estrategias de muestreo, cómo estructurar logs y conectarlos con los wide events, y cómo operar el Collector en producción.

## Lecturas recomendadas

- [A Practitioner's Guide to Wide Events (la convención main-span)](https://cleskowsky.github.io/assets/papers_we_love/a_practitioners_guide_to_wide_events.pdf)
- [USENIX LISA 2019 — Wide Event Analytics](https://www.usenix.org/sites/default/files/conference/protected-files/lisa19_slides_wiedler.pdf)
