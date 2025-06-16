# Extra: Creación de Alertas en Grafana
Para poder mejorar la experiencia en nuestro dashboard del Ibex en Grafana, hemos probado a crear Alertas, en este caso la alerta se produce cuando el scoring o sentimiento de las noticias se vuelve negativo. Sin embargo se ha tenido dificultados para poder establecer o localizar de que empresa es la alerta ya que al utilizar la variable de "company" que usábamos nos da error y no deja guardar.

Por lo que vamos a explicar como es que actualmente funciona esta alerta y como se puede mandar a un medio como es Discord en este casa e incluso visualizarse en las propias gráficas del dashboard.

## 1. Crear Punto de Contacto

Para poder enviar las alertas se necesita un medio por donde enviarlas, en este caso hemos elegido Discord por la facilidad, aunque Telegram también es fácil.

Lo primero es que tendremos que ir a nuestro canal de Discord y conseguir la URL Webhook, solo los administradores pueden crear estas URLs, una vez la tengamos, tendremos que ir en Grafana a Alerting > Contact points.

Ahí crearemos un nuevo punto de contacto, donde seleccionamos Discord y pegamos la URL Webhook.

![Alerta](img/alert3.png)

## 2. Crear Alerta

Una vez hecho esto en el menú Alert rules tendremos que crear la alerta, donde especificamos el nombre, y en SQL tendremos que especificar la query, en este caso quiero obtener los scorings.

Debajo de la query, en Alert Condition, especificaremos que de los datos que obstenga se emitirá la alerta cuando el último valor esté por debajo de 0, por lo que significará un scoring negativo.

![Alerta 2](img/alert4.png)

También tendremos que especificar algunas cosas más como la carpeta donde se guardan las alertas y un grupo de alerta el cual creamos y listo.

![Alerta 3](img/alert5.png)

Ahora viene el punto donde especificamos donde se van a enviar las alertas, en este caso especificamos el punto de contacto creado anteriormente de Discord.

![Alerta 4](img/alert6.png)

Por último a configurar de la alerta, habrá que escribir un Summary y Description que aparecerá cuando surja una alerta, además podemos conectarlo a nuestro dashboard, aunque en esta imagen ya está conectado.

![Alerta 5](img/alert7.png)

## 3. Comprobar funcionamiento

Una vez configurado podremos comprobar que funciona, si tenemos todo listo y en funcionamiento podremos ver que las alertas se están ejecutando y comprobando continuamente según el tiempo especificado.

![Alerta6](img/alert2.png)

Además al haberlo unido al panel, podremos ver como se dibujan las líneas cuando ocurren las alarmas y cuando se resuelven.

![Alerta7](img/alert1.png)

Finalmente podemos ver como en Discord aparecen las Alertas con el value del scoring en negativo y la descripción anteriormente configurada.

![Alerta8](img/alertfin.png)

