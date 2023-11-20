# Arquitectura
![Desarrollo_en_la_nube-CONVERT-DES (2)](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124007154/3ab23c43-c909-494b-b578-8d3238b3903a)

## Conclusiónes de Arquitectura
En las presentes imagenes se relacionan No de instancias del app Vs Carga del CPU.
### Mejora en la Estabilidad
La implementación de tácticas de escalado en la nube, mediante la adición de instancias del aplicativo, ha demostrado una mejora significativa en la estabilidad de los sistemas críticos de la aplicación. A diferencia de iteraciones anteriores, donde no se aplicaban estas técnicas de escalado, no se han registrado caídas en el sistema, evidenciando una mayor robustez en el manejo de cargas variables.
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/9e039730-72b7-4799-87f7-454d9bd53d9e)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/7f03c229-3e9f-42b9-9fa5-e3d9a20db501)

_**Imagenes 1 y 2 rendimiento y escalabilidad servicio de api Gateway**_

### Reducción Sustancial de Tiempos de Latencia:
La adopción de estrategias de escalado ha llevado a una disminución considerable en los tiempos de latencia experimentados durante las pruebas. La escalabilidad ha permitido distribuir eficientemente la carga de trabajo entre múltiples instancias, optimizando la capacidad de respuesta del sistema y mejorando la experiencia del usuario.
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/6b1384b2-f9c2-4049-928d-9492099e709e)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/c9e0de66-3a4e-40aa-9096-6230e400a593)

_**Imagenes 3 y 4 rendimiento y escalabilidad servicio de api login**_

### Adaptabilidad a Cargas Variables:
La táctica de escalado en la nube ha demostrado ser altamente adaptable a cargas variables. La capacidad de añadir instancias del aplicativo según la demanda ha resultado en una gestión más eficiente de los recursos, evitando saturaciones y manteniendo un rendimiento consistente incluso en momentos de alta demanda.

### Optimización del Uso de Recursos:
El incremento dinámico de instancias ha contribuido a una mejor optimización de los recursos disponibles. Se ha observado una distribución equitativa de la carga de trabajo, evitando subutilización o sobrecarga de recursos, lo que se traduce en una utilización más eficiente de la infraestructura.
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/9277fa71-d6f3-4434-8191-c175b3872536)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/0fd602e1-9b4d-4409-ad7e-2654e098d856)

_**Imagenes 5 y 6 rendimiento y escalabilidad servicio de api Gateway.**_


### Incremento en la Escalabilidad del Servicio:
La estrategia de añadir instancias automáticamente en respuesta a la carga ha demostrado la escalabilidad efectiva del servicio. Durante las pruebas, donde se partía de dos instancias iniciales, la capacidad del sistema para desplegar automáticamente dos instancias adicionales conforme aumentaba la carga resalta la flexibilidad y eficiencia de esta táctica en entornos cambiantes.
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/c286567a-bd7f-44aa-8cbe-75121b1071e2)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/7d9bd84e-1252-41a4-aea9-4d8dea96491b)

_**Imagenes 7 y 8 rendimiento y escalabilidad servicio de api Manage Conversion.**_

## Consideraciones:
A pesar de los notables beneficios derivados de la implementación de tácticas de escalado en la nube, se ha identificado un desafío significativo relacionado con la inclusión del almacenamiento de videos en un bucket externo. Esta decisión, mientras ofrece ventajas en términos de escalabilidad y administración de recursos, ha introducido un elemento crítico que merece atención particular: la latencia en los procesos, específicamente en la obtención de URLs públicas para acceder a los videos almacenados.

La adopción de este enfoque implica la necesidad de esperar la respuesta del bucket externo antes de obtener la URL pública necesaria para permitir a los usuarios autenticados acceder y descargar el video en el formato seleccionado. Esta operación, aunque fundamental, añade una capa adicional de complejidad al proceso y ha generado un aumento en los tiempos de latencia.

Este incremento en la latencia puede tener ramificaciones importantes en la experiencia del usuario y en la percepción general del rendimiento de la aplicación. Es fundamental reconocer que, si bien la escalabilidad ha mejorado la capacidad general del sistema para manejar cargas de trabajo variables y distribuir eficientemente las tareas entre instancias adicionales, la operación de obtención de URLs públicas se ha convertido en un cuello de botella potencial.