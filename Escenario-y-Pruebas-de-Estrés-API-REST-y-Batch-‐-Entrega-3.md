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
1. Se envia 1 peticion por segundo en una ventana de tiempo de 10 segundos
3. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
4. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 6 segundos** <br>
**Velocidad mas alta: 21 segundos**

### 1 peticion por segundo


<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/a477b65c-26b2-4f6e-a3e5-782c4b8119a7)

* A diferencia que el caso pasado, para la descarga de los archivos la latencia promedio es de 6 segundos aproximadamente, lo que nos va dando indicios de que se puede esperar en las pruebas restantes.
* El tiempo entre pruebas tambien es demasiado alto, debido a la latencia.
* Con esta prueba concluimos que se debe incrementar los recursos del servicio en GCP.

<br>

### 25 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/764fcdca-a08d-42b7-abe6-bb1ec2912679)

* Con 25 peticiones por segundo, el sistema deja de responder y procesar archivos para simplemente responder un error; se observa que la latencia promedio se incrementa hasta los 22 segundos.
* El tiempo entre las pruebas realizadas se mantiene constante con el tiempo de latencia para la prueba.
* Aun no se ha caido el servicio, sin embargo se reitera la urgencia de desplegar el servicio en una Vm de GCP con mejores recursos. 

<br>

### 100 peticiones por segundo
<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/b7fa5688-c088-4116-9603-4fb6fdce4404)

* Se realiza la prueba de stress para validar en qué momento el servicio se cae y deja de responder, se observa que la latencia promedio se mantuvo en 21 segundos aproximadamente al igual que el tiempo entre pruebas, sin embargo se observa que en la prueba 871 el sistema dejó de responder esto manifiesta una evidente caida de los servicios.

# Conclusión Escenario 1 Vs Escenario 2:

* **Diferencia en el Procesamiento:** En el primer escenario, la API está involucrada en la carga y procesamiento de videos, lo que generalmente implica una operación que puede llevar tiempo. Sin embargo, una vez que se inicia este proceso, los datos se pueden procesar y almacenar localmente o en la nube. En el segundo escenario, la latencia se produce al descargar archivos ya procesados, lo que generalmente involucra operaciones de lectura desde el almacenamiento, que pueden ser más intensivas en I/O.

* **Carga en el Sistema de Almacenamiento:** Descargar archivos procesados implica un acceso al sistema de almacenamiento (por ejemplo, un sistema de archivos o un servicio de almacenamiento en la nube). Si hay una gran cantidad de solicitudes de descarga concurrentes, el sistema de almacenamiento podría estar bajo una carga significativa, lo que podría resultar en latencias y caídas más constantes.

* **Capacidad de Almacenamiento y Entrega:** En el segundo escenario, la disponibilidad y el rendimiento del almacenamiento y la entrega de archivos pueden ser factores críticos. Si el sistema de almacenamiento subyacente o la red de entrega no están dimensionados adecuadamente, puede haber latencias y caídas más consistentes al descargar archivos, especialmente si hay una alta demanda o congestión en estos componentes.

<br>