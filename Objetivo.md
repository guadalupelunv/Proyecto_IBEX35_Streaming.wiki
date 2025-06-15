# 2. Objetivo y requisitos
## 2.1 Objetivo del proyecto

El objetivo de este proyecto es desarrollar un sistema completo de Big Data orientado al análisis y comprensión de la evolución bursátil del índice IBEX 35, enriquecido con el procesamiento paralelo de noticias económicas simuladas. A través de este enfoque, se pretende estudiar y extraer conclusiones sobre la relación entre la información publicada en los medios (en forma de titulares con sentimiento) y el comportamiento del mercado, representado por las cotizaciones de las 35 empresas que conforman el índice.

Para ello, se ha diseñado una arquitectura moderna y distribuida en la que la generación, el procesamiento y el análisis de datos se gestionan en tiempo real mediante herramientas clave del ecosistema Big Data.

Este enfoque integral no solo permite observar la evolución diaria del mercado simulado, sino también analizar el efecto que diferentes tipos de noticias tienen sobre la cotización de las acciones. De esta manera, el sistema proporciona una base sólida para entender, evaluar y anticipar comportamientos bursátiles a partir del contexto informativo, lo que resulta de gran valor para la toma de decisiones estratégicas en inversión.

![Ibex](img/ibex.jpg)

## 2.2 Requisitos establecidos

Para este proyecto de final de asignatura se nos plantean los siguientes requisitos:

1. El proyecto deberá tener todo el stack de todos los sistemas vistos en clase perfectamente instalado, configurado y funcionando como un Sistema completo de Big Data, desde la ingesta de datos, ETL, BI y su visualización.
2. El alumnado elegirá el origen, los tipos y la temática de los datos que se van a procesar en el Sistema Big Data.
3. Deben establecer, desarrollar y justificar el tipo de conocimiento que van a obtener de los datos origen después de su ingesta y procesamiento (ETL) en el sistema. 
4. El procesamiento de los datos lo realizarán a través de SPARK, utilizando alguna de sus 3 APIs disponibles. Esto no quita que puedan realizar algún tipo de procesamiento de datos anteriormente, como por ejemplo en Kafka.
5. El sistema debe poder soportar la ingesta de datos tanto en batch como en streaming.
6. Los datos de origen podrán ser sintéticos, reales o una combinación de ambos.
7. Puedes usar las Api/s que creas necesaria/s. Incluso la creación de tus propios datos sintéticos en batch y streaming (Estos deben cumplir con los requisitos del puntos 1 al 3)
8. Todo el ETL realizado deberá estar correctamente desarrollado y justificado.
9. Se deberá añadir al stack algún sistema, servicio, ... de investigación propia (al menos 1, aunque puede añadir todos los que quieras). Se propone una lista de ellos, que podrán ser ampliados a propuesta del alumnado:
   1. AWS GLUE
   2. AWS S3
   3. Nifi
   4. Flink
   5. Tableau
   6. PowerBI
   7. Elasticsearch
   8. Kibana
   9.  RabbitMQ
   10. Otros (deben ser consensuados y aprobados)


### Requisitos comunes

1. El sistema completo será, como mínimo (más la investigación propia):
   1. Apache Hadoop Common
   2. HDFS
   3. MapReduce
   4. Yarn
   5. Spark
   6. Kafka
   7. Grafana
2. Debe haber como mínimo 3 nodos en los clusters (en cada uno):
   1. Hadoop (HDFS/Yarn)
   2. Spark
   3. Kafka