# 9. Futuras Mejores

## 9.1 Uso de Machine Learning para análisis de sentimientos

Actualmente, el análisis de sentimiento de las noticias se basa en una asignación manual de “scoring” predefinido según el tipo de titular (positivo, neutro o negativo). Este enfoque, aunque útil para simulaciones básicas, puede ser mejorado significativamente mediante el uso de modelos de Machine Learning, con la integración de un modelo preentrenado en análisis de sentimientos, especialmente diseñado para textos del ámbito financiero y económico (por ejemplo, FinBERT, FinancialBERT, o modelos similares fine-tuned sobre noticias bursátiles).

Este modelo permitiría procesar noticias reales o sintéticas más largas y elaboradas, leídas desde un archivo CSV actualizado con delay para que se vayan publicando poco a poco.

A través del modelo, cada noticia recibiría un scoring continuo (por ejemplo, de -1 a 1), lo que generaría un análisis de sentimiento más realista y ajustado al lenguaje económico.

Esta mejora también permitiría entrenar posteriormente modelos de correlación más precisos entre los movimientos del mercado y el contenido textual.

## 9.2 Influencia del scoring en la evolución bursátil

Ahora mismo, la simulación del precio de las acciones se realiza con variaciones aleatorias sin considerar el contenido de las noticias emitidas. Una mejora clave sería introducir un mecanismo de ajuste dinámico de cotizaciones basado en el sentimiento de las noticias recibidas.

Por ejemplo, si se recibe una noticia con scoring altamente negativo, el generador de precios podría aplicar una desviación adicional descendente a las próximas cotizaciones generadas para esa empresa.

Del mismo modo, las noticias positivas podrían inducir ligeras subidas, simulando de manera más realista el impacto directo de la información económica en el mercado.

Esta integración convertiría el sistema en una simulación económica de “acción-reacción”, mejorando su valor para experimentación y análisis predictivo.

## 9.3 Monitorización de Spark

En la arquitectura actual, el monitoreo se centra principalmente en Kafka, no obstante, para una observabilidad completa del sistema, sería ideal extender el monitoreo a Spark, integrando herramientas de monitoreo como Spark UI, Prometheus y Grafana para observar:
- Tiempos de procesamiento y latencias de los jobs de Spark.
- Estado de los micro-batches o procesos en streaming.
- Fallos, cuellos de botella y consumo de recursos.
Esto permitiría anticipar problemas, ajustar parámetros y escalar eficientemente.

También sería interesante la integración de logs estructurados y alertas automáticas ante anomalías (por ejemplo, si Spark deja de procesar datos o si el número de particiones es insuficiente).