# Arquitectura 

### Modelo de despliegue 

![Desarrollo_en_la_nube-CONVERT-DES](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/79664dec-4ac7-4db4-971c-6b101a09db8a) 

  

# Conclusiones 


1. Se identificaron dos puntos de falla. El más importante es el servicio Gateway dado que es muy propenso a sobrecargarse y en caso de fallar todo el sistema queda indisponible debido a que es la cara de la aplicación. Por otro lado, se encontró que el componente Manage-conversion fue muy susceptible de fallas y presentar deterioro en los tiempos de respuesta cuando presentaba concurrencias altas de peticiones al momento de cargar y descargar un video 

3. Los componentes del sistema empiezan a presentar tiempos de respuesta muy altos cuando se tiene una concurrencia de más 25 usuarios por segundo, y cuando se alcanzan concurrencias de más de 100 usuarios por segundo los tiempos de respuesta son hasta 30 veces más grandes que la velocidad promedio 

  

# Consideraciones 

1. Las máquinas virtuales deben poder escalar de forma independiente y automatica dado un aumento en la carga de trabajo  

  

2. Se debe implementar un servicio de load balance con el fin de poder distribuir la carga de trabajo de forma distribuida en todos los componentes activos en el sistema  


3. Las máquinas virtuales deben tener una tasa máxima de utilización para evitar caídas de las instancias y permitir un escalamiento automático al momento de alcanzar la tasa definida 