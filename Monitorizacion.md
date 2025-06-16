# 6. Monitorización
La monitorización consiste en observar y medir el estado y rendimiento de los sistemas que usamos, como los nodos de un clúster de Big Data en este caso y es una parte crucial en sistemas, por lo que se ha añadido a este proyecto.

## 6.1 Tecnologías usadas
Las tecnologías que usamos para monitorizar son las siguientes:

- **JMX (Java Management Extensions)**
JMX es una tecnología integrada en las aplicaciones Java (como Hadoop, Spark y Kafka) que permite exponer métricas internas del sistema (por ejemplo, uso de memoria, cantidad de mensajes procesados, estado de conexiones, etc.).
Funciona como una "ventana" para consultar información detallada sobre cómo está funcionando cada componente del clúster.

+ **Prometheus**
Prometheus es un sistema que se encarga de recoger, almacenar y consultar esas métricas expuestas por JMX.
Lo hace preguntando a cada componente (llamado “scraping”) en intervalos regulares (en nuestro caso, cada 15 segundos).
Y organiza estos datos para que podamos analizarlos fácilmente y crear alertas si algo va mal.

- **Grafana**
Grafana es una herramienta que nos permite visualizar las métricas recopiladas por Prometheus a través de gráficos y dashboards (paneles visuales).
Gracias a Grafana, podemos ver en tiempo real cómo está funcionando nuestro clúster, detectar patrones o anomalías y compartir esta información con el equipo.

## 6.2 Monitorización en nuestro clúster

### 6.2.1 Exponer métricas
Kafka, al ser una aplicación Java, tiene un sistema llamado JMX (Java Management Extensions) que expone métricas internas sobre su rendimiento y estado: actividad de brokers, productores, consumidores, errores, latencias, etc. Estas métricas son accesibles internamente dentro del proceso de Kafka.

### 6.2.2 JMX Exporter transforma esas métricas y las expone por HTTP en puertos específicos.

Para que estas métricas puedan ser leídas desde fuera, usamos el agente JMX Exporter (jmx_prometheus_javaagent.jar), que se instala junto a Kafka.

Cuando se inicia el agente abre un endpoint HTTP en un puerto dedicado para exponer las métricas en un formato que Prometheus entiende.

En este caso, cada nodo Kafka expone las métricas en puertos diferentes:

- Controller: puerto 11001
- Broker 1: puerto 11002
- Broker 2: puerto 11003

```yml
scrape_configs:
  - job_name: "kafka"
    static_configs:
      - targets: [
          "192.168.67.10:11001",  # Controller 1
          "192.168.67.10:11002",  # Broker 1
          "192.168.67.10:11003"   # Broker 2
        ]
```

### 6.2.3 Consulta de endpoints

Prometheus es la herramienta que realiza el scraping de las métricas. Esto significa que periódicamente en este caso cada 15 segundos, accede a esos endpoints para recolectar datos.
Prometheus almacena todas esas métricas para que puedan ser consultadas o analizadas en tiempo real o históricamente.

```yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
```

### 6.2.4 Grafana usa Prometheus para el dashboard

Finalmente, Grafana se conecta a Prometheus como fuente de datos para mostrar las métricas con gráficos y paneles interactivos.
Con Grafana podemos visualizar en tiempo real:

- El estado de los brokers y controladores Kafka.
- Métricas de rendimiento como throughput y latencia.
- Alertas sobre posibles problemas.

Esto facilita la monitorización y la toma de decisiones para mantener el clúster saludable.

Para conectarlo correctamente tendremos que crear una nueva conexión de origen de datos especificando la ruta de nuestro servidor.

![Data source](img/datasource1.png)

![Monitoreo](img/monitoreo.png)

## 6.3 Dashboard

Para acabar vamos a ver como se ve nuestro dashboard para monitorizar nuestro cluster de Big Data, este dashboard ha sido pasado por el profesor al igual que la conexión y configuración de JMX y Prometheus con Grafana.

![Monitorización 1](img/monitoreo1.png)
![Monitorización 2](img/monitoreo2.png)
