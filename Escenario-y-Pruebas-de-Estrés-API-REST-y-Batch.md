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
![1_user_per_second](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/e5a47370-bd93-4bd4-97d1-b126770b3ed6)


<br>
