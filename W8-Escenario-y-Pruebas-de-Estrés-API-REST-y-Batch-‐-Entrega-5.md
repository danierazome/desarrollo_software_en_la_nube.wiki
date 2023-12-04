# Escenario 1 - Upload video, publicar evento en broker y convertir video
Al consumir el api de upload video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion
4. broker
5. convert-video

Recientemente, se ha implementado un aumento significativo en el número de instancias del servicio de conversión de video en el servidor, pasando de 4 a 6. Esta decisión estratégica se basa en la necesidad apremiante de optimizar la capacidad de procesamiento y la eficiencia del servicio. En este contexto, **se ha integrado el servicio de Cloud Run de Google Cloud Platform (GCP) para permitir una escalabilidad más dinámica y eficiente.**

**La adopción de Cloud Run** ha permitido desplegar la aplicación en dos regiones diferentes: US Central y US East, aprovechando la capacidad de alta disponibilidad proporcionada por la infraestructura en la nube. Se ha implementado un balanceador de carga para distribuir la carga de trabajo de manera equitativa entre estas regiones, garantizando así una mayor resistencia a posibles interrupciones y mejorando la experiencia general de los usuarios finales.

Adicionalmente, como parte de la estrategia de optimización, se llevaron a cabo pruebas de estrés para **ajustar las instancias máximas y mínimas de cada uno de los servicios.** Estas pruebas permitieron determinar la capacidad óptima necesaria para hacer frente a situaciones de alta demanda y reducir posibles cuellos de botella, mejorando significativamente la velocidad de conversión de videos.

Simultáneamente, se ha extendido la escalabilidad al servicio de message broker e email en la nube, también aprovechando las capacidades de Cloud Run y desplegando estos servicios en las mismas regiones mencionadas. Esta estrategia no solo mejora la redundancia y la disponibilidad, sino que también permite una gestión eficiente de los recursos según las demandas específicas en tiempo real.

Se realizaron 3 pruebas de carga:
1. Se envian 10 peticiones por segundo en una ventana de tiempo de 10 segundos
2. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
3. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 1 segundo** <br>
**Velocidad mas alta: 53 segundos**

### 10 peticiones por segundo
<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/c302d01d-44d5-4810-b03c-43719f7cce1e)


* En comparación con la iteración pasada, la escalabilidad con el servicio surte efecto ya que se reducen los tiempos entre pruebas, y tiempos de conexión en las pruebas.
* La respuesta del servidor sigue siendo adecuada, con el "sample time" sugire un rango de tiempo muy consistente en las respuestas.
* El tiempo entre pruebas se mantiene constante, indicando una consistencia en el rendimiento del servidor.
* **La latencia, en contraste con la iteración pasada se redujo DRASTICAMENTE pasando de 73.5ms en las pruebas anteriores a 1.4ms en promedio para estas pruebas.**
<br>

<br>

### 25 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/422e9472-aa86-415a-9bd5-74c0b0a5cf70)



* En el actual escenario de pruebas, se destaca una mejora exponencial en los tiempos de respuesta del servicio, a diferencia de los escenarios anteriores. Tanto la latencia promedio como los intervalos entre pruebas muestran una notable consistencia, reflejando valores cercanos al primer escenario de prueba de esta semana, con una media de 4.2 ms. Este resultado apunta hacia una conclusión sumamente positiva en relación con nuestra estrategia de pruebas final para el ciclo de trabajo. Vale la pena señalar que, en comparación con la iteración previa, el servicio ha demostrado ser considerablemente más confiable y resistente, habiendo reducido la latencia promedio de 172.7 ms a 4.2 ms.

<br>

### 100 peticiones por segundo

<br>

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/21a76158-438a-4c2b-b497-01129bd8e7a4)


* En el más reciente escenario de prueba, se evidencia el rotundo éxito de nuestra estrategia al lograr una significativa reducción en el tiempo promedio de latencia en comparación con la iteración anterior. Hemos pasado de una media de 320 ms a tan solo 30.93 ms, marcando un logro notable. Aunque los tiempos de latencia difieren ligeramente de los observados en los dos primeros escenarios de esta iteración, se destaca una mejora exponencial en la confiabilidad y disponibilidad del servicio.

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

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/a43892de-74ff-4185-a0fc-07d0546d7802)


- En comparación con el caso anterior, la latencia promedio para la descarga de archivos es de aproximadamente 242ms, indicando que se puede esperar un rendimiento similar en las pruebas restantes.
- El tiempo entre pruebas también es bajo debido a la latencia.
- Esta prueba refleja que las modificaciones realizadas al servicio han tenido un impacto positivo.

### 25 peticiones por segundo

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/3fa58ef9-9bd5-4af5-a733-aa284501303c)

- Con 25 peticiones por segundo, el sistema responde adecuadamente y se incrementa de 2 a 3 las instancias de la aplicación, manteniendo el tiempo entre pruebas y la latencia.
- La latencia y el tiempo entre pruebas se mantienen en alrededor de 245ms.

### 100 peticiones por segundo

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/27511a4f-1618-4c8b-8691-33e95bfa7999)

- La última prueba se realizó con éxito al servicio, desplegando las 4 instancias de la aplicación, lo que indica que la estrategia de escalabilidad está funcionando exitosamente.

# Conclusiones Escenario 1 Vs Escenario 2:

- **Optimización de Procesamiento mediante Cloud Run de GCP:** En el primer escenario, la API asumía la carga y procesamiento de videos, lo que potencialmente generaba operaciones que demandaban tiempo. En contraste, en el segundo escenario, al proporcionar una URL para que el usuario descargue el video, los tiempos entre pruebas y la latencia se han mejorado exponencialmente. Este avance se atribuye a la integración del servicio de Cloud Run de Google Cloud Platform (GCP), permitiendo una ejecución más eficiente y distribuida de las operaciones de procesamiento.

- **Mitigación de Latencia en el Sistema de Almacenamiento:**  La carga de archivos procesados implica acceder al sistema de almacenamiento en la nube. En el primer escenario, la espera para obtener la URL pública del video desde el bucket podría impactar la capacidad de respuesta del sistema, especialmente en cargas elevadas. En el segundo escenario, al proporcionar directamente una URL, se ha logrado minimizar la latencia y los tiempos entre pruebas gracias a la distribución eficiente de operaciones facilitada por Cloud Run.

- **Eficiencia en la Capacidad de Almacenamiento y Entrega:** En el segundo escenario, la disponibilidad y rendimiento del almacenamiento y la entrega de archivos a través de una URL son aspectos críticos. No obstante, el enfoque de proporcionar una URL no solo ha mejorado la eficiencia sino también ha reducido la latencia, permitiendo a los usuarios acceder y descargar los videos de manera más rápida y consistente.

- **Gestión Dinámica y Eficiente con Cloud Pub/Sub (Message Broker):** La incorporación de Cloud Pub/Sub como servicio de Message Broker ha sido esencial para la estabilidad y consistencia del sistema. Al facilitar las comunicaciones asíncronas entre los componentes de la aplicación, Cloud Pub/Sub ha fortalecido la escalabilidad y tolerancia a fallas. Este enfoque descentralizado ha mejorado la distribución de carga y garantiza una respuesta eficiente ante variaciones en la demanda. La gestión asíncrona de mensajes con Cloud Pub/Sub ha contribuido significativamente a la coherencia en los resultados de las pruebas de estrés, adaptándose dinámicamente a cambios en la carga de trabajo y proporcionando un canal de comunicación eficiente entre las instancias de la aplicación.

- **Cloud Run y Balanceador de Carga en GCP:** La implementación de Cloud Run junto con el balanceador de carga en dos regiones diferentes (US Central y US East) ha sido clave para la mejora sustancial en la distribución de carga y la optimización de recursos. La capacidad de ajustar dinámicamente las instancias de servicio, respaldada por la escalabilidad en la nube, ha contribuido a la consistencia y confiabilidad del servicio, incluso en situaciones de alta demanda. Este enfoque ha brindado redundancia, alta disponibilidad y una respuesta eficiente a través de la distribución equitativa de la carga de trabajo entre las regiones especificadas.