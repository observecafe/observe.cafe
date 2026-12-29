---
title: "Qué es eBPF"
date: 2026-12-27T14:30:00+08:00
draft: false
translationKey: ebpf
summary: "eBPF es un motor de ejecución aislado dentro del kernel de Linux que recolecta señales de red, llamadas al sistema, protocolos de aplicación y perfilado continuo sin modificar el código fuente del kernel ni el de las aplicaciones. Este artículo explica sus orígenes y funcionamiento, y se centra en su uso para instrumentación sin código, perfilado continuo, análisis a nivel de kernel y su trabajo conjunto con OpenTelemetry y los wide events."
tags: [ebpf, linux, observability, profiling, instrumentation]
categories: [deep-dive]
---

## En una frase

eBPF (Extended Berkeley Packet Filter) es un mecanismo controlado de ejecución en sandbox dentro del kernel de Linux. Permite cargar dinámicamente pequeños programas guiados por eventos en el kernel para observar —o intervenir en— tráfico de red, llamadas al sistema y ejecución de funciones sin modificar el código fuente del kernel, compilar módulos del kernel ni tocar el código de las aplicaciones.

En el ámbito de la observabilidad, puedes imaginarlo como una capa de sondas integrada en el sistema operativo: en lugar de cablear un SDK en cada proceso para ver peticiones y rendimiento, te sitúas en la frontera del kernel que comparten todos los procesos y obtienes una visión unificada de lo que ocurre en todo el host.

## Por qué existe

Antes de eBPF, observar o extender el kernel de Linux obligaba a elegir entre dos caminos incómodos.

Uno era modificar el código fuente del kernel, esperar la aceptación en upstream y actualizar kernels: un ciclo que se medía en años. El otro era escribir módulos cargables del kernel (LKM). Los módulos son flexibles, pero corren con privilegios completos del kernel: una sola desreferencia de puntero nulo o un bucle infinito puede tumbar el host entero con un kernel panic, y a menudo hay que recompilarlos cada vez que cambia la versión del kernel.

La instrumentación a nivel de aplicación tiene sus propios puntos ciegos. Un clúster en producción suele mezclar servicios en Go, Java, Python, Rust y C++ junto con bases de datos estándar, proxies inversos y binarios de terceros. Integrar SDKs en cada proceso, mantener versiones alineadas y desplegar actualizaciones exige un esfuerzo considerable. En proxies de código cerrado o binarios heredados sin código fuente disponible, la instrumentación en la aplicación ni siquiera es una opción.

El nombre eBPF viene del BPF clásico (cBPF), creado en 1992 para el filtrado de paquetes (el mecanismo detrás de `tcpdump`). A partir de 2014 aproximadamente (Linux 3.18), la comunidad lo amplió hacia una arquitectura de registros y un motor de ejecución de propósito general capaz de engancharse no solo a paquetes de red, sino también a funciones del kernel, tracepoints, eventos de rendimiento y funciones en espacio de usuario. En la última década, eBPF se ha convertido en la base de tres ámbitos cloud-native: redes, seguridad en tiempo de ejecución y observabilidad. Este artículo se centra en su papel en observabilidad.

## Cómo funciona

Desde el bytecode hasta la telemetría, un programa eBPF pasa por cuatro etapas centrales: hooks, el verificador, el compilador JIT y los canales de datos.

```text
Cargador en espacio de usuario (bytecode)
         │
         ▼
  ┌─────────────┐   Comprueba límites de memoria, punteros nulos y terminación
  │ Verificador │───────────────────────────────────▶ Rechazado si no es seguro
  └──────┬──────┘
         │ Aprobado
         ▼
  ┌─────────────┐   Compila a instrucciones nativas del host
  │     JIT     │
  └──────┬──────┘
         ▼
  Enganchado a hooks de kernel/usuario (kprobe / tracepoint / uprobe / perf / socket)
         │
         ▼  Escribe al dispararse un evento
  eBPF Maps / Ring Buffer ──▶ Agente en espacio de usuario ──▶ Backend de métricas / trazas / perfiles
```

- **Hooks**: los programas eBPF no corren en un bucle en segundo plano; responden a eventos. Entre los hooks habituales están la entrada/salida de funciones del kernel (`kprobe`/`kretprobe`), puntos de traza estables del kernel (`tracepoint`), sondas de funciones en espacio de usuario (`uprobe`), sockets y rutas de red (`socket`, `tc`, `XDP`) y eventos de rendimiento por temporizador (`perf_event`).
- **Verificador**: es el requisito previo para que eBPF pueda ejecutarse con seguridad dentro de un kernel en producción. Antes de cargar un programa, el verificador del kernel analiza estáticamente todos los caminos de ejecución para garantizar que no haya accesos a memoria fuera de límites ni registros sin inicializar, y que todo bucle esté acotado y termine. Cualquier cosa insegura se rechaza de plano en lugar de arriesgar un fallo del host.
- **Compilación JIT**: el bytecode que supera la verificación se compila justo a tiempo a instrucciones nativas de la CPU del host, ejecutándose casi a velocidad nativa del kernel.
- **Maps y Ring Buffer**: tras agregar contadores o extraer datos de eventos en espacio de kernel, el programa pasa la información a un agente en espacio de usuario mediante Maps clave-valor o un Ring Buffer. Agregar recuentos e histogramas directamente en el kernel reduce drásticamente el volumen de datos copiados a través de la frontera kernel-usuario.

Los primeros flujos con eBPF exigían tener las cabeceras del kernel instaladas en cada host destino para compilar programas sobre la marcha. Versiones posteriores de Linux añadieron BTF (BPF Type Format) y CO-RE (Compile Once – Run Everywhere), permitiendo que un programa compilado una vez reubique automáticamente los desplazamientos de estructuras del kernel al cargarse, simplificando mucho el despliegue en producción.

## Qué problemas resuelve en observabilidad

La instrumentación en la aplicación te cuenta lo que el propio código informa. Sin embargo, muchos incidentes en producción viven en las costuras fuera del código de la aplicación: pérdida de paquetes en la pila de red del kernel, inanición de CPU causada por un contenedor vecino ruidoso, timeouts intermitentes en resolución DNS, hilos bloqueados en descriptores de archivo o cerrojos, o una pasarela de terceros y un servicio heredado sin instrumentación alguna.

Al situarse en la capa del sistema operativo, eBPF cubre dos huecos concretos:

- **Cubrir procesos sin instrumentar**: mientras los procesos se ejecuten en el mismo host Linux —sin importar el lenguaje, si hay código fuente disponible o si integran un SDK—, cualquier actividad que pase por llamadas al sistema, sockets de red o planificación de CPU puede observarse con un único agente eBPF en ese host.
- **Relacionar la latencia de aplicación con el comportamiento del kernel**: ante un mismo incidente, puedes ver tanto la latencia HTTP en la aplicación como bajar a retransmisiones TCP, esperas en la cola de ejecución del kernel (runqueue), latencia de E/S de disco y pilas de llamadas exactas, conectando las métricas de infraestructura con la latencia de aplicación.

En el uso diario, la observabilidad recurre a eBPF principalmente para tres tareas.

## Instrumentación sin código: señales doradas, análisis de protocolos y trazado base

La mayoría de los equipos conocen la observabilidad con eBPF a través de su enfoque sin código: desplegar un DaemonSet en cada nodo e incorporar automáticamente los servicios en ejecución a la vista de telemetría sin tocar código, añadir parámetros de arranque ni reiniciar procesos.

El mecanismo suele funcionar en tres pasos:

1. Enganchar sondas a la E/S de sockets del kernel (como `tcp_sendmsg` y `tcp_recvmsg`) o a fronteras de llamadas al sistema para capturar flujos de bytes y marcas de tiempo al entrar y salir de cada proceso.
2. Reconocer protocolos de aplicación habituales —HTTP/1.1, HTTP/2, gRPC y los principales protocolos de bases de datos y colas de mensajes— para extraer métodos, rutas, códigos de estado, operaciones SQL y latencias, generando automáticamente métricas RED (Rate, Errors, Duration) y mapas de dependencias entre servicios.
3. Manejar tráfico cifrado HTTPS/TLS. En la capa de sockets del kernel, el tráfico TLS es texto cifrado ilegible como HTTP. Para observarlo, eBPF engancha sondas `uprobe` a las funciones de lectura y escritura en claro de las bibliotecas TLS (como `SSL_write`/`SSL_read` de OpenSSL o los puntos de entrada de `crypto/tls` en Go), capturando cabeceras antes del cifrado y después del descifrado, sin cambiar certificados ni interponer un proxy man-in-the-middle.

En cuanto al trazado distribuido, los agentes eBPF leen cabeceras entrantes W3C `traceparent` y, en modelos de ejecución compatibles, correlacionan o propagan el contexto a las peticiones salientes del mismo hilo o goroutine para ensamblar trazas base entre servicios. Incluso cuando un clúster conserva servicios heredados que nadie quiere tocar, el mapa de servicios deja de ser un agujero negro.

Con todo, este enfoque tiene límites naturales. Ve lo que entra y sale en las fronteras de protocolo, no cómo se ramifica internamente el código, y no puede leer campos de negocio como IDs de pedido, IDs de tenant, canales de pago o feature flags. Bajo pools de hilos asíncronos complejos, planificadores de corrutinas o protocolos binarios propios, la propagación de contexto también puede romperse.

## Perfilado continuo y análisis a nivel de kernel

Las métricas sin código permiten ver primero las peticiones y la latencia de los servicios; cuando toca averiguar por qué algo va lento y en qué función se consume el tiempo, hacen falta el perfilado continuo (continuous profiling) y el análisis a nivel de kernel.

El perfilado tradicional suele implicar entrar por SSH a un host para tomar una muestra puntual o activar un perfilador específico de lenguaje con alta sobrecarga que solo ve la pila en espacio de usuario de un único runtime. Un perfilador continuo basado en eBPF usa temporizadores `perf_event` del kernel para muestrear a una frecuencia fija (por ejemplo, 19 Hz o 99 Hz), registrando en un Map eBPF tanto la pila del kernel como la de espacio de usuario activas en la CPU, agregándolas y exportándolas periódicamente.

Esto aporta tres ventajas prácticas:

- **Recolección en todo el host con pilas multilenguaje**: un solo agente cubre C/C++, Rust y Go junto con pilas de Java, Python y Node.js desenrolladas mediante metadatos de runtime, uniendo funciones de negocio en espacio de usuario, bibliotecas de runtime, llamadas al sistema y funciones del kernel en un único flame graph (gráfico de llamas).
- **Sobrecarga lo bastante baja como para dejarlo siempre activo en producción**: con frecuencias de muestreo controladas y agregación dentro del kernel, el consumo adicional de CPU del host suele mantenerse alrededor del 1%. Cuando ocurre un incidente, no tienes que esperar a que se repita para capturar un perfil: inspeccionas directamente el flame graph de la ventana del incidente.
- **Conexión entre puntos calientes de código y contexto de petición**: especificaciones emergentes de perfilado —incluida la señal Profiles de OpenTelemetry— adjuntan referencias de `trace_id` y `span_id` a las pilas muestreadas. Desde un Span lento puedes bajar directamente a ver si esos cientos de milisegundos se fueron en serialización, expresiones regulares o contención de cerrojos.

Más allá de los flame graphs de CPU, eBPF resulta igualmente útil para diagnosticar latencia a nivel de kernel:

- **Red y pila de protocolos**: seguir retransmisiones TCP, reinicios de conexión (RST), latencia de handshake y latencia de resolución DNS por Pod o proceso para distinguir problemas de red de lentitud del servicio.
- **Planificación y bloqueo**: medir la latencia de runqueue —cuánto espera un hilo listo para ejecutarse hasta obtener tiempo de CPU— para detectar de inmediato cuándo el estrangulamiento de CPU de contenedores (CFS throttling) está inflando la latencia de cola.
- **E/S y llamadas al sistema**: medir distribuciones de latencia para lecturas y escrituras en dispositivos de bloque, bloqueos de archivos y llamadas al sistema concretas para aislar fluctuaciones de disco o pausas por volcado síncrono.

La instrumentación en la aplicación rara vez ve estas señales: el código solo sabe que una llamada `write()` se bloqueó 200ms, no si quedó retenida en un búfer del kernel, una cola de red o contención de CPU del host.

## Cómo reparte el trabajo con OpenTelemetry y los wide events

Como se señaló en [Qué es OpenTelemetry](/es/posts/open-telemetry/), la comunidad de OTel ha integrado eBPF directamente en su ecosistema oficial de recolección a través de dos líneas principales:

- **OpenTelemetry eBPF Instrumentation (OBI)**: captura métricas y Spans base para HTTP, gRPC, bases de datos y mensajería desde fuera del proceso usando eBPF, respetando las convenciones semánticas de OTel y exportando por OTLP hacia un Collector.
- **OpenTelemetry eBPF Profiler**: un agente de perfilado continuo a nivel de host que emite la señal Profiles de OTel, llevando flame graphs de todo el sistema y multilenguaje a la misma canalización de telemetría.

Juntos convierten eBPF de herramienta aislada del kernel en una capa más de recolección dentro de OpenTelemetry, hablando las mismas convenciones semánticas y fluyendo por OTLP hacia el mismo Collector que la telemetría de los SDKs.

Aun así, eBPF no sustituye a los SDKs de aplicación ni a los [wide events](/es/posts/wide-events/). Trabajan en capas distintas y ven hechos complementarios:

| Dimensión | Recolección sin código con eBPF | SDK de aplicación / Wide events |
|---|---|---|
| Integración | Desplegado por host/nodo; sin cambios de código | Añadido como SDK o agente; entregado con el código |
| Cobertura | Todos los procesos del host, pilas políglotas, binarios de terceros, capa del kernel | Servicios propios instrumentados y código de negocio |
| Señales más fuertes | Red/TCP, llamadas al sistema, métricas RED base, perfilado continuo | Trazas distribuidas completas, wide events de alta cardinalidad, métricas de negocio |
| Contexto de negocio | Mínimo (no ve tenant, pedido ni feature flags) | Completo; se puede adjuntar cualquier dimensión de negocio |
| Propagación de contexto | Depende de análisis de protocolos y heurísticas de runtime; frágil en flujos asíncronos complejos | Propagación explícita dentro de la aplicación; alta precisión |
| Mejor encaje | Cerrar puntos ciegos rápidamente, diagnóstico de bajo nivel e infraestructura | Depuración profunda de negocio, medición de SLOs, observabilidad a medida |

El reparto de responsabilidades es sencillo: eBPF completa las señales de bajo nivel y cubre los servicios sin instrumentar, mientras que los SDKs y los wide events registran la semántica de negocio. En producción suelen combinarse ambas capas: los servicios propios centrales emiten wide events estructurados y métricas precisas de [SLO](/es/posts/service-level-objectives/) mediante SDKs de OTel, y al mismo tiempo se despliega una capa eBPF en el clúster para cubrir servicios antiguos sin instrumentar, pasarelas y proxies de bases de datos, manteniendo activos el perfilado continuo y las métricas de red.

## Un ejemplo concreto

Volvamos al servicio de pagos. Supongamos que la ruta de pagos pasa ahora por un proxy de salida compartido en C++, mantenido por el equipo de infraestructura, encargado de TLS mutuo y de mantener el pool de conexiones hacia los canales de pago aguas arriba. Ese proxy se despliega como un binario sin el SDK de OTel del equipo de negocio.

Una tarde, la latencia p95 de la API de pagos salta de 180ms a 600ms, disparando una alerta de burn rate del SLO. El equipo arranca con el flujo de [Qué es la observabilidad](/es/posts/what-is-observability/) y [wide events](/es/posts/wide-events/):

1. Consultar los wide events del servicio de pagos muestra que la latencia adicional está dentro de `downstream.duration.ms` y afecta a varios canales de pago a la vez, no a uno solo.
2. Saltar a las trazas distribuidas muestra el Span saliente del servicio de pagos retenido durante 400ms. Como el proxy de salida no tiene instrumentación con SDK, la traza se corta en una caja negra, mientras que los canales aguas arriba reportan tiempos de respuesta normales.
3. Pasar a la telemetría eBPF a nivel de host revela más de 300ms de latencia entre la entrada de las peticiones al proxy y su salida hacia los canales aguas arriba, sin retransmisiones TCP ni pérdida de paquetes destacables en la red.
4. Abrir el flame graph de perfilado continuo con eBPF en esa misma ventana muestra al proceso del proxy consumiendo gran cantidad de CPU dentro de funciones de handshake TLS de OpenSSL, mientras las métricas de planificación del kernel muestran que el contenedor sufre repetidamente CPU throttling.
5. Correlacionar el flame graph con las métricas de conexiones del proxy deja al descubierto la causa: un error reciente al rotar certificados rompió la reutilización de conexiones keep-alive, forzando un handshake TLS completo en cada petición, saturando la cuota de CPU del contenedor del proxy y frenando a todos los canales detrás de él.

Durante la investigación, los wide events y las trazas acotaron primero el problema al salto del proxy aguas abajo; las métricas de protocolo por eBPF, la latencia de planificación y los flame graphs aportaron los datos que faltaban dentro del proxy y señalaron directamente los handshakes TLS y el estrangulamiento de CPU. Sin tocar el código del proxy ni ir a ciegas, se identificó la causa raíz a la primera.

## Cómo implementarlo

Si vas a introducir observabilidad con eBPF en producción, un despliegue práctico sigue estos pasos:

**1. Verifica primero la línea base del kernel y el entorno.** Las herramientas modernas de eBPF (incluyendo OBI y la mayoría de los recolectores CO-RE) suelen requerir Linux 5.8 o superior con BTF habilitado (confirma que existe `/sys/kernel/btf/vmlinux` en los hosts). Forzarlas sobre kernels antiguos suele acabar en funciones ausentes y parches de compatibilidad frágiles.

**2. Empieza por los servicios en puntos ciegos y el perfilado continuo.** No tengas prisa por retirar los SDKs de aplicación que ya funcionan. Los puntos de entrada con mayor retorno son dar visibilidad básica a pasarelas, servicios heredados y cargas políglotas sin instrumentar, y desplegar perfilado continuo de baja sobrecarga en los hosts.

**3. Reutiliza tu canalización OTel existente.** Elige agentes eBPF que emitan OTLP y sigan las convenciones semánticas de OTel para que los datos fluyan hacia tu Collector actual, enriquecidos con atributos Resource coherentes de clúster, nodo y namespace en lugar de crear un silo separado.

**4. Mantén los privilegios estrictamente acotados.** Cargar programas eBPF requiere privilegios elevados. En Linux 5.8+, prefiere capacidades granulares como `CAP_BPF`, `CAP_PERFMON` y `CAP_NET_ADMIN` antes que conceder contenedores completos con `privileged: true`, y controla la procedencia de imágenes y las aprobaciones de cambios del agente.

**5. Presupuesta la sobrecarga del propio recolector.** Cada ejecución eBPF individual es rápida, pero enganchar sondas en rutas de altísima frecuencia (como cada asignación de memoria o ayudantes calientes del kernel) o enviar eventos crudos sin agregar al espacio de usuario puede consumir mucha CPU del host. Monitoriza continuamente la CPU, la memoria y los contadores de eventos descartados del propio agente.

**6. Fija expectativas claras sobre la observabilidad en dos capas.** Asegúrate de que los equipos comprendan el límite: eBPF resuelve la cobertura base y el diagnóstico de bajo nivel, mientras que las dimensiones de negocio, los códigos de error propios y las definiciones exactas de SLO siguen perteneciendo a la instrumentación de la aplicación.

## Malentendidos comunes

- **"Con eBPF ya no hace falta escribir código de instrumentación."** eBPF destaca en protocolos genéricos, red, recursos y pilas de llamadas, no en semántica de negocio. Saber qué tenant, promoción o regla de enrutamiento provocó fallos en el pago sigue requiriendo wide events y atributos propios en la aplicación.
- **"eBPF tiene coste cero."** Tiene sobrecarga baja, no nula. Cuanto mayor sea la frecuencia de disparo de las sondas y más pesado el análisis de protocolos o desenrollado de pilas en espacio de usuario, más visible será el coste en CPU y memoria. Las rutas de alta frecuencia siguen necesitando agregación en kernel o muestreo.
- **"eBPF ensambla automáticamente trazas completas en todos los microservicios."** Funciona bien para llamadas síncronas HTTP/gRPC, pero a través de pools de hilos, bucles de eventos, colas de mensajes asíncronas o protocolos binarios propios, la observación solo desde el kernel no puede preservar el contexto de extremo a extremo con fiabilidad.
- **"Cualquier máquina Linux ejecuta herramientas modernas de eBPF sin más."** Las capacidades de eBPF dependen mucho de la versión del kernel y la configuración de la distribución (BTF, Ring Buffer, helpers específicos). Si tu flota aún usa kernels 4.x, valida la compatibilidad antes de desplegar.
- **"eBPF es un producto de monitorización o una herramienta concreta."** eBPF es una capacidad fundamental integrada en el kernel de Linux, no un software único. Sobre ella se construye un amplio ecosistema de herramientas de red, seguridad y observabilidad, incluidos recolectores oficiales de OpenTelemetry.
- **"Ejecutar código dentro del kernel tiene que ser peligroso."** En comparación con los módulos tradicionales del kernel, los programas eBPF pasan estrictas comprobaciones estáticas en el verificador, lo que ofrece un límite de seguridad mucho más sólido. Aun así, pueden inspeccionar datos de distintos procesos en el host, por lo que acotar capacidades y controlar la cadena de suministro sigue siendo imprescindible.

## En resumen

eBPF permite observar desde el kernel la pila de red, las llamadas al sistema, los protocolos de aplicación y los flame graphs multilenguaje sin modificar el código fuente del kernel ni el de las aplicaciones. En observabilidad no sustituye a los SDKs ni a los wide events: resulta más útil para cubrir puntos ciegos en entornos políglotas y componentes de caja negra, mantener un perfilado de baja sobrecarga siempre activo en producción y seguir una latencia de aplicación hasta el detalle del kernel. Dejar la cobertura de bajo nivel a eBPF y los campos de negocio a la instrumentación de aplicación, enviando ambos flujos por OpenTelemetry a la misma canalización, completa el recorrido de diagnóstico.

## Lecturas recomendadas

- [eBPF.io — What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [Documentación del kernel de Linux — BPF Documentation](https://docs.kernel.org/bpf/)
- [OpenTelemetry — eBPF Instrumentation (OBI)](https://opentelemetry.io/docs/zero-code/obi/)
- [OpenTelemetry eBPF Profiler (GitHub)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- Brendan Gregg, *BPF Performance Tools: Linux System and Application Observability*
