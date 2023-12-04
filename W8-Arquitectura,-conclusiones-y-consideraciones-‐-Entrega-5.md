# Arquitectura
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/3db1f37f-af6c-4ea3-a150-3b8be17646bc)


## Conclusiónes de Arquitectura
Durante la semana 7 y 8, se llevaron a cabo significativas mejoras en la arquitectura del sistema, centrándose en la estabilidad, la eficiencia operativa y la escalabilidad de los servicios. A continuación, se presentan los aspectos destacados de estas mejoras:
En las siguientes imagenes se presentan los datos de cada uno de los servicios administrados con CloudRun en el mismo lapso de tiempo al momento de realizar las pruebas de estrés.
### Comportamiento API Gateway (USEast) Vs (USCentral):
#### Container memory utilisation
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/f0bd89c1-a354-4dbd-bb7b-15ae515a6dd4)
_**Imagen 1 Container memory utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/08889ad4-77cb-471c-b23a-dcf66129104b)
_**Imagen 2 Container memory utilisation US Central**_<br>
#### Container CPU utilisation
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/3b37c680-50a6-4d33-8f96-22ad2b86eb55)
_**Imagen 3 Container CPU utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/46af92f1-677d-4ea8-8e22-f1a740a2401c)
_**Imagen 4 Container CPU utilisation US Central**_<br>
#### Container Instance count:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/2cc90fe3-3bff-4850-94f7-5a686eb62ecd)
_**Imagen 5 Container Instance Count US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/923b091e-e397-424a-bd03-289680efe468)
_**Imagen 6 Container Instance Count US Central**_<hr>
* La implementación de la táctica de arquitectura, junto con el balanceador de carga, ha demostrado ser efectiva en el servicio Gateway, a pesar de las disparidades en la carga de trabajo entre las regiones US East y US Central. A través de una evaluación detallada, se puede concluir que la estrategia diseñada está cumpliendo con éxito sus objetivos. La arquitectura basada en la implementación de reglas específicas para las instancias del contenedor en Cloud Run ha permitido una distribución eficiente de la carga de trabajo, incluso cuando hay una diferencia notable en la demanda entre las regiones mencionadas. Aunque el servicio desplegado en US Central está experimentando una carga de trabajo más intensa en comparación con su contraparte en US East, esto se atribuye a las reglas específicas y ajustes implementados en Cloud Run para cada instancia del contenedor y que se pudo mantener estable desplegando únicamente 2 instancias del servicio.


### Comportamiento servicio Manage-Conversion (USEast vs USCentral)
#### Container Memory Utilisation:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/093ddf75-41db-48e7-bb26-2a7833f51197)
_**Imagen 7 Container memory utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/97f686cd-9f28-4018-bdf4-107bd59c58ca)
_**Imagen 8 Container memory utilisation US Central**_<br>
#### Container CPU Utilisation:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/d97c137b-9151-4ba8-a74e-b893adc2f0fc)
_**Imagen 9 Container CPU utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/e83a14c5-3ae5-4ad2-9b65-9481327494c4)
_**Imagen 10 Container CPU utilisation US Central**_<br>
#### Container Instance count:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/f599b70b-948b-4093-bc77-42efabe52239)
_**Imagen 11 Container Instance Count US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/8d676cc6-6c82-4f51-8e3f-8d71696f2af4)
_**Imagen 12 Container Instance Count US Central**_<hr>
* El desempeño vital del balanceador de carga se evidencia al garantizar una distribución equitativa de la carga, lo que sostiene la estabilidad y eficiencia del servicio Manage-Conversion. La adaptabilidad dinámica facilitada por Cloud Run ha posibilitado que las reglas específicas implementadas respondan con eficacia a las fluctuaciones en la carga de trabajo, optimizando el rendimiento tanto en la región US East como en US Central. Este mecanismo ha demostrado ser esencial para mantener la coherencia operativa del servicio Manage-Conversion, incluso frente a disparidades notables en la demanda entre las regiones. La sinergia entre el balanceador de carga y las capacidades de Cloud Run se traduce en una gestión proactiva de la carga, asegurando una experiencia constante para los usuarios finales y reforzando la confiabilidad del servicio en entornos dinámicos de la nube. En síntesis, esta combinación estratégica ha consolidado la capacidad del sistema para adaptarse y mantener un rendimiento óptimo, cimentando así la eficacia global del servicio Manage-Conversion.

### Comportamiento servicio Convert-Video (USEast vs USCentral)
#### Container Memory Utilisation:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/f8d7cecb-6f82-4c91-82cc-12e5426ef362)
_**Imagen 13 Container memory utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/0a70f3f3-d1af-411f-b700-4884028e1716)
_**Imagen 14 Container memory utilisation US Central**_<br>
#### Container CPU Utilisation:
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/455127b4-34a6-46e9-94da-00899e38888e)
_**Imagen 15 Container CPU utilisation US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/5b3956c3-8aaf-4e7b-9711-b0587a56b120)
_**Imagen 16 Container CPU utilisation US Central**_<br>
#### Container Instance count
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/7c1bb212-feab-4278-af1f-76f65e6aab44)
_**Imagen 17 Container Instance Count US East**_<hr>
![image](https://github.com/danierazome/desarrollo_software_en_la_nube/assets/124454549/11a258af-c730-4ec4-959c-b448cb657535)
_**Imagen 18 Container Instance Count US Central**_<hr>

* El servicio Convert-Video ha experimentado una notable mejora, respaldada por los resultados evidenciados en las pruebas de estrés. La reducción exponencial de los tiempos de latencia, claramente observada durante estas pruebas, señala un avance significativo en la eficiencia y capacidad de respuesta del servicio. Estos resultados indican que las optimizaciones implementadas, ya sea a nivel de infraestructura, gestión de carga o configuración específica de servicios, han contribuido positivamente a la calidad y rendimiento del servicio Convert-Video. Esta mejora no solo se traduce en tiempos de procesamiento más rápidos, sino también en una experiencia más fluida y consistente para los usuarios finales, fortaleciendo así la posición del servicio en términos de confiabilidad y eficacia.

## Comentarios Finales y Conclusiones:
El viaje desde el despliegue local hasta la implementación avanzada en dos zonas horarias de Estados Unidos utilizando Google Cloud Platform (GCP) ha sido una travesía de optimización, escalabilidad y mejora continua para nuestro aplicativo. Comenzamos con el despliegue local de servicios, lo cual proporcionó una base para el desarrollo y las pruebas iniciales. Sin embargo, para alcanzar niveles óptimos de rendimiento, escalamos nuestra arquitectura hacia la nube.

La adopción de GCP fue un punto de inflexión clave. Implementamos Cloud Run para contenedores, aprovechando la escalabilidad inherente y la capacidad de ajuste dinámico de recursos. La introducción de balanceadores de carga desempeñó un papel fundamental al distribuir la carga de manera equitativa entre las regiones de US East y US Central, asegurando alta disponibilidad y redundancia.

Las pruebas de estrés fueron esenciales en este viaje de mejora continua. Nos proporcionaron información valiosa para ajustar parámetros clave y dimensionar adecuadamente nuestras instancias de servicio. La optimización de los tiempos de respuesta y la reducción exponencial de la latencia fueron logros notables, validando la efectividad de nuestras decisiones arquitectónicas y estrategias de implementación.

La inclusión del servicio Pub/Sub de GCP fue una elección estratégica que agregó una capa adicional de robustez a nuestra arquitectura. Cloud Pub/Sub no solo facilitó la gestión eficiente y asíncrona de mensajes entre componentes, sino que también contribuyó significativamente a la escalabilidad y tolerancia a fallos. Esta capacidad de adaptarse dinámicamente a cambios en la carga de trabajo, junto con la eficiente distribución de mensajes, se tradujo en una mejora notable en la consistencia de los resultados, reforzando la confiabilidad del servicio.

En resumen, hemos evolucionado desde un despliegue local hasta una arquitectura cloud avanzada, aprovechando las capacidades de GCP para optimizar la escalabilidad, disponibilidad y eficiencia del aplicativo. Las pruebas de estrés han sido un componente esencial para esta evolución, permitiéndonos afinar y perfeccionar nuestra arquitectura. Con Cloud Run, balanceadores de carga y servicios Pub/Sub, hemos construido una infraestructura sólida y adaptable, garantizando un rendimiento excepcional incluso en situaciones de alta demanda. Este viaje ha sido un testimonio de la importancia de la agilidad y la iteración continua en la implementación de servicios en la nube.

### Video Explicación:
[Video Entrega 4](https://drive.google.com/file/d/1x73cxXbs3XlbofeR0BgPKU3bgzppn6BB/view?usp=sharing)