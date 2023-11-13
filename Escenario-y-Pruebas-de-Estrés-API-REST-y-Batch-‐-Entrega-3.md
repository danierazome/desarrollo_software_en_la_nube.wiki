# Escenario 1 - Upload video, publicar evento en broker y convertir video
Al consumir el api de upload video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion
4. broker
5. convert-video

En contraste con la iteración de pruebas anterior, en esta ocasión se ha incorporado la funcionalidad de escalabilidad a los diversos componentes, excluyendo únicamente el servicio de conversión de video y el message_broker, los cuales se tienen previsto integrar en la próxima semana. La implementación de escalabilidad, particularmente en la capa web, introduce ventajas como mejoras en el rendimiento, adaptabilidad a picos de demanda, ahorro de recursos y flexibilidad para la implementación de nuevas funcionalidades. No obstante, se enfrenta a desafíos como la complejidad en la configuración, costos variables y la posibilidad de sobrecargar recursos en situaciones de baja demanda. En comparación, los servicios sin escalabilidad en la nube tradicional ofrecen simplicidad en la configuración, costos más predecibles y menor complejidad operativa, pero pueden presentar limitaciones en picos de demanda, ineficiencias en el uso de recursos y una menor flexibilidad para el crecimiento. La elección entre estas opciones se basa en consideraciones específicas, como la naturaleza del proyecto, la variabilidad en la demanda y las preferencias en la gestión de la infraestructura y los costos.

### Aviso de Modificación en el Servicio de Almacenamiento de Videos:

Queremos informar a nuestros usuarios que hemos realizado una modificación significativa en el servicio de almacenamiento de videos. Anteriormente, los bytes de los videos se almacenaban directamente en nuestra base de datos, pero hemos migrado a un enfoque donde ahora se almacenan en un bucket remoto. Esta actualización tiene el propósito de mejorar la eficiencia y escalabilidad del sistema, permitiéndonos gestionar de manera más efectiva el creciente volumen de datos. Sin embargo, es importante tener en cuenta que esta modificación introduce una leve latencia al proceso de almacenamiento y recuperación de videos. Estamos comprometidos en optimizar continuamente nuestro servicio para ofrecer una experiencia óptima a nuestros usuarios y agradecemos su comprensión durante este proceso de mejora.

Se realizaron 3 pruebas de carga:
1. Se envian 10 peticiones por segundo en una ventana de tiempo de 10 segundos
2. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
3. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 1 segundo** <br>
**Velocidad mas alta: 53 segundos**

### 10 peticion por segundo
<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/2a190fc9-58e0-4b10-ada4-e80305765553)


* A pesar de la estabilidad del servidor durante las solicitudes, se observa un aumento en la latencia debido a la introducción del nuevo servicio de almacenamiento en un bucket remoto.
* La respuesta del servidor sigue siendo adecuada, con el "sample time" sugire un rango de tiempo relativamente consistente en las respuestas.
* El tiempo entre pruebas se mantiene constante, indicando una consistencia en el rendimiento del servidor.
<br>

<br>

### 25 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/22d083fa-f62d-407f-a493-2cca1f6520b6)

* A pesar de la latencia promedio extremadamente alta de 173458 milisegundos, se observa que el tiempo entre pruebas se mantuvo constantemente en 188000 milisegundos en promedio. Esto sugiere que, a pesar de las demoras, el sistema demostró escalabilidad al desplegar automáticamente dos instancias adicionales del aplicativo a medida que se cargaba más carga, destacando la capacidad de adaptación del servicio.

<br>

### 100 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/249a45f6-911b-4acf-9616-9516e2a2c21d)


* En conclusión, durante la prueba de 100 peticiones por segundo utilizando el programa JMeter, se observó que el sistema experimentaba bloqueos, sin proporcionar respuestas y sin avanzar más allá de la prueba número 300. Esta situación sugiere que podría existir una limitación en la configuración del servicio http request, posiblemente careciendo de ajustes adicionales necesarios para manejar eficientemente este tipo de solicitudes con datos de formulario para la carga de videos, incluso cuando estos son relativamente pequeños, pesando menos de 50 megabytes. Se recomienda revisar y ajustar la configuración del servicio para garantizar su capacidad de respuesta y rendimiento adecuados en escenarios de alta demanda como el evaluado en esta prueba.
* Es importante destacar que los altos tiempos de latencia registrados durante la prueba de 100 peticiones por segundo no solo impactaron el rendimiento del sistema, sino que también pueden haber influido en el comportamiento de la herramienta utilizada, en este caso, JMeter. La falta de respuestas y bloqueos observados pueden estar vinculados a los elevados tiempos de latencia, lo que puede afectar la capacidad de la herramienta para gestionar y procesar eficientemente un gran volumen de solicitudes, contribuyendo a la interrupción de las pruebas y limitando la capacidad de obtener resultados significativos. 

<br>

# Escenario 2 - Download video
Al consumir el api de uploud video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion

Se realizaron 3 pruebas de carga:
1. Se envia 10 peticion por segundo en una ventana de tiempo de 10 segundos
3. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
4. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 6 segundos** <br>
**Velocidad mas alta: 21 segundos**

### 10 peticiones por segundo


<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/77f95238-b525-4037-b708-e24ef6c21f5a)


* A diferencia que el caso pasado, para la descarga de los archivos la latencia promedio es de 124 ms aproximadamente, lo que nos va dando indicios de que se puede esperar en las pruebas restantes.
* El tiempo entre pruebas tambien es bastante bajo, debido a la latencia.
* Con esta prueba vemos reflejados que las modificaciones que se realizaron al serivicio surtieron efecto ya que se disminuyó drásticamente los tiempos entre pruebas y de latencia.

<br>

### 25 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/30fc7f03-a79c-4bc6-a57a-1ddb86af4ee2)


* Con 25 peticiones por segundo, el sistema responde adecuadamente y se incrementan de 2 a 3 las instancias del app pero manteniendo el tiempo entre pruebas y la latencia.
* La latencia y el tiempo entre pruebas se mantiene en 124ms aproximadamente.

<br>

### 100 peticiones por segundo
<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/0bdf65d7-9453-4827-b966-0cf93c599cc1)

* Ultima prueba realizada con exito al servicio, se ven desplegadas las 4 instancias del app lo que nos indica que la estrategia de escalabilidad nos está funcionando exitosamente e inclusive el tiempo entre pruebas y la latencia se redujeron a 122 ms.

# Conclusión Escenario 1 Vs Escenario 2:

* **Diferencia en el Procesamiento:** En el primer escenario, la API está involucrada en la carga y procesamiento de videos, lo que generalmente implica una operación que puede llevar tiempo. Sin embargo, una vez que se inicia este proceso, los datos se pueden procesar y almacenar remotamente en un bucket lo que incrementa el tiempo de latencia. En el segundo escenario, al no producirce una descarga automática como tal del video sino una url para que el usuario pueda ingresar y descargar el video; reduce significativamente los tiempos entre pruebas y la latencia.

* **Carga en el Sistema de Almacenamiento:** La carga de archivos procesados implica acceder al sistema de almacenamiento, en este caso, un bucket en un servicio de almacenamiento en la nube. Durante el proceso de carga, se espera que el sistema de almacenamiento responda con la URL pública para acceder al video. Sin embargo, si hay una gran cantidad de solicitudes de subida concurrentes, el sistema de almacenamiento puede experimentar una carga significativa, lo que potencialmente resultaría en latencias y caídas más frecuentes. La introducción de latencia en el primer escenario se relaciona con la espera para obtener la respuesta con la URL pública del video desde el bucket, lo cual puede afectar la capacidad de respuesta del sistema en situaciones de carga elevada.

* **Capacidad de Almacenamiento y Entrega:** En el segundo escenario, la disponibilidad y el rendimiento del almacenamiento y la entrega de archivos a través de una URL proporcionada pueden ser factores críticos. Si el sistema de almacenamiento subyacente o la red de entrega no están dimensionados adecuadamente, podría surgir latencia y caídas más consistentes al acceder a la URL para descargar los archivos, especialmente en situaciones de alta demanda o congestión en estos componentes. Sin embargo, cabe destacar que en este escenario, ya no se realiza la descarga directa del archivo, sino que se proporciona una URL al usuario autenticado. Este enfoque minimiza significativamente la latencia y los tiempos entre pruebas, ya que el usuario puede acceder y descargar el video en el formato deseado de manera más eficiente mediante la URL proporcionada.

<br>