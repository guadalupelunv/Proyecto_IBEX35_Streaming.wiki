# 1. Origen de los datos

En este proyecto no utilizamos datos reales del mercado financiero por la dificultad que se presenta al buscar una API que nos de los datos sin demasiadas limitaciones como llamadas, sino que generamos datos sintéticos para simular tanto las cotizaciones bursátiles como las noticias económicas relacionadas con las empresas del IBEX35.

La elección de datos sintéticos nos permite controlar el entorno, experimentar libremente y analizar la relación entre eventos informativos y el comportamiento de las acciones sin depender de fuentes externas.

## 1.1. Cotizaciones bursátiles

Para la generación de las cotizaciones bursátiles usamos un script que se encarga de simular la evolución de los precios de cotización de las mismas 35 empresas del IBEX35. Cada segundo, este script actualiza los precios de todas las compañías aplicando pequeñas variaciones aleatorias (al alza o a la baja), imitando el comportamiento natural del mercado.

Los precios iniciales se han definido dentro del script sacados de Internet en su momento, lo que aporta mayor realismo a la simulación. El script puede configurarse para simular una jornada bursátil completa o duraciones más breves según sea necesario ya que se guarda en una variable los minutos que durará la generación de los datos.

Los datos se publican en un topic de Kafka, llamado ibex35, y contienen el nombre de la empresa, su nuevo precio y una marca de tiempo.

![Datos1](img/points.png)

Vamos a ver el script que usamos y así explicar las partes más importantes y su funcionamiento.

### 1.1.1 Parámetros de configuración

Primero establecemos dos parámetros para la generación de nuestros datos, en este caso los puntos del IBEX35.
- El número de eventos que se generan por segundo
- La duración en minutos de la generación 
Estos parámetros son necesarios para nuestra simulación porque para que sea más realista simulamos que hay cambios en las cotizaciones por segundo y para establecer una duración de la generación como en la bolsa real, aunque en este caso tenemos 60 minutos.

```
TICKS_PER_SECOND = 1
DURATION_MINUTES = 60 
```

### 1.1.2 Puntos iniciales de las empresas

Después declaramos un diccionario con los nombres y precios iniciales de 35 empresas del IBEX 35, los que utilizaremos para ir generando las cotizaciones en adelante. Estos puntos iniciales fueron recopilados de Internet al principio y son datos reales.

```python
acciones = {
    "ACCIONA": 129.6000,
    "ACCIONA ENERGIA": 16.3700,
    "ACERINOX": 10.3400,
    "ACS": 57.2500,
    "AENA": 229.8000,
    "AMADEUS": 70.3200,
    "ARCELORMITTAL": 26.9100,
    "BANCO SANTANDER": 6.3840,
    "BANCO DE SABADELL": 2.5440,
    "BANKINTER": 10.5200,
    "BBVA": 12.4400,
    "CAIXABANK": 6.8540,
    ...
```

### 1.1.3 Función para variar los puntos

Lo siguiente es que esta función recibe un dato de los puntos de una empresa y le aplica una variación aleatoria entre -0.25% y +0.25%. Esto permite simular ligeros movimientos del mercado en cada tick.

```python
def variar_precio(precio):
    variacion = random.uniform(-0.0025, 0.0025)
    return round(precio * (1 + variacion), 4)
```

### 1.1.4 Inicialización del productor Kafka

Después se crea una instancia del productor Kafka:
- bootstrap_servers: IP y puerto del servidor Kafka.
- value_serializer: convierte los datos a formato JSON antes de enviarlos.

```python
producer = KafkaProducer(
    bootstrap_servers='192.168.67.10:9094',
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)
```
### 1.1.5 Generación en bucle

Por último, se calcula la hora de finalización (end_time) en base a la duración configurada.
Se establece un bucle que se ejecuta hasta alcanzar el tiempo límite. En cada iteración, se registra la hora actual y se recorren todas las empresas del IBEX 35.

Para cada una de ellas, se calcula un nuevo precio aplicando una ligera variación aleatoria. El precio actualizado se guarda y se construye un mensaje en formato JSON que incluye el nombre de la empresa, los puntos actualizados y la marca temporal del evento.
Este mensaje es enviado al topic "ibex35", y el proceso se repite una vez por segundo.

```python
end_time = datetime.utcnow() + timedelta(minutes=DURATION_MINUTES)

while datetime.utcnow() < end_time:
    timestamp = datetime.utcnow().strftime("%Y-%m-%d %H:%M:%S")
    for nombre, precio in acciones.items():
        nuevo_precio = variar_precio(precio)
        acciones[nombre] = nuevo_precio
        data = {
            "timestamp": timestamp,
            "company": nombre,
            "points": nuevo_precio
        }
        producer.send('ibex35', value=data)
        print(f"Sent: {data}")
    time.sleep(1 / TICKS_PER_SECOND)
```

## 1.2. Noticias económicas

Para simular el entorno informativo que rodea a las empresas del IBEX35, se ha desarrollado otro script que publica, cada cinco segundos, una noticia ficticia sobre una de las 35 empresas que componen el índice bursátil.

Cada noticia se genera aleatoriamente a partir de tres categorías posibles:

* Positivas, que destacan éxitos financieros o estratégicos.
* Neutras, que informan de hechos sin impacto relevante.
* Negativas, que reflejan problemas, caídas o incertidumbre.

Además, cada titular lleva asociado un valor de "scoring", que representa su posible influencia emocional en el mercado: positiva (de 0.5 a 1.0), neutra (entre -0.2 y 0.2) o negativa (de -1.0 a -0.5).

Las noticias generadas se envían a un topic de Kafka llamado ibex35-news, permitiendo así su ingesta en tiempo real por otras partes del sistema.

![Datos2](img/news.png)

Al igual que los otros datos, vamos a ver el script que usamos explicando las partes más importantes y su funcionamiento.

### 1.2.1 Configuración del intervalo entre noticias

Al igual que en el otro script vamos a necesitar generar los datos con un intervalo, en este caso como son noticias económicas generamos una noticia cada 5 segundos para que vaya rápido pero que sea realista.

```python
INTERVAL_SECONDS = 5
```

### 1.2.2 Listado de empresas

Tendremos que especificar las empresas de las que se van a crear las noticias para poder identificar en que empresa influirá el contenido de la noticia.

```python
empresas = [
    "ACCIONA", "ACCIONA ENERGIA", "ACERINOX", "ACS", "AENA", "AMADEUS", "ARCELORMITTAL",
    "BANCO SANTANDER", "BANCO DE SABADELL", "BANKINTER", "BBVA", "CAIXABANK", "CELLNEX",
    "ENAGAS", "ENDESA", "FERROVIAL SE", "FLUIDRA", "GRIFOLS CL. A", "IAG", "IBERDROLA",
    "INDITEX", "INDRA A", "INMOBILIARIA COLONIAL", "LOGISTA", "MAPFRE", "MERLIN", "NATURGY",
    "PUIG BRANDS", "REDEIA", "REPSOL", "ROVI", "SACYR", "SOLARIA", "TELEFONICA", "UNICAJA"
]
```

### 1.2.3 Plantillas de titulares por tipo de noticia

Se crean tres listas con frases que serán usadas como base para construir noticias, que se dividen en positivas, neutras y negativas y será importante para asignarle la puntuación.

```python
noticias_positivas = [
    "{empresa} registra beneficios récord en el último trimestre.",
    "Las acciones de {empresa} suben tras anunciar una expansión internacional."...

noticias_neutras = [
    "{empresa} mantiene sus previsiones para el próximo trimestre.",
    "Sin cambios significativos en las operaciones de {empresa} según su último informe."...

noticias_negativas = [
    "{empresa} sufre una caída del 10% tras resultados peores de lo esperado.",
    "Problemas regulatorios afectan a {empresa} en varios mercados."...
```

### 1.2.4 Función para generar noticias aleatorias

Ahora se selecciona una empresa aleatoriamente, se elige el tipo de noticia(positiva, neutra y negativa) con sus correspondientes probabilidades. Un vez elegido el tipo, se escoge aleatoriamente un titular de ese tipo y se le aplica un scoring entre los rangos de su tipo:
- Si es positiva, entre 0.3 y 1.
- Si es neutra entre -0.2 y 0.2.
- Si es negativa entre -1 y -0.3.

Con esto finalmente devuelve un diccionario con un timestamp, empresa, contenido de la noticia y el scoring o puntuación.

```python
def generar_noticia():
    empresa = random.choice(empresas)
    tipo = random.choices(["positiva", "neutra", "negativa"], weights=[0.3, 0.4, 0.3])[0]

    if tipo == "positiva":
        contenido = random.choice(noticias_positivas).format(empresa=empresa)
        scoring = round(random.uniform(0.3, 1.0), 2)
    elif tipo == "neutra":
        contenido = random.choice(noticias_neutras).format(empresa=empresa)
        scoring = round(random.uniform(-0.2, 0.2), 2)
    else:
        contenido = random.choice(noticias_negativas).format(empresa=empresa)
        scoring = round(random.uniform(-1.0, -0.3), 2)

    return {
        "timestamp": datetime.utcnow().strftime("%Y-%m-%d %H:%M:%S"),
        "company": empresa,
        "content": contenido,
        "scoring": scoring
    }
```
### 1.2.5 Conexión y envío a Kafka

Se crea un productor Kafka que se conecta al servidor 192.168.67.10:9094 y los mensajes se serializan a JSON para enviarlos correctamente en el topic "ibex35-news".
Además este script ha sido creado para que sea infinito y para pararlo hay que pulsar Ctrl + C.

```python
def main():
    producer = KafkaProducer(
        bootstrap_servers='192.168.67.10:9094',
        value_serializer=lambda v: json.dumps(v).encode('utf-8')
    )
    try:
        while True:
            noticia = generar_noticia()
            producer.send('ibex35-news', value=noticia)
            print(f"Sent: {noticia}")
            time.sleep(INTERVAL_SECONDS)
    except KeyboardInterrupt:
        print("Generador detenido.")
```

Una vez aquí ya estaría explicado toda la generación de nuestros datos sintéticos.
