---
title: "Por qué las nuevas bases de datos analíticas eligen S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "Cada vez más bases de datos analíticas, motores de series temporales y backends de observabilidad convergen en el almacenamiento de objetos (protocolo S3) junto con Apache Parquet. Este artículo analiza por qué el almacenamiento acoplado sufre a gran escala, qué aporta cada pieza, cómo funciona un motor orientado a almacenamiento de objetos y cuáles son sus límites reales."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## En una frase

Las nuevas bases de datos analíticas, los motores de series temporales y los backends de logs, trazas y eventos amplios eligen almacenamiento de objetos (protocolo S3) combinado con Apache Parquet por una razón directa: delegan las dos partes más costosas y difíciles de mantener de una base de datos —la persistencia duradera y el formato de archivo en disco— a estándares de facto, y concentran el motor en el búfer de escritura, los índices, la caché y la ejecución de consultas.

No se trata solo de ahorrar en almacenamiento, sino de un cambio de centro de gravedad arquitectónico: los datos viven de forma nativa en un almacenamiento de objetos barato y elástico, los nodos de cómputo pasan a ser ejecutores sin estado que escalan bajo demanda y los archivos dejan de quedar encerrados dentro de un único motor.

## Por qué el almacenamiento tradicional se queda corto

Durante años, construir una base de datos distribuida analítica o de observabilidad implicaba diseñar una capa de almacenamiento propia: acoplar SSD locales o volúmenes de bloques a cada nodo, implementar particionado, replicación y recuperación ante fallos, y definir un formato binario propietario.

Ese enfoque funciona bien con volúmenes modestos, pero al pasar a terabytes o petabytes aparecen pronto tres fricciones:

- **Cómputo y almacenamiento acoplados disparan la factura**. Ampliar la retención de 7 a 90 días rara vez consiste solo en añadir discos; suele obligar a sumar nodos completos con CPU y memoria para custodiar datos fríos que casi nadie consulta.
- **La carga operativa no baja**. Cada nodo caído exige reconstruir réplicas, cada escalado mueve terabytes de particiones y la replicación entre zonas de disponibilidad consume ancho de banda y añade riesgo de split-brain. Gran parte del esfuerzo del equipo se va en mantener los bytes a salvo en disco en lugar de acelerar las consultas.
- **Datos atrapados en formatos propietarios**. Una vez escritos en los archivos internos de un motor, otras herramientas de análisis, procesos por lotes o scripts de auditoría no pueden leerlos directamente, lo que obliga a mantener tuberías de exportación y copias duplicadas.

En observabilidad esta tensión es aún más aguda. Los logs, las trazas distribuidas y los [eventos amplios](/es/posts/wide-events/) llegan a un ritmo enorme y con decenas o cientos de campos por registro. Más del 95 % puede no abrirse jamás tras la ingesta, pero cuando ocurre un incidente o se revisa un [SLO](/es/posts/service-level-objectives/) mensual, el equipo necesita consultar cualquier combinación de dimensiones de alta cardinalidad en segundos. Sostener todo ese historial sobre clústeres caros de disco local resulta difícil de costear.

## Por qué S3 (almacenamiento de objetos)

El almacenamiento de objetos no se elige porque sea rápido. Al contrario: la latencia por solicitud ronda decenas de milisegundos, no permite modificar archivos in situ y no ofrece semántica POSIX. Gana por tres propiedades de ingeniería mucho más profundas.

**1. Un orden de magnitud más barato y durable por defecto.** Se paga solo por los bytes almacenados, sin aprovisionar discos por adelantado para el pico de carga, a una fracción del coste mensual por GB del almacenamiento en bloques en la nube. La codificación de borrado entre zonas, las réplicas y la sustitución de hardware quedan bajo la capa inferior, liberando a la base de datos de mantener su propia lógica compleja de replicación y rebalanceo.

**2. Separación real entre almacenamiento y cómputo.** Cuando la única fuente de verdad reside en el almacenamiento de objetos, los nodos de cómputo dejan de arrastrar terabytes de estado. En picos de consulta se pueden levantar en segundos nodos sin estado para escanear en paralelo y reducirlos al mínimo cuando baja el tráfico; si un nodo cae, se sustituye sin esperar horas de reconstrucción de réplicas.

**3. Alto rendimiento agregado sobre un protocolo universal.** Muchos descartan el almacenamiento de objetos por "lento" al confundir latencia con rendimiento (throughput). Las redes cloud actuales alcanzan decenas o más de 100 Gbps; el artículo de VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* demostró que, mediante lecturas concurrentes y rangos grandes, consultar directamente sobre almacenamiento de objetos se acerca al rendimiento de almacenes de datos con caché SSD local. Además, la API S3 es ya un estándar de facto presente en nubes públicas, privadas y centros de datos propios: programar contra `PUT`, `GET` y `Range GET` permite desplegar en casi cualquier entorno.

## Por qué Parquet (formato columnar)

Con S3 solo no basta. Volcar JSON crudo o logs de texto directamente en almacenamiento de objetos abarata el espacio, pero cada consulta obliga a descargar archivos completos y parsearlos línea por línea, saturando red y CPU.

Apache Parquet resuelve la otra mitad: cómo leer lo mínimo posible y escanear rápido sobre un almacenamiento de latencia alta. Su estructura interna se organiza así:

```text
+-------------------------------------------------------+
| Magic Number ("PAR1")                                 |
+-------------------------------------------------------+
| Row Group 1                                           |
|   ├── Column A Chunk (Page 1, Page 2, ...)            |
|   ├── Column B Chunk (Page 1, Page 2, ...)            |
|   └── Column C Chunk (Page 1, Page 2, ...)            |
+-------------------------------------------------------+
| Row Group 2                                           |
|   ├── Column A Chunk ...                              |
|   └── ...                                             |
+-------------------------------------------------------+
| Footer Metadata                                       |
|   ├── Definición del esquema                          |
|   ├── Desplazamientos en bytes por Row Group / Chunk  |
|   └── Estadísticas (Min / Max / Nulos) + Bloom Filter |
+-------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")       |
+-------------------------------------------------------+
```

Cuatro propiedades de este diseño encajan a la perfección con el almacenamiento de objetos:

- **Poda de columnas junto con HTTP `Range GET`**. Muchas consultas solo necesitan tres o cuatro campos de ochenta (como marca temporal, código de estado, canal y latencia). El motor lee el Footer al final del archivo, obtiene el desplazamiento exacto de esas columnas y solicita solo esos rangos de bytes mediante `Range GET`, sin mover el resto por la red. Para [eventos amplios](/es/posts/wide-events/) con decenas de atributos resulta ideal.
- **Alta compresión que reduce almacenamiento y ancho de banda**. Dentro de una misma columna los valores comparten tipo y suelen repetirse, lo que dispara la eficacia de la codificación por diccionario, RLE (run-length encoding) y delta, antes incluso de aplicar Zstd o Snappy. Los eventos estructurados en Parquet suelen ocupar alrededor de una décima parte que el JSON original, reduciendo a la vez la factura de almacenamiento y el tráfico de lectura.
- **Estadísticas integradas para poda de bloques (predicate pushdown)**. El Footer y el Page Index guardan mínimo, máximo y conteo de nulos de cada Row Group y Page, además de filtros de Bloom opcionales. Al filtrar por ventana temporal, código de estado o servicio, leer el Footer basta para descartar la gran mayoría de los bloques sin descargar sus datos.
- **Estándar abierto y ejecución vectorizada**. El diseño columnar encaja de forma natural con formatos columnares en memoria (como Apache Arrow) e instrucciones SIMD del procesador, permitiendo agregar lotes directamente sin convertir fila por fila en objetos. Al ser abierto, los mismos archivos sirven tanto al motor de consultas en tiempo real como a trabajos por lotes o scripts, sin quedar atados a una sola herramienta.

## Cómo encajan ambas piezas: la arquitectura "object-storage-first"

S3 aporta persistencia barata para objetos grandes inmutables y Parquet un diseño columnar eficiente, pero ninguno resuelve por sí solo la escritura en tiempo real, la proliferación de archivos pequeños, la consistencia transaccional ni la latencia en consultas calientes. Las arquitecturas modernas orientadas a almacenamiento de objetos (también llamadas zero-disk) suelen añadir cuatro capas encima:

```text
Flujo de escritura (OTLP / SQL / Batch)
        │
        ▼
  Nodos de ingesta (búfer en memoria + WAL en disco/objetos para durabilidad)
        │  Agrupar, ordenar, codificar en columnas y subir con PUT periódico
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │            Almacenamiento de objetos (API S3)            │
  │    Archivos Parquet inmutables + Manifiesto (Manifest)   │
  └───────────────┬──────────────────────────────────┬───────┘
                  │ Compactación en segundo plano    │ Range GET (por columna/bloque)
                  ▼                                  ▼
     Fusionar archivos pequeños / purgar    Nodos sin estado (+ caché NVMe/RAM local)
```

1. **Búfer de escritura y WAL**: Los registros nuevos no se suben uno a uno a S3. Los nodos de ingesta acumulan lotes en memoria por tiempo o partición y los registran en un WAL (cada vez más también volcado en pequeños lotes a almacenamiento de objetos de baja latencia o una capa ligera de logs) para no perder datos. Al alcanzar un umbral de tamaño o tiempo, el lote se codifica en Parquet y se escribe con un único `PUT`.
2. **Compactación en segundo plano (Compaction)**: Los volcados frecuentes generan muchos archivos Parquet pequeños que degradan las lecturas y encarecen las llamadas API. Tareas sin estado en segundo plano fusionan esos archivos en bloques ordenados de decenas o cientos de megabytes, reordenando por tiempo y dimensiones frecuentes para mejorar el filtrado Min/Max y eliminando datos caducados.
3. **Manifiesto de metadatos y capa transaccional**: Como el almacenamiento de objetos carece de transacciones nativas entre múltiples archivos, la base de datos mantiene un manifiesto ligero —o adopta un formato de tabla abierto como Apache Iceberg— que registra qué archivos Parquet pertenecen a cada instantánea y qué rangos cubren. Al completar una escritura se actualiza el manifiesto de forma atómica y los lectores siempre ven una instantánea coherente.
4. **El disco local pasa a ser pura caché**: Los nodos de consulta siguen usando NVMe y RAM locales para cachear bloques calientes y Footers, pero el disco local deja de ser la única copia de los datos. Un acierto en caché responde en menos de un segundo; si una máquina se reinicia o se reemplaza, simplemente vuelve a cargar desde S3 sin tareas pesadas de recuperación.

Comparado con el enfoque clásico, el contraste es claro:

| Dimensión | Almacenamiento local / bloques tradicional | Arquitectura desacoplada S3 + Parquet |
|---|---|---|
| Cómputo y almacenamiento | Acoplados; ampliar espacio suele exigir más cómputo | Desacoplados; el cómputo escala según las consultas |
| Durabilidad y réplicas | Gestionadas por la base de datos (sharding, réplicas, failover) | Delegadas a la capa de almacenamiento de objetos |
| Coste de retención larga | Alto; suele forzar clúster caliente + archivo frío no consultable | Bajo; meses o años permanecen consultables en una sola capa |
| Formato y ecosistema | Archivos propietarios ligados a un motor | Formato columnar abierto legible desde varios motores |
| Retos principales | Escalado lento y rebalanceo pesado ante fallos | Archivos pequeños, visibilidad de escritura, índices puntuales y coste API |

## Visto desde la observabilidad: un ejemplo concreto

Volvamos al servicio de pagos de los artículos anteriores.

Cada día, la ruta de pagos genera varios terabytes de [eventos amplios](/es/posts/wide-events/) y Spans a través de [OpenTelemetry](/es/posts/open-telemetry/). Los paneles habituales de guardia miran sobre todo los últimos 15 minutos, pero ante un fallo sutil o una revisión trimestral el equipo necesita revisar incidencias de hace 25 días filtrando por `tenant.id`, `service.version` y `payment.channel` concretos —justo el análisis ad hoc en cualquier dimensión descrito en [Qué es la observabilidad](/es/posts/what-is-observability/).

En un clúster clásico con SSD locales, el presupuesto suele limitar la retención caliente a 7 días; el resto se descarta o se comprime en archivos fríos, y consultar datos de hace 25 días exige esperar media hora o varias horas para rehidratarlos.

Con un backend basado en S3 + Parquet el flujo se simplifica:

1. Los Collectors envían eventos amplios y Spans a la capa de ingesta, que agrupa y ordena por `service.name` y marca temporal y vuelca archivos Parquet cada pocas decenas de segundos ocupando cerca de una décima parte del JSON original; la compactación en segundo plano los agrupa en bloques de cientos de megabytes.
2. Las consultas cotidianas de la última hora o dos aciertan en la caché local de RAM y NVMe de los nodos de consulta, con una respuesta prácticamente indistinguible de un clúster de disco local.
3. Cuando toca investigar errores 502 de la versión `2.4.1` en un canal concreto de hace 25 días, el motor consulta el manifiesto para localizar los Parquet de ese día, lee los Footers para descartar Row Groups sin 502 ni versión `2.4.1` y lanza `Range GET` en paralelo trayendo solo cuatro columnas (`timestamp`, `tenant.id`, `downstream.duration.ms` y `error.type`), devolviendo el resultado en segundos.
4. Consultar datos de hace 5 minutos o de hace 60 días pasa por la misma interfaz y el mismo conjunto de datos, sin migraciones entre capas ni descongelados manuales.

## No es una bala de plata: costes y límites reales

Esta combinación se ha popularizado rápido, pero tiene límites concretos que conviene tener claros antes de adoptarla:

- **No encaja con actualizaciones frecuentes por fila ni OLTP de milisegundos**. El almacenamiento de objetos es inmutable y Parquet es un formato columnar por lotes. Si la carga realiza decenas de miles de actualizaciones puntuales por segundo con transacciones estrictas, una base OLTP orientada a filas sigue siendo insustituible. Actualizar filas sueltas sobre Parquet acumula archivos de borrado (delete files) y dispara rápidamente la amplificación de lectura y el coste de compactación.
- **Trampa de archivos pequeños y costes por solicitud API**. Volcar lotes demasiado pequeños —o particionar en exceso por decenas de miles de inquilinos a la vez— llena el almacenamiento de objetos de archivos de pocos kilobytes. El rendimiento de escaneo se desploma y los cargos por `PUT`, `GET` y `LIST` pueden superar al coste del espacio almacenado.
- **Latencia de visibilidad y cola de latencia**. Agrupar en lotes introduce un retardo de varios segundos hasta que el dato llega a Parquet. Ofrecer visibilidad casi en tiempo real exige fusionar en cada consulta los búferes no volcados (memoria/WAL) con los Parquet históricos en S3, aumentando la complejidad. Además, el almacenamiento de objetos presenta picos ocasionales de cientos de milisegundos que requieren caché local, precarga o solicitudes redundantes (hedged requests).
- **Las búsquedas puntuales de alta cardinalidad necesitan índices extra**. Las estadísticas Min/Max funcionan muy bien en campos ordenados como marcas temporales, pero fallan casi por completo en valores aleatorios como `trace_id`, `order.id` o `user.id`, donde el rango de casi cualquier Row Group cubre el ID buscado. Resolver búsquedas puntuales en milisegundos sigue exigiendo claves de ordenación adecuadas, filtros de Bloom o índices invertidos secundarios.
- **Tráfico entre regiones y costes de salida**. El almacenamiento de objetos es barato mientras el cómputo corre en la misma región; leer grandes volúmenes cruzando regiones puede convertir la transferencia de red en la mayor partida de la factura.

## Criterios prácticos para elegir y desplegar

Al evaluar bases de datos o backends de observabilidad basados en S3 + Parquet, cuatro comprobaciones ayudan a separar arquitectura sólida de marketing:

**1. Revisa primero tu patrón de lectura y escritura.** Ingesta mayoritariamente por adición (append-only) con escaneos y agregaciones por tiempo o dimensiones —logs, trazas, métricas, eventos amplios, analítica de eventos, almacenes de datos— es el terreno natural de este diseño; las actualizaciones concurrentes in situ no lo son.

**2. Evalúa retención y proporción caliente/frío.** Si solo conservas 3 días de datos muy calientes siempre en RAM, el ahorro del almacenamiento de objetos será modesto. Si necesitas 30 días, 90 días o años consultables bajo demanda, desacoplar almacenamiento y cómputo marca una gran diferencia.

**3. Prueba caché, visibilidad reciente y aislamiento de la compactación.** No te quedes solo en pruebas de escaneo frío. Comprueba si un registro escrito hace 2 segundos ya es consultable, si la tasa de aciertos de caché aguanta paneles concurrentes y si la compactación en segundo plano compite por CPU y ancho de banda con las consultas en vivo.

**4. Comprueba si la apertura es real.** Dos sistemas pueden usar S3 + Parquet y comportarse de forma opuesta: uno sigue un formato de tabla abierto como Iceberg con archivos legibles por otros motores; otro usa S3 solo como disco bruto bajo metadatos, índices y cifrado propietarios. Si evitar el bloqueo de proveedor importa en tu proyecto, verifícalo desde el principio.

## Malentendidos comunes

- **"S3 tiene decenas de milisegundos de latencia, así que consultar siempre será lento."** Latencia y rendimiento son cosas distintas. Un `GET` aislado es más lento que un NVMe local, pero combinar poda con Footer, `Range GET` por columna, descargas paralelas y caché local ofrece habitualmente respuestas analíticas en menos de un segundo o unos pocos segundos.
- **"Guardar JSON en S3 ya es barato, ¿para qué complicarse con Parquet?"** El JSON reduce el precio por GB pero traslada el coste y la espera a cada consulta: sin poda de columnas, con baja compresión y sin estadísticas por bloque, cada lectura descarga y parsea todo el texto. Parquet es lo que hace que almacenar barato siga siendo consultable.
- **"S3 + Parquet reemplazará a todas las bases de datos."** Está transformando las bases analíticas, los motores de series temporales y los backends de observabilidad, pero no sustituye a las bases OLTP transaccionales. Sus patrones de acceso son distintos y seguirán conviviendo.
- **"El almacenamiento de objetos siempre sale más barato que el disco local."** Solo si los tamaños de archivo son sanos, la caché evita reescaneos repetitivos y cómputo y almacenamiento comparten región. Archivos diminutos descontrolados o paneles sin caché escaneando S3 cada minuto pueden costar más en API y cómputo que los discos locales.
- **"Usar Parquet elimina automáticamente el bloqueo de proveedor."** El formato abierto de archivo es solo la base. Si los protocolos de ingesta, el catálogo de metadatos, los índices secundarios y el lenguaje de consulta son propietarios, migrar sigue costando esfuerzo; el bloqueo se reduce de verdad combinando formato abierto, tabla abierta y protocolos estándar de ingesta (como OTLP en observabilidad).

## Resumen

Las nuevas bases de datos analíticas convergen en S3 + Parquet no por moda, sino como una división natural del trabajo sobre infraestructura cloud madura: el almacenamiento de objetos convierte la persistencia barata, elástica y durable en un servicio base, y Parquet convierte la poda de columnas, la alta compresión, las estadísticas por bloque y la interoperabilidad abierta en un estándar de archivo. Apoyarse en ambos permite a los motores soltar la carga más pesada del almacenamiento distribuido, convertir el cómputo en una capa elástica sin estado y mantener decenas de terabytes de eventos amplios y trazas consultables a un coste razonable. Sus límites siguen ahí —control de archivos pequeños, visibilidad en tiempo casi real, índices para búsquedas puntuales de alta cardinalidad y la frontera con OLTP— y es justo donde se demuestra la solidez de cada motor.

## Lecturas recomendadas

- [Documentación oficial de Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentación oficial de Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentación oficial de Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
