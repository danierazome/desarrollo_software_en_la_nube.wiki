# Escenario 1 - Upload video, publicar evento en broker y convertir video
Al consumir el api de upload video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion
4. broker
5. convert-video

Se realizaron 3 pruebas de carga:
1. Se envia 1 peticion por segundo en una ventana de tiempo de 10 segundos
2. Se envian 10 peticiones por segundo en una ventana de tiempo de 10 segundos
3. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
4. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

**Velocidad promedio de respuesta: 1 segundo** <br>
**Velocidad mas alta: 53 segundos**

### 1 peticion por segundo
<br>

![1_user_per_second](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/2b496a93-3a20-4154-be51-0f721fba81a0)

* La latencia en esta prueba se mantuvo estable, la cual en promedio fue: 988ms
* El hecho de que el "sample time" no suba más allá de 1037 milisegundos por solicitud sugiere que la respuesta de las solicitudes se mantiene dentro de un rango de tiempo relativamente consistente.
* El servidor responde adecuadamente a la carga suministrada.
<br>

### 10 peticiones por segundo
<br>


![10_user_per_second](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/da23b905-8ab9-4e44-a4c3-6e7f003bb076)

* Se puede observar que la latencia media subió pero aún se mantiene en un márgen aceptable bajo los parametros con los que se creó el servidor en GCP.
* Los tiempos entre muestras también se mantienen estables para este experimento, lo que nos indica que el servidor está realizando las consultas API en el tiempo esperado.
* El servidor responde adecuadamente a la carga suministrada.

<br>

### 25 peticiones por segundo

<br>

![25_user_per_second](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/cc1704cd-d65e-4464-ba59-62d875865119)

* Se puede observar que para este caso se comienza a afectar el rendimiento, esto se puede observar en el promedio de tiempo de latencia que subió hasta 6945.
* En este experimento los tiempos entre muestas ya comienzan a tener una gran variación los unos de los otros, en lo que se ve manifestado en los tiempos de latencia mas altos.
* El sistema con este experimento ya presenta demoras de 7s aproximadamente haciendo la carga de los archivos lo que nos indica que debemos subir el procesamiento de la maquina virtual en GCP; sin embargo queda un ultimo experimento que realizar.

<br>

### 100 peticiones por segundo

<br>

![100_user_per_second](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/80f52207-6c71-4dea-bfd8-1f4236282e6b)

* En este experimento de carga vemos que el sistema responde, sin embargo no de la forma adecuada ya que los tiempos de latencia se incrementan hasta los 53Segundos aproximadamente, lo que no hace eficiente el sistema bajo ninguna circunstancia.
* Los tiempos entre pruebas se ven afectados de igual manera por la latencia. 
* Si se desea que el sistema responda con tiempos de latencia bajos para esta cantidad de usuarios en simultaneo; se debe escalar el servicio en GCP.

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