---
title: "Por qué las nuevas bases de datos analíticas eligen S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "Muchas bases de datos analíticas, motores de series temporales y backends de observabilidad recientes se apoyan en almacenamiento de objetos (protocolo S3) y Apache Parquet. Este artículo explica los tres cuellos de botella del almacenamiento propio, qué aporta cada pieza, cómo suele organizarse un motor orientado a almacenamiento de objetos y dónde están sus límites en latencia, archivos pequeños y búsquedas puntuales."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## En una frase

Muchas bases de datos analíticas recientes, motores de series temporales y backends de logs, trazas y eventos amplios usan almacenamiento de objetos (protocolo S3) junto con Apache Parquet como base. El motivo es directo: las dos partes más caras y difíciles de mantener de una base de datos —el almacenamiento duradero y el formato de archivo en disco— ya cuentan con estándares generales maduros. Apoyarse en ellos permite dedicar el trabajo de ingeniería al búfer de escritura, los índices, la caché y el motor de consultas.

El resultado es que los datos se guardan directamente en un almacenamiento de objetos económico y elástico, los nodos de cómputo pasan a ser una capa de ejecución sin estado y los propios archivos dejan de quedar atados a una sola base de datos.

## Por qué el almacenamiento propio se vuelve cada vez más pesado

Cuando antes se construía una base de datos distribuida analítica o de observabilidad, lo habitual era gestionar la capa de almacenamiento por cuenta propia: adjuntar SSD locales o volúmenes de bloques en la nube a cada nodo, programar el particionado, la replicación y la recuperación ante fallos, y definir un formato de archivo binario privado.

Con poco volumen de datos este planteamiento funciona sin problemas, pero al llegar a terabytes o petabytes tres problemas se vuelven cada vez más evidentes:

- **Almacenamiento y cómputo acoplados hacen subir el coste junto con los datos fríos**. Ampliar la retención de 7 a 90 días rara vez consiste solo en añadir discos; suele implicar escalar grupos enteros de nodos con CPU y memoria, de modo que buena parte del cómputo queda dedicada a sostener datos históricos que casi nunca se consultan.
- **Carga operativa elevada**. Cuando cae un nodo hay que reconstruir réplicas; al escalar hay que mover varios TB de particiones; la replicación entre zonas de disponibilidad consume ancho de banda y añade riesgo de split-brain. A menudo el equipo dedica más esfuerzo a mantener los datos a salvo en disco que a mejorar las consultas.
- **Datos encerrados en formatos privados**. Una vez escritos en los archivos internos de un motor, otras herramientas de análisis, procesos por lotes o scripts de auditoría no pueden leerlos, así que toca montar tuberías de exportación y mantener una segunda copia.

En observabilidad este problema se nota todavía más. Los logs, las trazas distribuidas y los [eventos amplios](/es/posts/wide-events/) se escriben en grandes volúmenes, con decenas o cientos de campos por registro. La mayoría no vuelve a abrirse después de escribirse, pero ante un incidente o una revisión mensual de [SLO](/es/posts/service-level-objectives/) hace falta escanear en pocos segundos por cualquier dimensión de alta cardinalidad. Conservar decenas de días de historial únicamente sobre clústeres de disco local vuelve difícil contener la factura.

## Por qué S3 (almacenamiento de objetos)

No se elige almacenamiento de objetos porque sea rápido. Al contrario: la latencia de una sola solicitud ronda decenas de milisegundos, no permite modificar archivos in situ y carece de semántica POSIX. Se elige por tres cosas más básicas:

**1. Económico y duradero de serie.** Se paga por el volumen real almacenado, sin comprar discos vacíos por adelantado para absorber picos, y el coste mensual por GB suele ser entre una fracción y una décima parte del almacenamiento en bloques en la nube. La codificación de borrado entre zonas, las réplicas y la sustitución de discos averiados quedan a cargo de la capa inferior, ahorrando a la base de datos la lógica más compleja de replicación distribuida y rebalanceo.

**2. Cómputo realmente sin estado.** Mientras la única fuente de verdad esté en el almacenamiento de objetos, los nodos de cómputo no cargan con varios TB de estado. En picos de consulta se pueden levantar rápidamente varios nodos para escanear en paralelo y reducirlos al mínimo cuando baja la carga; si una máquina falla, se reemplaza por otra sin esperar horas a reconstruir réplicas.

**3. Rendimiento suficiente sobre una interfaz común.** Decir que el almacenamiento de objetos es "lento" suele mezclar la latencia de una sola solicitud con el rendimiento agregado. Las redes en la nube actuales ofrecen decenas o cientos de Gbps; el artículo de VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* verificó que, leyendo en paralelo y con bloques grandes por rango, los motores analíticos que consultan directamente sobre almacenamiento de objetos ya se acercan al rendimiento de los almacenes con caché SSD local. Además, la API S3 funciona como interfaz común con implementaciones compatibles en nubes públicas, privadas y centros de datos propios: programar sobre `PUT`, `GET` y `Range GET` permite ejecutar en distintos entornos.

## Por qué Parquet

El almacenamiento de objetos por sí solo no basta. Si se vuelcan JSON crudos o logs de texto directamente en S3, guardar resulta barato, pero cada consulta obliga a descargar lotes enteros de archivos y parsearlos línea por línea, saturando red y CPU.

Apache Parquet resuelve cómo leer lo menos posible sobre un almacenamiento de latencia alta y procesar rápido lo que se descarga. A grandes rasgos, un archivo Parquet tiene esta estructura:

```text
+----------------------------------------------------------+
| Magic Number ("PAR1")                                    |
+----------------------------------------------------------+
| Row Group 1                                              |
|   ├── Column A Chunk (Page 1, Page 2, ...)               |
|   ├── Column B Chunk (Page 1, Page 2, ...)               |
|   └── Column C Chunk (Page 1, Page 2, ...)               |
+----------------------------------------------------------+
| Row Group 2                                              |
|   ├── Column A Chunk ...                                 |
|   └── ...                                                |
+----------------------------------------------------------+
| Footer Metadata                                          |
|   ├── Definición del esquema                             |
|   ├── Desplazamientos en bytes por Row Group / Chunk     |
|   └── Estadísticas (Min / Max / Nulos) + Bloom Filter    |
+----------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")          |
+----------------------------------------------------------+
```

Este diseño aporta cuatro ventajas directas sobre almacenamiento de objetos:

- **Poda de columnas con HTTP `Range GET`**. Las consultas analíticas suelen usar solo tres o cuatro campos de ochenta (por ejemplo, tiempo, código de estado, canal y duración). El motor lee primero el Footer al final del archivo para obtener los desplazamientos en bytes de esas columnas y luego descarga únicamente esos rangos con `Range GET`; el resto de columnas ni siquiera viaja por la red. En [eventos amplios](/es/posts/wide-events/) con muchos campos el ahorro de tráfico es notable.
- **Alta compresión que reduce almacenamiento y lecturas**. Los datos de una misma columna comparten tipo y repiten valores cercanos; combinar codificación por diccionario (Dictionary), por longitud de carrera (RLE) y delta con Zstd o Snappy suele comprimir eventos estructurados a alrededor de una décima parte del JSON original.
- **Estadísticas para saltar bloques (Predicate Pushdown)**. El Footer y el Page Index almacenan el mínimo, el máximo y el conteo de nulos de cada Row Group y Page, y pueden incluir un Bloom Filter. Al filtrar por rango temporal, código de estado o nombre de servicio, basta con leer el Footer para descartar la mayor parte de los bloques que no coinciden.
- **Formato abierto y preparado para cálculo vectorizado**. Al decodificar, los datos columnares pasan directamente a un formato columnar en memoria (como Apache Arrow) para agregarse en lote mediante instrucciones SIMD de la CPU, sin convertir fila por fila en objetos. Como el formato es abierto, tareas por lotes u otros motores también pueden leer los mismos archivos sin depender de un único sistema.

## Con estas cuatro capas se convierte en una base de datos

S3 se encarga de persistir objetos grandes inmutables y Parquet del diseño columnar en disco, pero juntos todavía no forman una base de datos: no resuelven la escritura en tiempo real, la acumulación de archivos pequeños, la consistencia transaccional entre múltiples archivos ni la latencia de las consultas calientes. Las arquitecturas modernas "orientadas a almacenamiento de objetos" (Object-Storage-First, también llamadas Zero-Disk) suelen añadir cuatro capas encima:

```text
Flujo de escritura (OTLP / SQL / Batch)
        │
        ▼
  Nodos de ingesta (búfer en memoria + WAL en disco/objetos)
        │  Agrupar lotes, codificar por columnas, ordenar y hacer PUT
        ▼
  ┌────────────────────────────────────────────────────────┐
  │          Almacenamiento de objetos (protocolo S3)      │
  │  Archivos Parquet inmutables + Manifiesto (Manifest)   │
  └───────────────┬────────────────────────────────┬───────┘
                  │ Compactación en segundo plano  │ Range GET (por columna y bloque)
                  ▼                                ▼
     Fusionar archivos pequeños /      Nodos de consulta sin estado
     limpiar datos caducados           (+ caché local solo lectura NVMe/RAM)
```

1. **Búfer de escritura y WAL**: Los datos nuevos no se suben registro a registro a S3. Se agrupan en memoria en los nodos de ingesta por tiempo o partición y, en paralelo, se escribe un registro previo (WAL; muchas arquitecturas recientes también vuelcan pequeños lotes de WAL a almacenamiento de objetos de baja latencia o a una capa ligera de logs) para no perder datos. Al alcanzar un umbral de tamaño o tiempo, el lote se codifica en Parquet y se sube con un solo `PUT`.
2. **Compactación en segundo plano (Compaction)**: Los volcados frecuentes generan muchos archivos Parquet pequeños, lo que frena los escaneos y encarece las llamadas a la API. Tareas asíncronas en segundo plano fusionan esos archivos en bloques grandes de decenas o cientos de MB, reordenan por dimensiones frecuentes como tiempo o nombre de servicio para mejorar la poda por Min/Max y eliminan los datos caducados.
3. **Manifiesto de metadatos e instantáneas (Manifest / Catalog)**: El almacenamiento de objetos no ofrece transacciones entre varios archivos, así que la base de datos mantiene un manifiesto de metadatos (o adopta un formato de tabla abierto como Apache Iceberg) que registra qué archivos Parquet forman parte de la instantánea vigente y qué rangos cubren. Cuando los archivos terminan de escribirse, el manifiesto se actualiza de forma atómica y las lecturas ven siempre una vista coherente.
4. **El disco local queda como caché de solo lectura**: Los nodos de consulta siguen utilizando NVMe y memoria local para cachear bloques calientes y Footers, pero el disco local deja de guardar la única copia. Si hay acierto en caché la respuesta llega en menos de un segundo; si un nodo se reinicia o se sustituye, vuelve a leer desde S3 y la operación resulta mucho más sencilla.

Comparación entre ambos enfoques:

| Dimensión | Arquitectura tradicional en disco local / bloques | Arquitectura desacoplada S3 + Parquet |
|---|---|---|
| Almacenamiento y cómputo | Muy acoplados; ampliar capacidad suele exigir ampliar cómputo | Desacoplados; los nodos de cómputo escalan según la carga de consultas |
| Durabilidad y réplicas | La base de datos gestiona particionado, réplicas y recuperación | Delegadas en la capa inferior de almacenamiento de objetos |
| Coste de retención larga | Alto; suele dividirse en clúster caliente y archivo frío difícil de consultar | Bajo; datos de decenas de días o años siguen en la misma capa, consultables en cualquier momento |
| Archivos y ecosistema | Formato propietario ligado a un solo motor | Formato columnar abierto legible directamente por varios motores |
| Dificultades principales | Escalado lento y rebalanceo pesado tras fallos de nodos | Gestión de archivos pequeños, visibilidad de escritura, índices puntuales y coste de API |

## Un ejemplo concreto

Sigamos con el servicio de pagos de los artículos anteriores.

Cada día, el flujo de pagos genera varios TB de [eventos amplios](/es/posts/wide-events/) y Spans mediante [OpenTelemetry](/es/posts/open-telemetry/). Los paneles diarios suelen mirar solo los últimos 15 minutos, pero al investigar un fallo de borde o revisar un problema trimestral, el equipo a menudo tiene que consultar detalles de errores de hace 25 días filtrando por `tenant.id`, `service.version` y `payment.channel` concretos —el análisis por cualquier dimensión descrito en [Qué es la observabilidad](/es/posts/what-is-observability/).

Con un clúster de SSD locales, por presupuesto los datos calientes solían conservarse solo 7 días y el resto se borraba o se empaquetaba en archivo frío; si hacía falta consultar un registro de hace 25 días, restaurar los datos llevaba media hora o varias horas.

Al pasar a un backend sobre S3 + Parquet:

1. El Collector envía los eventos amplios y Spans a los nodos de ingesta, que ordenan en memoria por `service.name` y tiempo y vuelcan un archivo Parquet al almacenamiento de objetos cada pocas decenas de segundos, con un tamaño cercano a una décima parte del JSON original; la compactación en segundo plano va fusionando esos archivos pequeños en archivos grandes de cientos de MB.
2. En las consultas habituales de la última hora o dos sobre paneles e incidentes en vivo, los bloques calientes aciertan directamente en la memoria y la caché NVMe local de los nodos de consulta, con tiempos de respuesta similares a los de un clúster con disco local.
3. Para buscar errores 502 de la versión `2.4.1` en un canal concreto de hace 25 días, el motor consulta primero el Manifest para localizar los archivos Parquet de ese día, lee los Footers para saltar los Row Groups sin 502 ni esa versión y lanza `Range GET` en paralelo trayendo solo cuatro campos (`timestamp`, `tenant.id`, `downstream.duration.ms` y `error.type`), devolviendo el resultado en pocos segundos.
4. Consultar datos de hace 5 minutos o de hace 60 días pasa por el mismo punto de entrada y el mismo conjunto de datos, sin migraciones entre capas calientes y frías ni restauraciones manuales.

## Costes y límites que no se pueden esquivar

Esta arquitectura se usa cada vez más, pero está lejos de servir para todo. Antes de elegirla o implantarla conviene tener claras cinco restricciones:

- **No sirve para actualizaciones frecuentes fila a fila ni OLTP de milisegundos**. El almacenamiento de objetos no se modifica in situ y Parquet es un formato inmutable pensado para lecturas y escrituras por lotes. Para decenas de miles de descuentos de saldo por segundo, cambios de estado por fila y transacciones estrictas, las bases OLTP orientadas a filas siguen siendo insustituibles. Forzar actualizaciones frecuentes por fila sobre Parquet obliga a escribir archivos de borrado (delete files) sin parar, disparando la amplificación de lectura y el coste de compactación.
- **Los archivos pequeños hunden el rendimiento y suben la factura de API**. Si los lotes de volcado son demasiado pequeños o se particiona por decenas de miles de inquilinos a la vez, el almacenamiento de objetos se llena pronto de archivos de unos pocos KB. El escaneo se vuelve mucho más lento y el coste por número de llamadas `PUT`, `GET` y `LIST` puede llegar a superar al del propio almacenamiento.
- **Visibilidad en tiempo real y picos de latencia de cola**. Agrupar antes de volcar implica que los datos tardan entre unos segundos y decenas de segundos en llegar a Parquet. Para consultar un registro a los dos segundos de escribirlo, el motor tiene que combinar en la misma consulta los datos calientes aún en memoria o WAL con los Parquet históricos en S3, lo que añade complejidad. Además, el almacenamiento de objetos sufre picos ocasionales de cientos de milisegundos; los paneles en producción y las consultas con mucha concurrencia necesitan caché local, prelectura o solicitudes redundantes (hedged requests), y también conviene aislar bien la compactación en segundo plano para que no compita por CPU y ancho de banda con las consultas en vivo.
- **Las búsquedas puntuales de alta cardinalidad requieren índices adicionales**. Min/Max poda con mucha precisión campos ordenados como marcas temporales, pero apenas sirve para valores aleatorios como `trace_id`, `order.id` o `user.id`, donde el intervalo mínimo-máximo de casi cada Row Group cubre el ID buscado. Resolver búsquedas puntuales por `trace_id` en milisegundos exige diseñar bien las claves de ordenación, añadir Bloom Filters o mantener índices invertidos o secundarios.
- **El tráfico entre regiones pasa desapercibido con facilidad**. El almacenamiento de objetos sale barato siempre que los nodos de cómputo y el bucket estén en la misma región; leer grandes volúmenes cruzando regiones puede convertir el tráfico de salida en la parte más cara de la factura.

Al evaluar esta opción basta con revisar tres puntos: si la carga consiste sobre todo en escrituras por adición con escaneos y agregaciones por rango; si el periodo de retención es suficientemente largo (para conservar solo 3 días muy calientes en memoria, pasar a almacenamiento de objetos aporta poco); y si el sistema elegido usa realmente un formato de tabla abierto en lugar de tratar S3 como un disco corriente manteniendo metadatos e índices encerrados en un formato privado.

## Algunos malentendidos habituales

- **"S3 tiene decenas de milisegundos de latencia, así que consultar siempre será lento"**. Un `GET` aislado es más lento que un NVMe local, pero una consulta analítica depende del rendimiento total tras la poda y de la tasa de acierto en caché. Saltar bloques con el Footer, usar `Range GET` por columna, descargar en paralelo y apoyarse en caché local permite obtener respuestas en menos de un segundo o en pocos segundos.
- **"Guardar JSON directamente en S3 ya ahorra dinero, ¿para qué complicarse con Parquet?"**. El JSON es barato de almacenar, pero sin poda de columnas, con menor compresión y sin estadísticas por bloque, cada consulta tiene que descargar y deserializar el texto completo; lo que se ahorra en disco se acaba pagando en tiempo de escaneo y cómputo.
- **"Pasar a almacenamiento de objetos siempre sale más barato que el disco local"**. Solo si el tamaño de los archivos es razonable, la caché funciona y cómputo y almacenamiento comparten región. Con archivos pequeños descontrolados o sin caché —haciendo que los paneles escaneen S3 cada minuto—, los costes de API y cómputo pueden superar a los del disco local.
- **"Usar Parquet elimina el bloqueo de proveedor"**. El formato de archivo abierto es solo la capa inferior. Si el protocolo de ingesta, el catálogo de metadatos, los índices secundarios y el dialecto de consulta son privados, migrar seguirá costando trabajo; lo que reduce de verdad el bloqueo es combinar formato de archivo abierto, formato de tabla abierto y protocolos de entrada estándar (como OTLP en observabilidad).

## Resumen

El giro de las nuevas bases de datos analíticas hacia S3 + Parquet responde, en el fondo, a una división del trabajo hecha posible por infraestructura ya madura: el almacenamiento de objetos asume la persistencia económica y duradera, y Parquet asume la poda de columnas, la alta compresión y el descarte por bloques en la capa de archivos. Con esas dos bases, la base de datos deja de cargar con toda la complejidad del almacenamiento distribuido, el cómputo puede escalar según la demanda de consultas y decenas de TB de eventos amplios y trazas en observabilidad permanecen en línea y consultables a un coste asumible. Aun así, siguen presentes la gestión de archivos pequeños, la integración con datos calientes recientes, los índices para búsquedas puntuales de alta cardinalidad y la frontera con OLTP; que un sistema funcione bien en producción suele depender precisamente de esos detalles construidos sobre S3 y Parquet.

## Lecturas recomendadas

- [Documentación oficial de Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentación oficial de Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentación oficial de Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
