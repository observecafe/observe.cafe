---
title: "Por qué Arrow y DataFusion forman una gran pareja"
date: 2026-12-29T13:00:00+08:00
draft: false
translationKey: arrow-and-datafusion
summary: "Una vez unificada la persistencia en S3 y Parquet, las bases de datos analíticas todavía enfrentan dos retos: el coste de convertir formatos en memoria y volver a construir un motor de consultas desde cero. Este artículo explica qué cubre cada pieza, por qué DataFusion —con Arrow como modelo interno de datos— conecta lectura, ejecución, extensiones y transporte con poco gasto extra, y dónde están los límites al llevarlo a producción."
tags: [arrow, datafusion, storage, query-engine, observability]
categories: [deep-dive]
---

## En una frase

Apache Arrow es una especificación de formato columnar en memoria y de transporte que define cómo se ordenan los datos en RAM y cómo se intercambian directamente entre componentes; Apache DataFusion es un motor de consultas embebible escrito en Rust que adopta Arrow desde el principio como su modelo interno de datos.

Funcionan bien juntos por dos motivos principales: DataFusion no necesita inventar un formato privado en memoria, ya que tanto sus operadores internos como sus puntos de extensión intercambian directamente lotes Arrow; y Arrow, con DataFusion encima, deja de ser solo una especificación de memoria para sumar análisis SQL, optimización de consultas y ejecución vectorizada multihilo.

## Dos problemas que quedan tras unificar el almacenamiento en disco

En el artículo anterior, [Por qué las nuevas bases de datos analíticas eligen S3 + Parquet](/es/posts/s3-and-parquet/), vimos que muchas bases de datos analíticas y backends de observabilidad recientes delegan la persistencia en almacenamiento de objetos y Parquet. Pero guardar los archivos es solo la primera mitad: al construir un sistema que de verdad permita consultar, aparecen enseguida otros dos problemas de ingeniería costosos.

El primero es el gasto de convertir formatos una y otra vez. Las bases de datos tradicionales, los frameworks de análisis y los controladores cliente tienen cada uno sus propias estructuras en memoria: los datos leídos del archivo se convierten al formato interno del motor, vuelven a convertirse al pasarlos a un complemento externo o a Python, y se desempaquetan fila por fila al enviarlos por JDBC/ODBC al cliente. Cuando el volumen crece, buena parte de la CPU se va en serializar y copiar datos, mientras que filtrar y agregar acaba ocupando menos tiempo.

El segundo es que escribir un buen motor de consultas desde cero resulta muy difícil. Análisis sintáctico de SQL, comprobación de tipos, poda de columnas, empuje de predicados (predicate pushdown), reordenación de Joins, planificación en tubería multihilo, límites de memoria y volcado a disco (spill): cada pieza tiene su propia complejidad. Si cada equipo que construye una base de series temporales, logs o eventos amplios reescribe todo esto por su cuenta, el desarrollo se mide fácilmente en años.

Arrow ataca el primer problema; DataFusion, el segundo.

## Qué hace Arrow y qué hace DataFusion

Conviene separar bien el papel de cada uno para entender por qué encajan.

**Apache Arrow** no es una base de datos ni un formato de archivo en disco. Define cómo se distribuyen los datos en columnas dentro de la memoria, tomando como unidad básica el `RecordBatch` (un conjunto de arreglos columnares `Array` con el mismo número de filas):

- Los valores de una misma columna se colocan de forma contigua en memoria, los nulos se marcan en un mapa de bits aparte y las cadenas de longitud variable usan un arreglo de desplazamientos junto a una región continua de bytes. Esta disposición mejora la tasa de acierto en caché y permite a la CPU procesar lotes con instrucciones SIMD en lugar de seguir punteros fila por fila.
- Si dos componentes entienden esta misma disposición, pueden pasarse datos en la misma máquina entre lenguajes o procesos (mediante C Data Interface o memoria compartida) transfiriendo solo punteros y metadatos, sin copiar ni deserializar.
- En transferencias por red, Arrow Flight y Flight SQL transmiten lotes Arrow en flujo sobre gRPC, evitando el empaquetado y desempaquetado fila por fila típico de JDBC/ODBC.

**Apache DataFusion**, por su parte, no es una base de datos empaquetada e independiente, sino una biblioteca Rust de motor de consultas pensada para embeberse. Nació dentro del repositorio de Apache Arrow y en abril de 2024 pasó a ser un proyecto independiente de primer nivel en Apache.

Su mayor diferencia frente a las bases de datos monolíticas es una arquitectura de extensión abierta (el artículo de ACM SIGMOD 2024 *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* resume más de una decena de puntos de extensión):

- Mediante `TableProvider` y `CatalogProvider` permite exponer Parquet, Iceberg, búferes en memoria o almacenamiento propio como tablas lógicas;
- Mediante la abstracción `ObjectStore` se conecta directamente a almacenamiento de objetos con protocolo S3 y a disco local;
- Mediante `OptimizerRule`, `PhysicalOptimizerRule` y `ExecutionPlan` permite insertar empuje de índices propios, poda de particiones u operadores especializados en las fases de optimización y ejecución;
- Admite UDF y UDAF personalizados, y también permite prescindir de SQL traduciendo PromQL, consultas de logs o un DSL propio a un plan lógico para que el motor lo ejecute.

Además, como Rust no tiene pausas de recolección de basura (GC) y permite controlar de cerca el uso de memoria, el sistema anfitrión puede embeber DataFusion directamente en su proceso y concentrarse en la ruta de escritura, los índices y la semántica de negocio.

## Por qué no solo "se entienden", sino que encajan con naturalidad

Existen muchos motores que importan y exportan Arrow, pero la relación entre DataFusion y Arrow es más estrecha por tres razones concretas.

**Primera: Arrow es el formato interno de DataFusion, no una capa de adaptación externa.** Muchos motores tradicionales convierten sus estructuras internas a Arrow únicamente en los bordes de entrada y salida, mientras sus operadores siguen ejecutándose sobre formatos privados, pagando una conversión extra. DataFusion mueve toda su tubería desde la primera línea de código sobre `RecordBatch` (`SendableRecordBatchStream`): Filter, HashAggregate, Sort y Join reciben y producen exactamente la misma estructura, y el cálculo de bajo nivel llama directamente a los núcleos vectorizados de la biblioteca Rust de Arrow (`arrow-rs`).

**Segunda: Arrow hace que el carácter embebible de DataFusion funcione de verdad en la práctica.** El atractivo de DataFusion está en dejar que el sistema anfitrión conecte sus propias fuentes de datos, funciones y operadores. Si esos puntos de extensión intercambiaran tipos privados del motor, conectar una fuente externa, escribir una agregación propia o entregar resultados a Python o a otro servicio exigiría código adaptador en cada frontera. Al usar `RecordBatch` como contrato común, las extensiones reciben lotes columnares estándar y el resultado final puede salir directamente por Arrow Flight o pasar a otros lenguajes mediante C Data Interface.

**Tercera: dentro del ecosistema Rust conectan toda la ruta desde S3 + Parquet hasta el cliente.** `parquet-rs`, del mismo ecosistema Rust de Arrow, decodifica los bloques de columnas directamente a `RecordBatch` y recibe la poda de columnas, el filtrado por estadísticas de Row Group y los saltos de Page Index que empuja DataFusion. La ruta completa queda así:

```text
Archivos Parquet en almacenamiento de objetos (S3)
        │  Range GET + poda por Footer + poda de columnas
        ▼
  parquet-rs ──▶ decodificación a Arrow RecordBatch
        │
        ▼
  Tubería de ejecución de DataFusion (Filter → HashAggregate → Sort)
        │  Paso de RecordBatch entre operadores reutilizando núcleos vectorizados de arrow-rs
        ▼
  Arrow Flight / Flight SQL / C Data Interface
        │
        ▼
  Paneles / BI / Python / servicios aguas arriba
```

Visto junto con el artículo anterior, el reparto habitual por capas en las nuevas bases de datos analíticas queda más o menos así:

| Capa | Pieza habitual | Responsabilidad |
|---|---|---|
| Almacenamiento duradero | Almacenamiento de objetos (protocolo S3) | Bajo coste, alta durabilidad y separación entre almacenamiento y cómputo |
| Formato de archivo en disco | Apache Parquet | Poda de columnas, alta compresión y descarte por estadísticas de bloque |
| Formato de tabla y metadatos | Apache Iceberg / Manifest | Aislamiento por instantáneas, evolución de particiones y confirmaciones atómicas |
| Memoria y transporte | Apache Arrow / Arrow Flight | Disposición columnar en memoria, intercambio entre componentes y transporte por lotes en red |
| Planificación y ejecución de consultas | Apache DataFusion | Optimizador, ejecución paralela multihilo y extensibilidad modular |

Antes, construir una base de datos obligaba a programar todo desde los bloques en disco hasta los controladores cliente; hoy cada capa cuenta con componentes abiertos que evolucionan por separado, y cada equipo puede centrarse en completar la pieza crítica para su caso.

## Visto en observabilidad: un ejemplo concreto

Sigamos con el servicio de pagos del artículo anterior, [Por qué las nuevas bases de datos analíticas eligen S3 + Parquet](/es/posts/s3-and-parquet/).

El flujo de pagos genera continuamente [eventos amplios](/es/posts/wide-events/) a través de [OpenTelemetry](/es/posts/open-telemetry/), y el historial ya se guarda por lotes en archivos Parquet dentro del almacenamiento de objetos. Sin embargo, al investigar incidentes en producción hay un requisito difícil de evitar: hace falta consultar tanto registros históricos de hace 25 días como los datos calientes escritos en los últimos 10 segundos que aún no se han volcado a Parquet, calculando además percentiles de latencia y tasas de error por `payment.channel` y `service.version`.

Montando la capa de consultas con Arrow + DataFusion, el flujo suele funcionar así:

1. Los eventos en tiempo real que reciben los nodos de ingesta no se exponen fila por fila a las consultas, sino que se empaquetan en memoria por ventanas cortas (por ejemplo, unos cientos de milisegundos o unos miles de filas) en pequeños `RecordBatch` de Arrow dentro de un búfer caliente.
2. El equipo implementa un `TableProvider` propio que expone bajo la misma tabla lógica los lotes del búfer caliente en memoria y los archivos Parquet históricos en S3 correspondientes al rango temporal.
3. Un ingeniero sigue el recorrido de investigación de [Qué es la observabilidad](/es/posts/what-is-observability/) y filtra por `service.version = '2.4.1'` y `http.response.status_code = 502`, pidiendo solo cuatro columnas: `timestamp`, `tenant.id`, `downstream.duration.ms` y `error.type`. DataFusion empuja automáticamente el rango temporal, los filtros y la poda de columnas hacia ambas fuentes, la caliente y la fría.
4. Los datos históricos saltan los Row Groups irrelevantes mediante `Range GET` y se decodifican en `RecordBatch`, mientras que el búfer caliente entrega directamente sus `RecordBatch` en memoria; ambas ramas convergen en el mismo operador de agregación multihilo y el resultado se devuelve por Arrow Flight al panel o al script de diagnóstico.

Así no hace falta mantener dos rutas de consulta distintas para dos fuentes de datos, ni reescribir desde cero un optimizador SQL o agregadores de percentiles.

## Límites inevitables al llevarlo a producción

Ahorrarse el desarrollo de un motor de ejecución no significa que añadir DataFusion al proyecto lo resuelva todo. En la práctica hay cuatro frentes muy concretos que el sistema anfitrión tiene que asumir:

- **Solo cubre la ejecución de consultas, no el almacenamiento ni la planificación distribuida**. DataFusion ofrece un motor de consultas multihilo para un solo nodo. El WAL de escritura, la compactación de archivos pequeños, el reparto de tareas y la tolerancia a fallos entre nodos, los permisos y el aislamiento multiinquilino corren por cuenta del sistema anfitrión o de otros componentes adicionales.
- **Las agregaciones de alta cardinalidad pueden agotar la memoria con facilidad**. En observabilidad es habitual hacer `GROUP BY` o Joins por campos de alta cardinalidad como `user.id` o `trace_id`, lo que hace crecer la memoria muy rápido. Antes de salir a producción conviene configurar límites en el pool de memoria (`MemoryPool`), elegir un tamaño de lote razonable y probar la ruta de volcado a disco (spill-to-disk) para evitar que una consulta amplia tumbe el nodo por OOM.
- **Los lotes demasiado pequeños y las tablas anchas muy cambiantes frenan la ejecución**. El cálculo vectorizado rinde bien con arreglos contiguos de varios miles de filas y tipos estables. Si el búfer caliente se trocea demasiado (lotes de unas pocas decenas de filas) o si los eventos amplios introducen cientos de columnas dispersas que cambian todo el tiempo, fusionar lotes y alinear esquemas se convierte rápido en un nuevo cuello de botella de CPU.
- **Extender a fondo implica coste de adaptación al actualizar**. Si solo se usa la API de SQL o DataFrame de alto nivel, las actualizaciones suelen ser sencillas; pero si se implementan muchos traits internos (operadores físicos y reglas de optimización propias), conviene reservar tiempo de refactorización y pruebas de regresión en cada versión mayor, porque el proyecto avanza rápido.

## Algunos malentendidos habituales

- **"Basta con elegir entre Arrow o Parquet"**. Resuelven etapas distintas: Parquet está pensado para almacenamiento en disco, priorizando la compresión y el salto de bloques; Arrow está pensado para el cálculo en memoria, priorizando la disposición contigua y el acceso con poco gasto. Lo normal es guardar en Parquet y leer a memoria como Arrow.
- **"Con Arrow todo es copia cero de principio a fin"**. La copia cero ahorra sobre todo conversiones de formato y copias completas al cruzar límites entre componentes o lenguajes. Aun así, descomprimir y decodificar Parquet, compactar arreglos tras un filtro o enviar bytes por la red siguen requiriendo reservas y copias de memoria; para optimizar hace falta perfilar con datos reales.
- **"Sin escribir Rust no se puede usar DataFusion"**. La biblioteca central está en Rust, pero existen enlaces oficiales para Python y también se puede envolver el nodo de consultas como un servicio independiente de Arrow Flight SQL para llamarlo desde otros lenguajes, o intercambiar lotes dentro del mismo proceso mediante C Data Interface.
- **"Cambiar a Arrow + DataFusion hará que las consultas sean un orden de magnitud más rápidas"**. En escaneos columnares y agregaciones de millones de filas la mejora suele notarse mucho; pero si la lentitud viene de demasiados archivos pequeños en el almacenamiento de objetos, de una partición o indexación deficientes, o de que la carga es en realidad OLTP de búsquedas y modificaciones puntuales en milisegundos, cambiar de motor de ejecución no solucionará el problema.

## Resumen

Arrow y DataFusion forman una buena pareja no por ser una idea llamativa, sino porque su reparto de funciones encaja con precisión: Arrow elimina el coste de conversión entre componentes mediante un formato columnar común en memoria y transporte, y DataFusion toma ese mismo formato como núcleo para ofrecer un optimizador y un motor de ejecución vectorizada multihilo en forma de biblioteca Rust embebible. Colocados sobre S3 y Parquet, cada capa —almacenamiento, archivo, tabla, memoria y ejecución— cumple su papel, de modo que construir una base de datos analítica o un backend de observabilidad ya no exige escribirlo todo desde cero. Al mismo tiempo conviene mantener expectativas realistas: esta dupla resuelve la ejecución de consultas; escribir datos con durabilidad, compactar archivos pequeños y contener la memoria en consultas de alta cardinalidad siguen siendo tarea del sistema anfitrión.

## Lecturas recomendadas

- [Documentación oficial de Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentación oficial de Apache Arrow — Arrow Flight RPC](https://arrow.apache.org/docs/format/Flight.html)
- [Documentación oficial de Apache Arrow — Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html)
- [Documentación oficial de Apache DataFusion — Introduction & User Guide](https://datafusion.apache.org/user-guide/introduction.html)
- Andrew Lamb et al., *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* (ACM SIGMOD 2024)
