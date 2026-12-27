---
title: "Qué es OpenTelemetry"
date: 2026-12-26T10:00:00+08:00
draft: false
translationKey: open-telemetry
summary: "OpenTelemetry es un estándar y conjunto de herramientas de observabilidad independiente de proveedores que unifica las APIs de instrumentación, el protocolo de transporte y las convenciones de campos para métricas, logs y trazas. Este artículo cubre su origen, el papel de la API, el SDK, OTLP, el Collector y las convenciones semánticas, y cómo fluyen los datos desde las aplicaciones hacia cualquier backend."
tags: [opentelemetry, observability, tracing, standards]
categories: [deep-dive]
---

## En una frase

OpenTelemetry (abreviado OTel) es un estándar y conjunto de herramientas open source de observabilidad, independiente de proveedores. Define cómo deben instrumentarse, transportarse y nombrarse los datos de telemetría, y ofrece un SDK unificado junto con un agente de recolección que envía métricas, logs y trazas desde tus aplicaciones al backend que elijas.

Piensa en ello como el enchufe universal y el estándar de contenedores de la observabilidad. Antes, cada proveedor tenía su propia forma de clavija y su tamaño de contenedor; en cuanto conectabas tus datos, quedabas atado. OTel estandariza tanto la interfaz como el empaquetado. La carga sigue siendo tuya; a qué almacén la envías depende solo de ti.

## Por qué existe

Para entender OTel hay que mirar la etapa de fragmentación de estándares a la que puso fin.

- Alrededor de 2016, Uber lanzó OpenTracing para unificar la API de trazado: las aplicaciones se instrumentan contra una interfaz estándar, mientras que el backend detrás —Jaeger o Zipkin— pasa a ser una decisión de despliegue.
- En 2018, Google publicó OpenCensus, otra biblioteca unificada de instrumentación con un alcance más amplio que cubría tanto métricas como trazas.
- Ambos proyectos se solapaban y competían, obligando a los usuarios a elegir entre dos estándares. En 2019 se fusionaron en OpenTelemetry, que fue aceptado en la CNCF en mayo de ese año.
- Las trazas alcanzaron su versión estable 1.0 en 2021, mientras métricas y logs maduraban en los años siguientes; el proyecto pasó a fase de incubación en la CNCF en agosto de 2021. En mayo de 2026, OpenTelemetry se graduó, convirtiéndose en uno de los proyectos de mayor madurez de la CNCF.

El dolor previo era la dependencia de proveedor (vendor lock-in): una aplicación escrita contra el SDK del proveedor A tenía su formato de datos, comportamiento de muestreo y API de backend atados a ese proveedor. Cambiar de backend —de un SaaS comercial a un Jaeger/Tempo autogestionado, o a otro proveedor cloud— implicaba a menudo reescribir toda la instrumentación, y logs, métricas y trazas dejaban de encajar entre sí. El objetivo de OTel fue desacoplar la instrumentación del backend: instrumentar contra APIs estándar, enviar los datos mediante un protocolo estándar y permitir que cualquier backend los reciba.

## Qué unifica

OTel es mucho más que un SDK. Unifica cuatro piezas.

**Un modelo de señales unificado.** Métricas, logs y trazas son las tres señales principales, y se están añadiendo nuevas como los perfiles (profiles). Ya no se recogen de forma aislada: los Spans de una Trace, los logs y las métricas de una misma petición comparten contexto y atributos de recurso (Resource) y permiten saltar de uno a otro. Es la idea de que "las señales deben enlazarse entre sí" de [Qué es la observabilidad](/es/posts/what-is-observability/), y OTel aporta la base estándar para que esa correlación funcione.

**Convenciones de campos unificadas: convenciones semánticas.** Un formato común por sí solo no basta. Si el proveedor A llama `http.url` a un campo y el proveedor B lo llama `url`, los datos siguen sin alinearse. OTel define un conjunto de nombres estándar de atributos como `service.name`, `http.request.method`, `http.response.status_code`, `http.route` y `db.system`, con convenciones para HTTP, bases de datos, RPC y mensajería. Todos los backends leen el mismo vocabulario, de modo que paneles y consultas se vuelven reutilizables.

**Un protocolo de transporte unificado, OTLP.** El OpenTelemetry Protocol está basado en Protobuf, funciona sobre gRPC o HTTP y define cómo se codifican y agrupan en lotes las señales. Cualquier backend que implemente OTLP puede recibirlo. Se ha convertido en el estándar de facto de la industria y la mayoría de las plataformas de observabilidad lo aceptan directamente.

**Una canalización de recolección unificada, el Collector.** El Collector es un agente independiente escrito en Go que se sitúa entre las aplicaciones y los backends, operando como una tubería receivers → processors → exporters: acepta OTLP u otros formatos, agrupa en lotes, filtra, anonimiza, enriquece atributos, aplica muestreo basado en cola (tail-based sampling) y reenvía los datos a uno o varios backends.

## Cómo fluyen los datos

Un recorrido típico de petición funciona así:

Dentro del proceso de la aplicación, la API define qué registrar —Spans, Meters, LogRecords—, mientras que el SDK genera los datos, los muestrea y los agrupa en lotes, adjuntando un Resource que describe quién los produjo: nombre del servicio, versión, ID de instancia y entorno de despliegue. Cuando la petición cruza fronteras entre servicios, el contexto de trace ID y span ID se propaga en la cabecera `traceparent` definida por la especificación W3C Trace Context (Recomendación del W3C desde 2020). El servicio aguas abajo extrae ese contexto y crea Spans hijos, ensamblando así una Trace completa.

```text
App A (SDK/Agente) ──OTLP──▶ Collector ──▶ Backends de trazas / métricas / logs
App B (SDK/Agente) ──OTLP──↗
```

El Collector suele desplegarse de dos maneras:

- **Agente (Agent)**: desplegado junto a la aplicación, por ejemplo como DaemonSet o Sidecar, recibiendo y procesando el tráfico local antes de reenviarlo.
- **Pasarela (Gateway)**: desplegado de forma independiente en el clúster, agregando múltiples agentes y encargándose del muestreo en cola centralizado, el enrutamiento y la gestión de credenciales.

Aquí tienes una configuración mínima del Collector:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch:
  resource:
    attributes:
      - key: deployment.environment
        value: prod
exporters:
  otlp:
    endpoint: backend:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp]
```

También es posible instrumentar sin modificar código. Adjunta el agente oficial de Java al comando de arranque y los frameworks HTTP, clientes de bases de datos y llamadas RPC habituales quedarán instrumentados automáticamente:

```bash
java -javaagent:opentelemetry-javaagent.jar -jar payment-service.jar
```

## Un ejemplo concreto

Retomemos el incidente de la tasa de fallos en pagos del artículo anterior. El servicio de pagos está en Java y el de pedidos en Python. Antes, cada equipo usaba el SDK de un proveedor distinto: las trazas estaban en la plataforma A, las métricas en la B y los logs en la C; durante un incidente solo se podían correlacionar usando marcas de tiempo y parámetros a mano.

Con OTel:

1. El servicio de pagos en Java adjunta el agente de instrumentación automática y el servicio de pedidos en Python usa el SDK de OTel, añadiendo en código solo unos pocos atributos de negocio, como el canal de pago y el código de error.
2. Ambos servicios propagan el contexto mediante la cabecera `traceparent`, de modo que las llamadas pasarela → pedidos → pagos → canal de pago aterrizan en una sola Trace con atributos estándar como `service.name` y `http.route`.
3. Todas las señales fluyen por OTLP hacia el Collector, que añade `deployment.environment`, las agrupa en lotes y muestrea conservando las peticiones con error antes de exportarlas a los backends autogestionados de trazas y métricas del equipo.
4. Durante la investigación, primero segmentas las métricas por versión y canal, saltas mediante el Trace ID al Span del servicio de pagos y luego correlacionas los logs de esa misma Trace para ver el detalle del timeout aguas abajo: exactamente el recorrido de investigación descrito en el artículo anterior.

Si más adelante el equipo reemplaza un SaaS comercial por una plataforma autogestionada —o al revés—, normalmente basta con cambiar la configuración del exporter en el Collector. El código de instrumentación en las aplicaciones no se toca. Ese es el valor práctico del desacoplamiento.

## Malentendidos comunes

- **"OTel es solo una herramienta de trazas."** Cubre métricas, logs y trazas, con perfiles y otras señales nuevas en camino. El trazado es simplemente su faceta más conocida.
- **"OTel es un backend o una plataforma APM."** No lo es. No almacena, consulta, alerta ni visualiza; eso corresponde al backend. OTel resuelve cómo se recogen y transportan los datos: se parece más al sistema postal y al embalaje estándar que a la oficina de correos en sí.
- **"Integrar el SDK significa tener observabilidad."** La observabilidad es una propiedad del sistema. Las tasas de muestreo, qué campos de las convenciones semánticas usas, si las etiquetas de Resource están completas, si se rompe la propagación de contexto y cómo diseñas el Collector determinan si los datos permiten profundizar. Instrumentar es solo el primer paso.
- **"El Collector es obligatorio."** No lo es; el SDK puede enviar OTLP directamente a un backend. Sin embargo, en producción suele añadirse un Collector porque el procesamiento centralizado, los reintentos, el control de caudal, el muestreo en cola, el aislamiento de credenciales y el enrutamiento a múltiples backends viven allí, evitando configurar credenciales en cada aplicación.
- **"La instrumentación automática sustituye por completo a la manual."** Los agentes cubren frameworks estándar de HTTP, bases de datos y RPC, pero la semántica de negocio —importe del pedido, canal, inquilino (tenant), códigos de error propios— sigue necesitando la API, y los protocolos no estándar requieren instrumentación personalizada.
- **"La independencia de proveedor significa que los backends son intercambiables."** La neutralidad del protocolo resuelve el transporte y la ingesta; los backends siguen diferenciándose mucho en capacidad de consulta, retención, alertas y precios. Las convenciones semánticas y las políticas de muestreo siguen necesitando gobierno, o los datos que lleguen a cualquier backend acabarán siendo "imposibles de buscar y desalineados".

## Madurez actual

En 2026, OTel es el estándar de facto para la observabilidad cloud-native: la CNCF anunció su graduación en mayo de 2026 y los principales proveedores de backends y proyectos open source ofrecen amplio soporte para OTLP. A nivel de especificación, el núcleo de trazas y métricas, el protocolo y la Logs Bridge API y su SDK son estables, aunque el estado varía según el lenguaje: el soporte de logs es estable en Java, Go, .NET y PHP, mientras que Python y JavaScript siguen poniéndose al día; la señal de Profiles continúa en desarrollo.

La recolección también se está ampliando. Más allá de los SDKs y agentes automáticos, la comunidad publicó en noviembre de 2025 la primera versión alpha de OpenTelemetry eBPF Instrumentation (OBI), que utiliza eBPF para recoger telemetría de forma no intrusiva en la capa del kernel: especialmente útil para código que no puedes modificar y para entornos políglotas.

## En resumen

OpenTelemetry es el estándar unificado para los datos de observabilidad: la API/SDK se ocupa de la instrumentación, OTLP del transporte, las convenciones semánticas aportan un vocabulario compartido, el Collector gestiona el procesamiento centralizado y el backend lo eliges tú. Nacido de la fusión de OpenTracing y OpenCensus, su valor central es desacoplar la instrumentación de los proveedores y permitir que las tres señales fluyan con contexto compartido y se enlacen entre sí. Sus límites también importan: no es una plataforma, no sustituye a un backend e integrar un SDK no otorga observabilidad por sí solo.

En próximos artículos profundizaremos a partir de esta base: cómo funciona realmente la propagación de contexto, cómo elegir estrategias de muestreo, cómo estructurar logs y correlacionarlos con trazas, y cómo operar el Collector en producción.

## Lecturas recomendadas

- [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Status (madurez por lenguaje)](https://opentelemetry.io/status/)
- [OpenTelemetry is a CNCF Graduated Project](https://opentelemetry.io/blog/2026/otel-graduates/)
- [CNCF — Página del proyecto OpenTelemetry](https://www.cncf.io/projects/opentelemetry/)
- [Especificación W3C Trace Context](https://www.w3.org/TR/trace-context/)
