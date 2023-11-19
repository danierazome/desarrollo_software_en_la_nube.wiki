# Escenario 1 - Upload video, publicar evento en broker y convertir video
Al consumir el api de upload video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion
4. broker
5. convert-video

Recientemente, se ha llevado a cabo un incremento en el número de instancias del servicio de conversión de video en el servidor, pasando de 4 a 6. Esta decisión se fundamenta en la necesidad de optimizar la capacidad de procesamiento y la eficiencia del servicio. Aumentar el número de instancias permite distribuir la carga de trabajo de manera más equitativa, mejorando así la velocidad de conversión de videos y reduciendo posibles cuellos de botella. Este incremento contribuye a mantener un rendimiento óptimo del servicio, incluso en situaciones de alta demanda, asegurando una experiencia fluida para los usuarios finales.

Asimismo, se ha llevado a cabo la escalabilidad del servicio de message broker e email en la nube. Esta decisión se ha tomado con el objetivo de fortalecer la infraestructura frente a fluctuaciones en la demanda y aprovechar las ventajas asociadas con la escalabilidad en la nube. Al escalar estos servicios, se logra una mayor capacidad para gestionar la recepción y distribución de mensajes, así como para el envío de correos electrónicos de manera eficiente y rápida.

Las ventajas de escalar el servicio de message broker e email en la nube incluyen mejoras en la redundancia y la disponibilidad, adaptabilidad a cambios en la carga de trabajo, y la capacidad de gestionar de manera eficiente recursos según las necesidades específicas en tiempo real. Además, la escalabilidad en la nube proporciona flexibilidad para ajustar la capacidad de estos servicios de manera dinámica, optimizando así los costos operativos.

Se realizaron 3 pruebas de carga:
1. Se envian 10 peticiones por segundo en una ventana de tiempo de 10 segundos
2. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
3. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 1 segundo** <br>
**Velocidad mas alta: 53 segundos**

### 10 peticion por segundo
<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/ae818834-db9e-474d-a08c-d6403bb2762d)


* En comparación con la iteración pasada, la escalabilidad con el servicio surte efecto ya que se reducen los tiempos entre pruebas, y tiempos de conexión en las pruebas.
* La respuesta del servidor sigue siendo adecuada, con el "sample time" sugire un rango de tiempo relativamente consistente en las respuestas.
* El tiempo entre pruebas se mantiene constante, indicando una consistencia en el rendimiento del servidor.
* La latencia se nos incrementó un poco, sin embargo aumenta la consistencia y resiliencia del servicio como ya se verá en las demás pruebas.
<br>

<br>

### 25 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/75bdff94-97f8-4c85-bdce-dcd198462961)


* En este caso presrntamos una reducción en los tiempos de latencia con respecto a la entrega anterior, se observa que el tiempo entre pruebas se mantuvo constante. Además de esto se obtuvo estabilidad en todo momento al realizar las pruebas ya que no se recibió ningún error de tipo 500, los cuales comenzaban a aparecer en esta prueba en entregas pasadas; esto nos indica que nuestra estrategia de escalabilidad fue efectiva y nuestro servicio ahora soporta mucha mas carga.

<br>

### 100 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/118dfe81-ae0c-4d0d-b8ce-96ec17749e01)


* En este escenario de prueba, se observa como particularidad un incremento en la latencia en comparación con el escenario de pruebas anterior. Sin embargo, al enviar 100 peticiones por segundo, cada una con una carga de un archivo, se puede afirmar que este aumento de latencia se encuentra dentro del comportamiento esperado. Lo que marca la diferencia con la entrega pasada es la notable mejora en la estabilidad del servicio. En este caso, el sistema demostró una resistencia sólida frente a la prueba de estrés a la que fue sometido, lo cual evidencia la efectividad de la escalabilidad al aumentar de 4 a 6 instancias del servicio de conversión.

<br>

# Escenario 2 - Download video
Al consumir el api de upload video se estan utilizando los siguientes servicios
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

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/3c461af6-34f0-45e3-9d7f-add2f557605a)

- En comparación con el caso anterior, la latencia promedio para la descarga de archivos es de aproximadamente 123 ms, indicando que se puede esperar un rendimiento similar en las pruebas restantes.
- El tiempo entre pruebas también es bajo debido a la latencia.
- Esta prueba refleja que las modificaciones realizadas al servicio han tenido un impacto positivo, ya que se redujeron drásticamente los tiempos entre pruebas y la latencia.

### 25 peticiones por segundo

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/7b070d84-cca2-4210-b12c-41fca9297b8d)

- Con 25 peticiones por segundo, el sistema responde adecuadamente y se incrementa de 2 a 3 las instancias de la aplicación, manteniendo el tiempo entre pruebas y la latencia.
- La latencia y el tiempo entre pruebas se mantienen en alrededor de 125 ms.

### 100 peticiones por segundo

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/9c1c46c8-8bdc-4eef-961a-c45caa647f32)

- La última prueba se realizó con éxito al servicio, desplegando las 4 instancias de la aplicación, lo que indica que la estrategia de escalabilidad está funcionando exitosamente. Incluso el tiempo entre pruebas y la latencia se redujeron a 125 ms.

# Conclusiones Escenario 1 Vs Escenario 2:

- **Diferencia en el Procesamiento:** En el primer escenario, la API está involucrada en la carga y procesamiento de videos, lo que implica operaciones que pueden llevar tiempo. En el segundo escenario, al proporcionar una URL para que el usuario descargue el video, se reducen significativamente los tiempos entre pruebas y la latencia.

- **Carga en el Sistema de Almacenamiento:** La carga de archivos procesados implica acceder al sistema de almacenamiento en la nube. En el primer escenario, la espera para obtener la URL pública del video desde el bucket puede afectar la capacidad de respuesta del sistema en cargas elevadas. En el segundo escenario, al proporcionar una URL, se minimiza la latencia y los tiempos entre pruebas.

- **Capacidad de Almacenamiento y Entrega:** En el segundo escenario, la disponibilidad y el rendimiento del almacenamiento y la entrega de archivos a través de una URL pueden ser críticos. Sin embargo, el enfoque de proporcionar una URL minimiza la latencia y mejora la eficiencia para el usuario al acceder y descargar el video.

- **Gestión Eficiente con Cloud Pub/Sub (Message Broker):** La introducción de Cloud Pub/Sub como servicio de Message Broker ha demostrado ser fundamental para la estabilidad y consistencia del sistema. Al manejar las comunicaciones asíncronas entre los distintos componentes de la aplicación, Cloud Pub/Sub facilita la escalabilidad y la tolerancia a fallas. Este enfoque descentralizado permite una mejor distribución de la carga y asegura que la aplicación responda eficientemente a las variaciones en la demanda. Manejar el procesamiento de mensajes de forma asíncrona mediante Cloud Pub/Sub contribuye significativamente a la consistencia en los resultados de las pruebas de estrés. La capacidad de adaptarse dinámicamente a cambios en la carga de trabajo y proporcionar un canal de comunicación eficiente entre las distintas instancias de la aplicación refuerza la robustez y confiabilidad del servicio.


