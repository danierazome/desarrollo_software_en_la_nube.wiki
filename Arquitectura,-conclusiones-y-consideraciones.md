# Arquitectura 

### Modelo de despliegue 

![Desarrollo_en_la_nube-CONVERT-DES](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/79664dec-4ac7-4db4-971c-6b101a09db8a) 

  

# Conclusiones 


1. Se identificaron dos puntos de falla. El más importante es el servicio Gateway dado que es muy propenso a sobrecargarse y en caso de fallar todo el sistema queda indisponible debido a que es la cara de la aplicación. Por otro lado, se encontró que el componente Manage-conversion fue muy susceptible de fallas y presentar deterioro en los tiempos de respuesta cuando presentaba concurrencias altas de peticiones al momento de cargar y descargar un video 

<br>

![CPU utilisation-gateway](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/72423cfe-cd1b-4357-a15e-a5d0bf4840be)

<br>

_**Imagen 1: Uso CPU del componente Gateway**_

<br>

Como se puede observar en la Imagen 1, la carga de trabajo recibida por la VM del componente Gateway alcanzaba con facilidad una tasa de uso del 80%-90% cuando aumentaba las peticiones


<br>

![CPU utilisation-man-conver](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/b10ddfd1-2d3b-4f14-b150-2d4576d744c3)

<br>

_**Imagen 2: Uso CPU del componente Manage-conversion**_

<br>

Como se evidencia en la Imagen 2, la carga de trabajo recibida por la VM del componente Manage-conversion tambien alcanzaba tasas de uso de mas del 80% lo que se vio reflejado en los tiempo de mas de 30 segundos evidenciados en las respuestas de un sistema con una concurrencia de mas de 100 usuarios por segundo

<br>

3. Los componentes del sistema empiezan a presentar tiempos de respuesta muy altos cuando se tiene una concurrencia de más 25 usuarios por segundo, y cuando se alcanzan concurrencias de más de 100 usuarios por segundo los tiempos de respuesta son hasta 30 veces más grandes que la velocidad promedio

4. Uno de los componentes core del sistema, Convert-video presento tasas de uso no tan altas como los servicios mencionados anteriormente (Image 3) pero existe la posibilidad que el uso de recursos de este servicio incremente exponencialmente al momento de subir videos pesados

<br>

![CPU utilisation-convert-video](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/222c5381-6c97-4e9b-aee5-a5b232bee143)


<br>

_**Imagen 3: Uso CPU del componente Convert-video**_

<br>
  

# Consideraciones 

1. Las máquinas virtuales deben poder escalar de forma independiente y automatica dado un aumento en la carga de trabajo  

  

2. Se debe implementar un servicio de load balance con el fin de poder distribuir la carga de trabajo de forma distribuida en todos los componentes activos en el sistema cuando los componentes puedan escalar de forma automatica 


3. Las máquinas virtuales deben tener una tasa máxima de utilización para evitar degradación en los tiempos de respuesta o caídas de las instancias permitiendo así un escalamiento automático al momento de alcanzar las tasas definidas 

4. Se debe implementar herramientas para poder automatizar el despliegue de los componentes dado que se hace de forma manual lo que lleva a que el proceso de despliegue sea lento y suceptible a errores

5. Se podría aumentar la granularidad del componente Manage-conversion para poder distribuir mas eficientemente las cargas de trabajo y escalar de acuerdo a la demanda.