---
title: "Qué es la observabilidad"
date: 2026-12-20T10:00:00+08:00
draft: false
translationKey: what-is-observability
summary: "La observabilidad proviene de la teoría de control; en sistemas distribuidos significa responder preguntas imprevistas a partir de las señales que ya recoges. Este artículo repasa su definición, en qué se diferencia de la monitorización y qué aportan las métricas, los logs y las trazas."
tags: [observability, basics, concept]
categories: [deep-dive]
---

## En una frase

La observabilidad es lo que te permite averiguar qué ocurre dentro de un sistema a partir de las señales que emite.

## De dónde viene el término

La observabilidad no es una palabra inventada por la industria del software. En 1960, el matemático Rudolf E. Kalman la introdujo en la teoría de control para describir hasta qué punto puede inferirse el estado interno de un sistema a partir de las mediciones de sus salidas externas.

Piensa en un avión. La altitud, la posición del acelerador y la actitud son estados internos; las lecturas de los instrumentos son salidas externas. Si los instrumentos permiten deducir si el avión está cerca de entrar en pérdida, el sistema es observable. Si un estado no tiene lectura alguna, el piloto está adivinando.

La idea nació para sistemas físicos como aeronaves y circuitos. Pasó al software porque los sistemas distribuidos cambiaron las reglas: una petición atraviesa la pasarela, autenticación, servicios de negocio, caché, base de datos y colas; las instancias aparecen y desaparecen y la topología cambia; los fallos suelen surgir de una combinación que nadie había visto antes. No puedes asomarte al interior, así que lees las señales que salen de él. Esa es la definición de la teoría de control aplicada al software.

## La definición en Observability Engineering

*Observability Engineering: Achieving Production Excellence* (Charity Majors, Liz Fong-Jones, George Crabtree, Shahrokh Moshiri) abre con una definición rigurosa:

> La observabilidad en sistemas de software es la medida de cuán bien puedes entender y explicar cualquier estado al que llegue tu sistema, por nuevo o extraño que sea. Debes poder depurar ese estado de forma comparativa a través de todas las dimensiones de los datos de estado del sistema y sus combinaciones, mediante una investigación iterativa ad hoc, sin tener que definir ni prever esas necesidades de depuración de antemano. Si puedes entender cualquier estado nuevo o extraño sin desplegar código nuevo, tienes observabilidad.

Resumido en tres puntos:

- El problema no estaba previsto; no quedas limitado a las preguntas que se te ocurrieron de antemano.
- Los datos conservan suficiente contexto y etiquetas —usuario, versión, región, instancia, tipo de error— para segmentar por cualquier combinación.
- La investigación es iterativa: partes de la tendencia, acotas el grupo anómalo, bajas hasta la petición concreta y finalmente precisas el detalle en los logs.

Un matiz fácil de pasar por alto: la observabilidad es una propiedad del sistema, no un producto que se compra. Tener una plataforma no hace observable al sistema; lo que importa es si los datos pueden combinarse libremente y si el equipo sabe cómo investigar con ellos.

## Monitorización frente a observabilidad

Ambos conceptos suelen mezclarse, pero son capas complementarias, no rivales.

La monitorización vigila reglas definidas de antemano: tasa de éxito, uso de disco, alertas cuando se cruza un umbral. Responde a "¿está sano el sistema?" y cubre aquello que ya decidiste vigilar. La observabilidad se enfrenta a lo que todavía no has visto, trabajando desde las señales hasta encontrar la causa: responde a "¿por qué se comportó así?".

Un panel enciende una luz roja cuando salta un indicador; la observabilidad es un kit de desmontaje que sigue permitiéndote reconstruir lo ocurrido incluso cuando el problema no tiene ningún indicador asociado.

Los equipos maduros usan la monitorización para proteger primero el terreno conocido y la observabilidad para investigar fallos desconocidos. Reutilizan las mismas señales y herramientas; la diferencia está en la forma de analizar y en el rango de problemas que cubren.

## Las tres señales

Los llamados "tres pilares" son los tres tipos básicos de señal:

- **Métricas** — valores numéricos a lo largo del tiempo: tasa de peticiones, tasa de éxito, latencia, uso de CPU. Son ideales para tendencias, alertas y paneles, pero tienen granularidad gruesa y poco contexto.
- **Logs** — registros de eventos discretos: qué se hizo, a quién, con qué resultado y cuándo. Sirven para reconstruir el detalle, pero un log por sí solo no te muestra en qué punto del recorrido se encontraba la petición.
- **Trazas** — el recorrido completo de una petición a través de los servicios, compuesto por spans. Sirven para localizar en qué salto se atascó o qué servicio es el cuello de botella.

En la práctica se encadenan: las métricas acotan el grupo anómalo, las trazas señalan el servicio que falla y los logs despliegan el error concreto. Los eventos, el perfilado y los volcados de memoria actúan como señales complementarias.

Los tres pilares son tipos de datos, no la observabilidad en sí. Recoger los tres apenas marca el punto de partida; el contexto que se conserva y la capacidad de segmentar libremente son lo que determina el nivel real.

## Un ejemplo concreto

Una tarde, los fallos en el proceso de pago empiezan a subir sin que salte ninguna alerta en los paneles: la tasa global de éxito sigue dentro del umbral y solo una parte de los usuarios se ve afectada.

No existe una vista preparada para esto, así que trabajas desde las señales: segmentas la tasa de fallos por versión, región y canal de pago hasta descubrir que se concentra en la nueva versión y en un único canal; tomas unas cuantas peticiones representativas para ver dónde se detiene el recorrido; y luego lees los logs para distinguir si se trata de un timeout de un servicio aguas abajo o de una condición límite introducida en este despliegue.

No había ningún panel preconstruido ni fue necesario añadir nueva instrumentación: los datos existentes bastaron para investigar. Por el contrario, si falta una etiqueta en una dimensión y te ves obligado a añadir instrumentación y volver a desplegar para obtener la respuesta, ahí hay una brecha en tu observabilidad actual.

## Malentendidos comunes

- Comprar herramientas no compra observabilidad. El contexto retenido, el diseño de dimensiones y el método de investigación son lo que la decide.
- La observabilidad no sustituye a las pruebas ni al diseño de arquitectura. Te ayuda a entender el comportamiento en producción, pero no corrige contratos ausentes ni dependencias frágiles.
- La calidad de los datos fija la profundidad: el muestreo, la cardinalidad de etiquetas, la estructuración y la propagación de contexto limitan hasta dónde puedes profundizar.
- Establece primero una base de monitorización antes de explorar. Si las métricas y las alertas no cubren lo mínimo, el equipo vivirá apagando incendios sin margen para investigaciones profundas.

## En resumen

La observabilidad proviene de la teoría de control: inferir el estado interno a partir de las salidas externas. En software distribuido, significa diagnosticar problemas imprevistos a partir de señales de alta cardinalidad y muchas dimensiones. La monitorización cubre los problemas conocidos y la observabilidad investiga fallos que no se habían visto antes; ambas se complementan. Las métricas, los logs y las trazas son la base; lo importante es poder segmentar por cualquier dimensión.

En próximos artículos veremos diseño de métricas, logging estructurado, trazas y propagación de contexto, instrumentación con OpenTelemetry, y SLOs y alertas.

## Lecturas recomendadas

- [Honeycomb — How Observability Differs from Traditional Monitoring](https://www.honeycomb.io/blog/observability-differs-traditional-monitoring)
