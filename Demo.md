# 7. Puesta en marcha

Para comprobar el funcionamiento del proyecto necesitaremos seguir los siguientes pasos hasta poder visualizar el proyecto.
Primero necesitaremos que las máquinas virtuales estén encendidas para empezar a iniciar HDFS, Yarn, Spark y Kafka además de Kafka Connect.

![Máquinas iniciadas](img/vms.png)

## 7.1. Inicio de HDFS, Yarn y Spark

1. Iniciamos con los siguientes comandos HDFS y Yarn.

```
start-dfs.sh
start-yarn.sh
```
![Inicio HDFS y Yarn](img/dfs-yarn.png)

2. Una vez iniciado esto y sin ningún error, nos iremos al directorio de Spark e iniciaremos tanto el master como los workers.

```
cd $SPARK_HOME
./sbin/start-master.sh
./sbin/start-workers.sh
```
![Inicio Spark](img/spark.png)

3. Para iniciar Kafka, ahora necesitaremos ir al directorio /opt/kafka_2.13-3.9.0/ y empezar a dar formato al controller y brokers, para ello necesitaremos unos IDs.

```
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
CONTROLLER_1_UUID="$(bin/kafka-storage.sh random-uuid)"
```
![Creación de Ids](img/ids.png)

4. Ahora daremos formato al controller y los brokers con nuestros archivos .properties, pero por si fueran necesarios borramos su interior por si lo hemos ejecutado anteriormente.

```
rm -rf /opt/kafka/practica1_GLV/logs/controller1/*
rm -rf /opt/kafka/practica1_GLV/logs/broker1/*
rm -rf /opt/kafka/practica1_GLV/logs/broker2/*

bin/kafka-storage.sh format --cluster-id ${KAFKA_CLUSTER_ID} \
                     --initial-controllers "1@192.168.67.10:9093:${CONTROLLER_1_UUID}" \
                     --config /opt/kafka/proyecto_final_GLV/config/controller1.properties

bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c /opt/kafka/proyecto_final_GLV/config/broker1.properties

bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c /opt/kafka/proyecto_final_GLV/config/broker2.properties
```
![Formateo](img/formateo.png)

5. Una vez hecho esto, solo necesitaremos iniciarlos en ventanas diferentes y con el siguiente orden, todo esto en el directorio /opt/kafka_2.13-3.9.0/.

```
bin/kafka-server-start_ejemplo2_mon_kafka.sh /opt/kafka/proyecto_final_GLV/config/controller1.properties
bin/kafka-server-start_ejemplo2_mon_kafka.sh /opt/kafka/proyecto_final_GLV/config/broker1.properties
bin/kafka-server-start_ejemplo2_mon_kafka.sh /opt/kafka/proyecto_final_GLV/config/broker2.properties
bin/connect-distributed.sh /opt/kafka/proyecto_final_GLV/config/worker1.properties
```

![Inicio Kafka](img/kafka_ini.png)

## 7.2. Demo del proyecto

### 7.2.1 Creación de topics e inicio de Grafana y Prometheus

Nuestros sitemas ya están listos, ahora crearemos todo lo necesario para que funcione el proyecto.

1. Lo primero será crear los topics necesarios para nuestro flujo de datos, dos para los puntos y otros dos para las noticias ya que uno llevará los datos que se generán y el otro llevará los datos tras el ETL, por eso son dos por cada tipo de datos.

```
bin/kafka-topics.sh --create --topic ibex35 --bootstrap-server 192.168.67.10:9094 --replication-factor 2 --partitions 2
bin/kafka-topics.sh --create --topic ibex35_ETL --bootstrap-server 192.168.67.10:9094 --replication-factor 2 --partitions 2
bin/kafka-topics.sh --create --topic ibex35-news --bootstrap-server 192.168.67.10:9094 --replication-factor 2 --partitions 2
bin/kafka-topics.sh --create --topic ibex35-news_ETL --bootstrap-server 192.168.67.10:9094 --replication-factor 2 --partitions 2
```
![Creación de topics](img/topics1.png)

Podemos ver si tenemos todos los topics con el siguiente comando.

```
bin/kafka-topics.sh --list --bootstrap-server 192.168.67.10:9094
```

![Verificación de topics](img/topics2.png)

Incluso si fuera necesario para borrarlos usariamos lo siguiente.

```
bin/kafka-topics.sh --delete --topic ibex35_ETL --bootstrap-server 192.168.67.10:9094
```

2. Con esto hecho necesitaremos iniciar Grafana y Prometheus para poder visualizar nuestros dashboards. Prometheus se inicia en una ventana aparte.

```
systemctl start grafana-server
cd  /opt/prometheus-2.53.4/
./prometheus --config.file=prometheus_ejemplo2_mon_kafka.yml
```
![Grafana](img/grafana.png)

![Prometheus](img/prometheus.png)

Ahora si ponemos en el navegador nuestra ip y el puerto de Prometheus en mi caso ```192.168.56.10:9090``` y nos saldrá el estado de nuestros nodos de Kafka.

![Prometheus2](img/prometheus2.png)

## 7.2.2 Generación de datos

1. Primero ejecutamos la orden para que spark empiece a consumir y procesar los datos.
```
  $SPARK_HOME/bin/spark-submit \
  --master spark://192.168.67.10:7077 \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.4 \
  combined_ETL.py
```

2. Iniciamos el generador de datos de los puntos del Ibex35.

```python
python3 consumer_points.py
```

3. Tambien el generador de las noticias.

```python
python3 consumer_news.py
```
![Generación datos](img/submit.png)

4. Para conectarse a la base de datos PostgreSQL desde la terminal usamos un conector, para crear ese conector desde el archivo que tenemos, puedes usar el siguiente comando:

 ```
 curl -X POST -H "Content-Type: application/json" --data @/opt/kafka/proyecto_final_GLV/config/postgre-sink.json http://192.168.67.10:8083/connectors

 curl -X POST -H "Content-Type: application/json" --data @/opt/kafka/proyecto_final_GLV/config/postgre-sink_news.json http://192.168.67.10:8083/connectors
```

![Conectores](img/conectores.png)

También podremos borrarlos con lo siguiente si es necesario.

```
 curl -X DELETE http://192.168.67.10:8083/connectors/postgres-sink-ibex-points
 curl -X DELETE http://192.168.67.10:8083/connectors/postgres-sink-ibex-news
 ```

## 7.2.3 Comprobación

Con todo lo anterior neustro proyecto de Big Data debería de funcionar y podremos comprobarlo.

Si nos vamos a la dirección ```http://192.168.56.10:8080/``` en nuestro caso, podremos ver que hay una aplicación en funcionamiento.

![Spark funcionando](img/sparkfun1.png)

Además si entramos en la aplicación usando el puerto 4040 veremos como esta aplicación tiene trabajos activos.

![Spark funcionando2](img/sparkfun2.png)

Podremos comprobar que la información está llegando a HDFS.

![HDFS](img/hdfs1.png)
![HDFS2](img/hdfs2.png)

También podremos entrar a PostgreSQL y listar el contenido de las tablas, para entrar usaremos el siguiente comando.

```
 psql -h 192.168.67.10 -U hadoop -d ibex_db
 SELECT * FROM ibex_points;
 SELECT * FROM ibex_news;
```
![PostgreSQL](img/postgre1.png)
![PostgreSQL](img/postgre2.png)

Finalmente si vamos a Grafana, a nuestro dashboard podremos ver como se actualizan nuestros gráficos.

![Grafana](img/dashboard1.png)
