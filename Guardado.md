# 4. Guardado en HDFS y PostgreSQL

En el caso de nuestro proyecto que es un escenario controlado y pequeño que difiere mucho de uno real de Big Data con millones de datos, usamos PostgreSQL que aunque es excelente para datos estructurados y consultas transaccionales en tiempo real, lo que te viene genial para Grafana, no sirve para escalar a niveles masivos de datos y mantener un rendimiento óptimo, especialmente con historiales largos y análisis complejos, pero como hemos dicho este entorno es pequeño y lo usamos para poder hacer mejores gráficos en Grafana.

Por ello también guardamos los datos analizados en HDFS que si es una solución óptima en Big Data para esta usarla para visualizar en Power Bi.
Así que explicaremos más detalladamente cada camino.

## 4.1. Escritura en HDFS (Histórico de datos en Parquet)
Apache Spark, operando en modo streaming, se encarga de consumir datos en tiempo real desde los topics ibex35 y ibex35-news en Kafka, procesarlos (limpieza, transformación de timestamp, etc.) y escribirlos de forma continua en HDFS, el sistema de archivos distribuido del ecosistema Hadoop.

- Los datos se almacenan en formato Parquet, que es altamente eficiente en espacio y adecuado para cargas analíticas.
- Cada flujo (cotizaciones y noticias) se escribe en un directorio independiente (/bda/proyecto/ibex35 y /bda/proyecto/news respectivamente).
- Se emplea un sistema de checkpointing para garantizar tolerancia a fallos y recuperación automática del streaming.
- Este almacenamiento es ideal para análisis históricos, exploración con herramientas como PySpark o consultas batch desde Power BI.

Este es el código que se usa para guardar los datos en HDFS.

```python
hdfs_query = datos.writeStream \
    .format("parquet") \
    .option("path", "/bda/proyecto/ibex35") \
    .option("checkpointLocation", "/tmp/checkpoints/ibex35_etl_hdfs") \
    .outputMode("append") \
    .start()

hdfs_query = datos.writeStream \
    .format("parquet") \
    .option("path", "/bda/proyecto/news") \
    .option("checkpointLocation", "/tmp/checkpoints/ibex35_news_etl_hdfs") \
    .outputMode("append") \
    .start()
```
En este código se especifica como hemos dicho anteriormente el formato, la ruta de guardado, el checkpoint o el tipo de output.

![HDFS](img/hdfs1.png)
![HDFS2](img/hdfs2.png)

### 4.2. Publicación en Kafka para posterior ingesta en PostgreSQL
En paralelo, Spark también publica los datos ya transformados en nuevos topics Kafka enriquecidos: ibex35_ETL y ibex35-news_ETL. En estos mensajes:

Se incluye el esquema completo en formato JSON Schema.

Los datos ya vienen limpios y estructurados, listos para su persistencia en bases de datos relacionales.
Para facilitar la carga en PostgreSQL, se utiliza Kafka Connect con el conector JDBC, que permite consumir los mensajes estructurados desde Kafka y volcarlos automáticamente a las tablas correspondientes y que están en la carpeta de configuración del repositorio.

Este paso se realiza sin necesidad de escribir código adicional en Spark, ya que Kafka Connect gestiona la conexión y la transformación.
Una vez los datos están en PostgreSQL, se pueden consultar fácilmente desde plataformas de visualización como Grafana, permitiendo la creación de dashboards dinámicos para el monitoreo de precios, evolución temporal o correlaciones entre noticias y cotizaciones.

```python
    payload_struct = struct("timestamp", "company", "content", "scoring")
    json_payload = to_json(payload_struct)

    mensaje_final = datos.select(
        concat(lit('"'), col("company"), lit('"')).alias("key"),
        concat(
            lit('{"schema": '), lit(schema_str), lit(', "payload": '), json_payload, lit('}')
        ).alias("value")
    )

    kafka_query = mensaje_final.selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)") \
        .writeStream \
        .format("kafka") \
        .option("kafka.bootstrap.servers", "192.168.67.10:9094") \
        .option("topic", "ibex35-news_ETL") \
        .option("checkpointLocation", "/tmp/checkpoints/ibex35_news_etl_kafka") \
        .outputMode("append") \
        .start()
```
En este código que usamos para escribir los datos de vuelta a Kafka para que los escriba a PostgreSQL, especificmos el servidor, el topic por donde manda los datos la localización del checkpoint y el tipo de output.

Si ejecutamos bien todos los comandos como en la demo en el apartado 7, tendremos que ver que los datos se guardan correctamente en sus tablas correspondientes. Sin embargo es necesario especificar que hay que crear las tablas y el usuario que usamos, este código SQL también está disponible en el repositorio.

![PostgreSQL](img/postgre1.png)
![PostgreSQL](img/postgre2.png)