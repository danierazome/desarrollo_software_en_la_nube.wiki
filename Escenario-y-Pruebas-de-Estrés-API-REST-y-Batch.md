# Escenario 1 - Upload video, publicar evento en broker y convertir video
Al consumir el api de uploud video se estan utilizando los siguientes servicios
1. Gateway
2. Authorization-server
3. manage-conversion
4. broker
5. convert-video

Se realizaron 4 pruebas de carga:
1. Se envia 1 peticion por segundo en una ventana de tiempo de 10 segundos
2. Se envian 10 peticiones por segundo en una ventana de tiempo de 10 segundos
3. Se envian 25 peticiones por segundo en una ventana de tiempo de 10 segundos
4. Se envian 100 peticiones por segundo en una ventana de tiempo de 10 segundos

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