# Arquitectura
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/98b0f94f-4e43-43d4-8c5c-5e8be07f1c4b)

## Conclusiónes de Arquitectura
Durante la semana 6, se llevaron a cabo significativas mejoras en la arquitectura del sistema, centrándose en la estabilidad y la eficiencia operativa. A continuación, se presentan los aspectos destacados de estas mejoras:
En las presentes imagenes se relacionan No de instancias del app Vs Carga del CPU.
### Incremento en la Estabilidad del Servicio de Manage Conversion:
La implementación de tácticas de escalado en la nube ha demostrado ser altamente efectiva, particularmente en el servicio de Manage Conversion. Se ha logrado una enorme mejora en la estabilidad del servicio al incrementar el número de instancias de 4 a 6. Esta medida ha resultado en un sistema más robusto, capaz de manejar cargas variables con mayor eficacia. A diferencia de iteraciones anteriores, esta ampliación en la capacidad ha eliminado cualquier incidencia de caídas en el sistema, evidenciando una gestión excepcional de cargas variables.

![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/f38ce5b5-66b0-469d-ac0e-5f0593695761)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/a65f7bf0-d522-4902-8f89-e86b17c04aa6)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/09e7aac2-e6b3-4b44-9d22-9eb844b1f00f)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/d55d6927-188b-49c6-b235-101bd857386d)


_**Imagenes 1 y 2 rendimiento y escalabilidad servicio de api Gateway**_<br>
_**Imagenes 3 y 4 rendimiento y escalabilidad servicio de api Man Conversion**_

### Éxito en la Implementación del Pub/Sub Service:
La introducción de un servicio Pub/Sub para gestionar la comunicación entre los servicios de Convert Video y Manage Conversion ha sido todo un éxito. Este enfoque ha permitido una comunicación más eficiente y desacoplada entre los servicios, contribuyendo a la mejora general en la escalabilidad y la coordinación entre componentes del sistema.
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/94e68a87-d0e9-4005-b255-5497a499acf8)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/773ca02e-bb8f-44c3-b93c-52b72324c382)
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/1e4ace57-51e8-4814-9d6d-cf3a107ab957)

_**Imagenes 5, 6 y 7 Pub/Sub Service para las notificaciones de descarga de video via email**_

#### Desacoplamiento Efectivo:

* La implementación de un servicio Pub/Sub ha logrado un desacoplamiento efectivo entre los servicios, permitiendo que operen de manera independiente.
Esto facilita la introducción de cambios o mejoras en uno de los servicios sin afectar directamente al otro, proporcionando flexibilidad y manteniendo un nivel de modularidad deseado en la arquitectura.

#### Escalabilidad y Eficiencia en la Comunicación:

* El servicio Pub/Sub ha demostrado ser altamente escalable, gestionando eficientemente la comunicación entre los servicios incluso durante momentos de alta demanda.
La capacidad de manejar picos de tráfico sin comprometer la velocidad de procesamiento ha mejorado significativamente, asegurando una experiencia de usuario más consistente.

#### Manejo Efectivo de Eventos Asíncronos:

* La naturaleza asincrónica del servicio Pub/Sub ha permitido un manejo más efectivo de eventos, especialmente en situaciones donde la respuesta inmediata no es crítica.
Esto se traduce en una mayor eficiencia operativa, liberando recursos para tareas más críticas y mejorando la capacidad del sistema para manejar operaciones concurrentes.
## Consideraciones:
A pesar de los notables beneficios derivados de la implementación de tácticas de escalado en la nube, se ha identificado un desafío significativo relacionado con la inclusión del almacenamiento de videos en un bucket externo. Esta decisión, mientras ofrece ventajas en términos de escalabilidad y administración de recursos, ha introducido un elemento crítico que merece atención particular: la latencia en los procesos, específicamente en la obtención de URLs públicas para acceder a los videos almacenados.

La adopción de este enfoque implica la necesidad de esperar la respuesta del bucket externo antes de obtener la URL pública necesaria para permitir a los usuarios autenticados acceder y descargar el video en el formato seleccionado. Esta operación, aunque fundamental, añade una capa adicional de complejidad al proceso y ha generado un aumento en los tiempos de latencia.

Este incremento en la latencia puede tener ramificaciones importantes en la experiencia del usuario y en la percepción general del rendimiento de la aplicación. Es fundamental reconocer que, si bien la escalabilidad ha mejorado la capacidad general del sistema para manejar cargas de trabajo variables y distribuir eficientemente las tareas entre instancias adicionales, la operación de obtención de URLs públicas se ha convertido en un cuello de botella potencial.

En resumen, la combinación estratégica de aumentar el número de instancias y la integración del servicio Pub/Sub de GCP ha colocado a nuestro sistema en una posición más robusta y adaptable. Estas mejoras no solo han elevado el rendimiento y la confiabilidad de nuestra aplicación, sino que también han establecido una base sólida para abordar desafíos futuros y adaptarse dinámicamente a las necesidades cambiantes del servicio.

### Video Explicación:
[Video Entrega 4](https://drive.google.com/file/d/1x73cxXbs3XlbofeR0BgPKU3bgzppn6BB/view?usp=sharing)