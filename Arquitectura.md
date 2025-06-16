# 3. Arquitectura del Sistema

El sistema desarrollado para este proyecto simula un entorno de análisis de mercado en tiempo real, donde se estudia la influencia de las noticias económicas sobre la cotización bursátil de las empresas del IBEX35. Para ello, se ha diseñado una arquitectura de Big Data distribuida y escalable basada en tecnologías modernas de procesamiento de flujos de datos.

Algunas de las que usamos son:

- Apache Hadoop: Apache Hadoop es un framework de software que soporta aplicaciones distribuidas bajo una licencia libre. Permite a las aplicaciones trabajar con miles de nodos y petabytes de datos.

- Apache Spark: Apache Spark es un motor de análisis unificado para el procesamiento de datos a gran escala. Proporciona API de alto nivel en Java, Scala, Python y R, y un motor optimizado que admite gráficos de ejecución general.

- Apache Kafka: Apache Kafka es un sistema de transmisión de datos distribuido con capacidad de escalado horizontal y tolerante a fallos. Gracias a su alto rendimiento nos permite transmitir datos en tiempo real utilizando el patrón de mensajería publish/subscribe.

![Pipeline del proyecto](img/pipeline.png)

A continuación, se describe la arquitectura general y el papel de cada uno de sus componentes.

### 1. Generadores de datos
* El script producer_news.py genera titulares ficticios para las empresas del IBEX35, clasificándolos como positivos, neutros o negativos, y asignando un scoring de sentimiento.
* El script producer_points.py simula los precios de acciones en tiempo real con ligeras variaciones aleatorias por segundo.

Para explicar bien esto tenemos que explicar que un topic es similar a una carpeta en un sistema de archivos y los eventos son los archivos en esa carpeta. los eventos se organizan y almacenan de forma duradera en topics (temas).

Ambos scripts publican los datos en Apache Kafka, en los topics:
* ibex35-news → para las noticias.
* ibex35 → para las cotizaciones.

### 2. Apache Kafka – Bus de Mensajes
Kafka actúa como el sistema nervioso central del pipeline. Es una plataforma distribuida de mensajería que recibe, mantiene y distribuye los datos hacia los distintos consumidores. Kafka permite escalar la ingestión de datos en tiempo real y, gracias a sus topics particionados y replicados, garantiza durabilidad, tolerancia a fallos y orden relativo.

- El topic ibex35 almacena los mensajes crudos sobre cotizaciones.
- El topic ibex35-news contiene las noticias económicas con su análisis de sentimiento.

Kafka permite que múltiples consumidores lean estos datos simultáneamente sin interferencia entre ellos.
Además, los datos transformados por Spark se vuelven a publicar en Kafka en los siguientes topics:

- El topic ibex35_ETL, almacena los datos procesados por Spark de los puntos del IBEX, ya limpios y estructurados, listos para ser almacenados en PostgreSQL y HDFS.
- El topic ibex35-news_ETL, almacena los datos procesados por Spark de las noticias económicas, ya limpios y estructurados, listos para ser almacenados en bases de datos o HDFS.


### 3. Procesamiento ETL con Apache Spark
El procesamiento principal se realiza a través de Apache Spark Structured Streaming, el motor que permite consumir y transformar datos en streaming de forma continua.

**a) Ingestión desde Kafka**
Spark se conecta a los topics ibex35 y ibex35-news como consumidor:
- Para cotizaciones: interpreta los datos en formato JSON y los convierte en columnas estructuradas con schema definido.
- Para noticias: hace lo mismo, añadiendo el campo de contenido de texto y el scoring de sentimiento.

**b) Transformación**
En ambos casos se realiza:
- Parsing del mensaje.
- Conversión de timestamp a formato Unix para unificar criterios temporales.
- Estructuración del contenido.
- Envío del payload como JSON validado a nuevos topics de Kafka (ibex35_ETL, ibex35-news_ETL) con un schema embebido.
Además, los datos ya limpios y estructurados se escriben simultáneamente en HDFS.

**c) Escritura a PostgreSQL**
Los datos procesados se envían y almacenan en tablas de PostgreSQL para ser utilizados por Grafana en dashboards en tiempo real y análisis interactivo.

**d) Escritura a HDFS**
Los datos procesados por Spark se almacenan en HDFS en formato Parquet, un formato columnar eficiente que facilita las consultas analíticas posteriores. Esto permite tener un histórico completo que puede analizarse con Power BI.

### 4. Kafka Connect – Enlace con PostgreSQL
como hemos dicho antes los datos transformados están disponibles en los topics ibex35_ETL y ibex35-news_ETL, se utiliza Kafka Connect con un conector JDBC para almacenarlos automáticamente en PostgreSQL.

Kafka Connect actúa como puente entre Kafka y las bases de datos, sin necesidad de escribir código adicional, y es altamente escalable.
Esto proporciona una capa relacional que permite:

- Realizar consultas SQL sobre datos recientes.
- Construir dashboards con herramientas como Grafana.
- Analizar en tiempo real la relación entre el mercado y las noticias.

### 5. Visualización
Grafana es la herramienta usada para la visualización de los datos almacenados en PostgreSQL. Gracias a su integración nativa con esta base de datos, Grafana puede mostrar:

- Evolución temporal de las cotizaciones por empresa.
- Variaciones de sentimiento en el tiempo.
- Relación entre tipo de noticia (positiva o negativa) y el movimiento bursátil posterior.
- Alertas configurables ante condiciones específicas (por ejemplo, caída abrupta del índice o acumulación de noticias negativas).

Así con los dashboards que están diseñados para ofrecer una vista clara y dinámica del comportamiento del sistema conseguimos el cometido de ver nuestros datos que se están generando en tiempo real.

### 6. Monitorización con Prometheus y Grafana
Además de visualizar los datos del IBEX35, también se ha implementado una infraestructura para monitorizar el funcionamiento interno del sistema, en este caso solo Kafka.

**a) Prometheus**
Prometheus es responsable de recopilar métricas de Kafka como el número de mensajes por topic, tamaño de cola, errores de producción/consumo.

**b) Grafana**
Grafana se conecta también a Prometheus para mostrar estas métricas operacionales.

- Consumidores de Kafka activos y pasivos
- Nº de topics
- Salud de los nodos del clúster.

Esto permite una gestión proactiva del sistema, con alertas automáticas si algún componente deja de responder o degrada su rendimiento.

