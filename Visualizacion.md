# 5. Visualización

Una vez almacenados los datos del IBEX 35 en nuestra base de datos PostgreSQL, usamos Grafana para crear dashboards interactivos que nos permiten visualizar y analizar la evolución del mercado bursátil en tiempo real o histórico.
Grafana es una herramienta ideal para esto porque:
- Se conecta directamente a PostgreSQL como fuente de datos.
- Permite construir paneles altamente interactivos y personalizables.
- Podemos aplicar filtros, agrupar por fechas, hacer comparativas y generar alertas.
- La visualización es dinámica: actualiza los gráficos automáticamente si se están insertando nuevos datos.

## 5.1 Grafana
### 5.1.1 Conexión de PostgreSQL con Grafana
Para visualizar estos datos, primero conectamos Grafana a nuestra base de datos PostgreSQL:
Por lo que tendremos que ir a "Configuration > Data Sources" y añadir una nueva fuente de datos del tipo PostgreSQL.
Simplemente tendremos que introducir los siguientes datos:
- IP o hostname del servidor PostgreSQL.
- Nombre de la base de datos..
- Usuario y contraseña del usuario.
Una vez conectada, ya podemos empezar a construir dashboards basados en consultas SQL.

![Datasource2](img/datasource2.png)

### 5.1.2 Construcción del dashboard

Una vez aquí ya podemos crear nuestro dashboard, en mi caso utilizo dos tablas, los puntos del IBEX y las noticias económicas.

Lo primero a comentar es que hemos tenido que establecer una variable para poder ir cambiando los datos de los gráficos por empresa, por lo que tendremos que ir en nuestro Dashboard a Edit > Settings.
En la pestaña Variables podremos establecer las que queramos, en mi caso "company".

![Variable](img/variables.png)

A continuación veremos las consultas y los gráficos que se crean con ellas.

En la primera parte tenemos:
- Evolución del Ibex a través del tiempo
- Puntos actuales
- Apertura, mínimo, máximo y variación

Estas se crean con las siguientes consultas:
```SQL
-- Evolucion por empresa de los puntos
SELECT
  timestamp AS "time",
  points       
FROM
  ibex_points     
WHERE
  $__timeFilter(timestamp) AND company = '$company'
ORDER BY
  timestamp

-- Puntos actuales
SELECT
  points
FROM
  ibex_points
WHERE
  company = '$company'
  AND timestamp = (
    SELECT MAX(timestamp)
    FROM ibex_points
    WHERE company = '$company'
      AND $__timeFilter(timestamp)
  )

-- Apertura, mínimo, máximo y variación
SELECT
  MIN(CASE WHEN rn = 1 THEN points ELSE NULL END) AS "Apertura",
  MIN(points) AS "Mínimo",
  MAX(points) AS "Máximo",
  (MAX(points) - MIN(CASE WHEN rn = 1 THEN points ELSE NULL END)) AS "Variación"
FROM (
  SELECT
    timestamp,
    points,
    ROW_NUMBER() OVER (ORDER BY timestamp ASC) AS rn
  FROM
    ibex_points
  WHERE
    $__timeFilter(timestamp) AND company = '$company'
) AS subquery
```
![Dashboard1](img/dashboard1.png)

También tenemos el apartado de noticias económicas.

En la segunda parte tenemos:
- Evolución del sentimiento de las noticias
- Media de sentimiento
- Primer scoring, mínimo, máximo y variación
- Nº de noticias de cada tipo, positivo, neutro y negativo

Se crean con el siguiente código SQL:

```SQL
-- Evolución de sentimiento de noticias
SELECT
  timestamp AS "time",
  scoring               
FROM
  ibex_news
WHERE
  $__timeFilter(timestamp) AND company = '$company'
ORDER BY
  timestamp

-- Media de sentimiento
SELECT
  AVG(scoring) AS avg_scoring_last_minute
FROM
  ibex_news
WHERE
  company = '$company'
  AND $__timeFilter(timestamp)

-- Primer scoring, mínimo, máximo y variación
SELECT
  MIN(CASE WHEN rn = 1 THEN scoring ELSE NULL END) AS "Primer Scoring",
  MIN(scoring) AS "Mínimo Scoring",
  MAX(scoring) AS "Máximo Scoring",
  (MAX(scoring) - MIN(CASE WHEN rn = 1 THEN scoring ELSE NULL END)) AS "Variación Scoring"
FROM (
  SELECT
    timestamp,
    scoring,
    ROW_NUMBER() OVER (ORDER BY timestamp ASC) AS rn
  FROM
    ibex_news
  WHERE
    $__timeFilter(timestamp) AND company = '$company'
) AS subquery

-- Nº de noticias de cada tipo, positivo, neutro y negativo
SELECT
  SUM(CASE WHEN scoring > 0.1 THEN 1 ELSE 0 END) AS "Positivas",
  SUM(CASE WHEN scoring < -0.1 THEN 1 ELSE 0 END) AS "Negativas",
  SUM(CASE WHEN scoring BETWEEN -0.1 AND 0.1 THEN 1 ELSE 0 END) AS "Neutras"
FROM
  ibex_news
WHERE
  $__timeFilter(timestamp) AND company = '$company'
```
![Dashboard2](img/dashboard2.png)

Por otra parte tenemos la media de sentimiento del Ibex35 con todas las empresas donde podemos ver las que están en negativo, positivo y neutro.

Lo conseguimos con el siguiente código SQL:

```SQL
SELECT
  company,
  AVG(scoring) AS "media_scoring"
FROM
  ibex_news
WHERE
  $__timeFilter(timestamp)
GROUP BY
  company
LIMIT 35
```
![Dashboard3](img/dashboard3.png)

Por último tenemos la correlación de los puntos del Ibex con el scoring de las noticias de manera que sea visible si están correlacionadas, aunque el scoring ha tenido que ser escalado para poder visualizarlo bien, aquí esta su consulta SQL.

```SQL
WITH PointStats AS (
    SELECT
        MIN(points) AS min_puntos,
        MAX(points) AS max_puntos
    FROM
        ibex_points
    WHERE
        $__timeFilter(timestamp) AND company = '$company'
),
RawScoring AS (
    SELECT
        timestamp,
        AVG(scoring) AS avg_scoring
    FROM
        ibex_news
    WHERE
        $__timeFilter(timestamp) AND company = '$company'
    GROUP BY
        timestamp
)
SELECT
    p.timestamp AS "time",
    p.points,
    -- Escalar scoring a la escala de puntos
    (rs.avg_scoring - (-1)) / (1 - (-1)) * (ps.max_puntos - ps.min_puntos) + ps.min_puntos AS "scoring_escalado"
FROM
    ibex_points p
LEFT JOIN
    RawScoring rs ON p.timestamp = rs.timestamp 
CROSS JOIN 
    PointStats ps
WHERE
    $__timeFilter(p.timestamp) AND p.company = '$company'
ORDER BY
    p.timestamp
```
![Dashboard4](img/dashboard4.png)

Como vemos a través de este dashboard podemos obtener el conocimiento e información de como está la situación de una empresa a través de las noticias y su evolución en el tiempo por lo que podemos tomar la desición de como de fiable sería la inversión en estas empresas y tomar desiciones de compra y venta dependiendo de estos datos, cosa que se explicará en la conclusión y Business Intelligence.

## 5.2 Power Bi
También usamos Power Bi para visualizar los datos y sacar insights pero en menor medida.
Para poder obtener los datos de HDFS a Power Bi tendremos que especificar en Obtener Datos, HDFS.

![Obtener datos](img/powerbi1.png)

Al seleccionarlo, tendremos que especificar el servidor y su ruta.

![Power Bi](img/powerbi2.png)

Una vez hecho esto nos dirá que archivos encuentra y podremos transformarlos.

![Datos Power Bi](img/datos.png)

Sin embargo a veces tarda mucho o da error, así que podemos descargarnos los archivos y usarlos desde nuestro anfitrión.

Podremos crear cuadros de mando de manera más sencilla pero puede ser más limitada que en Grafana.

![Visualización Power Bi](img/vispowerbi.png)