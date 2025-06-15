# Arquitectura del Sistema

El sistema desarrollado para este proyecto simula un entorno de análisis de mercado en tiempo real, donde se estudia la influencia de las noticias económicas sobre la cotización bursátil de las empresas del IBEX35. Para ello, se ha diseñado una arquitectura de Big Data distribuida y escalable basada en tecnologías modernas de procesamiento de flujos de datos.

![Pipeline del proyecto](img/pipeline.png)

A continuación, se describe la arquitectura general y el papel de cada uno de sus componentes.

### 1. Generadores de datos
* producer_news.py: Genera titulares ficticios para las empresas del IBEX35, clasificándolos como positivos, neutros o negativos, y asignando un scoring de sentimiento.
* producer_points.py: Simula los precios de acciones en tiempo real con ligeras variaciones aleatorias por segundo.

Ambos scripts publican los datos en Apache Kafka, en los topics:
* ibex35-news → para las noticias.
* ibex35 → para las cotizaciones.

### 6. Visualización
* **Grafana**: Se conecta a PostgreSQL para mostrar dashboards en tiempo real sobre la evolución de los precios y su relación con el sentimiento de las noticias.

* **Power BI** (Opcional) : Utiliza los datos almacenados en HDFS para análisis más profundos, incluyendo históricos, segmentación por empresa, correlaciones temporales, etc.