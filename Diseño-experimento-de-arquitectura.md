# **1. Diseño experimento Disponibilidad.**

| **Título del experimento**     |  Disponibilidad de consultas de PQRs                                                        |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | El objetivo del experimento es implementar una solución que permita garantizar la disponibilidad del sistema **ABCalls** cuando el usuario intente acceder al sistema para consultar sus incidentes desde la plataforma web y móvil, mediante la implementación de un **componente monitor** que se comunique con los distintos microservicios para comprobar su estado. |
| **Resultados esperados**        | Se espera que el servicio del monitor detecte los fallos que se presenten en los microservicios y los comunique en un **99.99%** de las veces. |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Componente **monitor** |
| **Esfuerzo estimado**           | **30 horas estimadas** (10 horas/hombre)                                                            |

## Hipótesis de diseño.

| **Hipótesis de diseño**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Implementar un monitor que se comunique a través de una plataforma de mensajería para revisar el estado de los microservicios para obtener la información de PQRs. |
| **Historia de arquitectura asociada​**        | Como usuario, cuando seleccione la opción de consultar incidente desde la plataforma web y móvil, dado que el sistema opera normalmente, quiero visualizar todos los incidentes que tengo registrados, para consultar su estado y características, esto debe suceder el 99.99% de las veces​ |
| **Nivel de incertidumbre​​**        | Medio – 60%​ | 

## Estilos de Arquitectura  asociados ​al experimento.
| **Estilos de Arquitectura  asociados ​al experimento​**     | **Análisis​ (Atributos de calidad que favorece y desfavorece)​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Microservicios​​**   | Favorece:​​ **Disponibilidad**: El fallo presente en un servicio no necesariamente afecta a todo el sistema. Esto puede aumentar la resistencia a fallos y la disponibilidad del sistema en su conjunto.​​ **Seguridad**: Dado la independencia manejada por los microservicios es posible definir diferentes políticas de seguridad y control de acceso. Desfavorece​​ **Latencia**: La comunicación entre microservicios a través de la red puede introducir latencia adicional comparada con una aplicación monolítica.​​ **Facilidad de pruebas**: La complejidad al probar la interacción entre microservicios puede resultar más compleja. |

## Tácticas de Arquitectura  asociados ​al experimento.
| **Tácticas de Arquitectura  asociados ​al experimento​**     | **Descripción​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Health Check**   | Se utiliza un componente Monitor que evalua el estado de los microservicios. Esto permite que los microservicios no tengan que preocuparse por controlar su propio estado, ya que el Monitor se encarga de hacerlo por ellos. |

## Listado de componentes (Microservicios) involucrados en el experimento​

|  Microservicio​ | Propósito y comportamiento esperado​  | Tecnología Asociada​  |
|------------|------------|------------|
| User| Debe obtener la información de las PQRs registradas. Debe fallar de manera aleatoria a la par que se monitorea su estado de salud. | Flask-Python|
| PQR | !Debe retornar la información de las PQRs asociadas al usuario. Debe fallar de manera aleatoria a la par que se monitorea su estado de salud. | Flask-Python |
| Monitor| Solicita el estado de salud de cada uno de los microservicios involucrados. Debe detectar las fallas de los microservicios en un 99.99%​ | Flask-Python |
| Broker | Intermediario entre mensajes del monitor y los microservicios.​ | Flask-Python-Celery |                                                    |

## Listado de conectores  involucrados en el experimento​

|   | Comportamiento deseado en el experimento​  | Tecnología Asociada  |
|------------|------------|------------|
| Broker| Comunica el estado de cada uno de los microservicios involucrados al monitor. Debe reportar los mensajes al servicio monitor el 99.99% de las veces.| Redis - Celery​|
| API Gateway | Debe separar comandos y consultas para redirigirlas correctamente al conector de mensajería.​​| Flask-Python |

## Tecnología asociada con el ​experimento​

| **Tecnología asociada con el ​experimento​ (Desarrollo, infraestructura, almacenamiento)​**     |  Justificación                                             |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Lenguajes  de programación​**   | Python |
| **Plataforma de despliegue​**        | Servidores locales​, Azure Cloud |
| **Bases de datos​**         | PostgreSQL, Redis |
| **Herramientas de análisis​** | Excel |
| **Librerías**           | SQLAlchemy, Celery                                                           |
| **Frameworks de desarrollo**           | Flask                                                       |

## Distribución de actividades por integrante

|  Integrante​ | Tareas a realizar​  | Esfuerzo estimado  |
|------------|------------|------------|
| Santiago | Alistamiento del repositorio | 1 hora|
| Andrés | Creación de los microservicios de usuario y PQRs. ​ | 5 horas|
| Daniel| Creación del microservicio monitor.​ |5 horas|
| Daniel| Creación cola de mensajería​ | 5 horas|
| Andrés | Lógica que permite generar fallas y detectarlas​ | 5 horas|
| Santiago | Configuración del ambiente de despliegue​ | 5 horas|
| Santiago | Revisión de las herramientas de análisis e implementación en el experimento​ | 4 horas|


# **2. Diseño experimento Latencia.**

| **Título del experimento**     |  Evaluación de la autenticación y autorización con Redis para reducir la latencia en la consulta de PQRs                                                       |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | El objetivo del experimento es validar si el uso de Redis como base de datos en caché, utilizado para el flujo de autenticación y autorización permite realizar las consultas de PQRs desde la plataforma web y móvil en máximo 3 segundos.|
| **Resultados esperados**        | Se espera que el proceso de autorización y autenticación con Redis junto con la consulta de PQRs por usuario no supere los 3 segundos en el 90% de los casos.​ |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Redis |
| **Esfuerzo estimado**           | **24 horas estimadas** (8 horas/hombre)                                                            |

## Hipótesis de diseño.

| **Hipótesis de diseño**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Componente de autenticación que utiliza Redis antes de consultar los incidentes. El tiempo de respuesta de Redis es crítico para cumplir con el objetivo. |
| **Historia de arquitectura asociada​**        |Como usuario Cuando seleccione la opción de consultar incidente desde la plataforma web y móvil Dado que el sistema opera normalmente Quiero visualizar todos los incidentes que tengo registrados Para consultar su estado y características Esto debe suceder en menos de 3 segundos |
| **Nivel de incertidumbre​​**        | Medio – 50%​ | 

## Estilos de Arquitectura  asociados ​al experimento.
| **Estilos de Arquitectura  asociados ​al experimento​**     | **Análisis​ (Atributos de calidad que favorece y desfavorece)​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Microservicios​​**   | Favorece:​​ **Disponibilidad**: El fallo presente en un servicio no necesariamente afecta a todo el sistema. Esto puede aumentar la resistencia a fallos y la disponibilidad del sistema en su conjunto.​​ **Seguridad**: Dado la independencia manejada por los microservicios es posible definir diferentes políticas de seguridad y control de acceso. Desfavorece​​ **Latencia**: La comunicación entre microservicios a través de la red puede introducir latencia adicional comparada con una aplicación monolítica.​​ **Facilidad de pruebas**: La complejidad al probar la interacción entre microservicios puede resultar más compleja. |
| **Arquitectura basada en eventos.**   | Favorece:​​ **Latencia**: Los componentes van a responder de manera asíncrona, lo que permite una respuesta rápida, debido a que no esperan a que otros eventos finalicen para ejecutarse. **Desacoplamiento**: Permite una mayor flexibilidad y escalabilidad debido a que se están comunicando por eventos. Desfavorece​​ **Consistencia**: Debido a que se presenta el riesgo que los datos no estén sincronizados de inmediato.


## Tácticas de Arquitectura  asociados ​al experimento.
| **Tácticas de Arquitectura  asociados ​al experimento​**     | **Descripción​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Almacenamiento en caché**   | Procesos como la autenticación y autorización son llevados a cabo en todas las solicitudes y se requiere de acceso a un sistema de almacenamiento, se integra una base de datos en memoria para el flujo, comunicándose con los demás microservicios por medio de eventos. |
| **Múltiples instancias de computación**   | Cada instancia de una aplicación corre como un proceso en el sistema operativo, utilizando un núcleo (core) para el procesamiento.  |

## Listado de componentes (Microservicios) involucrados en el experimento​

|  Microservicio​ | Propósito y comportamiento esperado​  | Tecnología Asociada​  |
|------------|------------|------------|
| User| Debe obtener la información de las PQRs registradas.  | Flask-Python|
| PQR | Debe retornar la información de las PQRs asociadas al usuario. Debe devolverlas en máximo 3 segundos. | Flask-Python |
| Autenticación| Debe escuchar los eventos de User, para devolver la autenticación como requisito para consultar las PQR. | Flask-Python-Redis-Celery |
| Api Gateway | Es único punto de entrada de la aplicación back y enruta las peticiones a los componentes solicitados.| Flask-Python |                                                    

## Listado de conectores  involucrados en el experimento​

|   | Comportamiento deseado en el experimento​  | Tecnología Asociada  |
|------------|------------|------------|
| Publish-Suscribe| Los componentes deben publicar eventos a tópicos y suscribirse a tópicos para recibir eventos. Conector de tipo asíncrono.| KAFKA, FLASK, PYTHON, REDIS, CELERY.​|
| Request-Reply | El conector debe procesar la solicitud de manera efectiva, ejecutando las operaciones necesarias. Tras el procesamiento, el conector debe enviar una respuesta precisa y adecuada al solicitante.| REST, HTTP, FLASK Y PYTHON |

## Tecnología asociada con el ​experimento​

| **Tecnología asociada con el ​experimento​ (Desarrollo, infraestructura, almacenamiento)​**     |  Justificación                                             |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Lenguajes  de programación​**   | Python |
| **Plataforma de despliegue​**        | Servidores locales​, Azure Cloud |
| **Bases de datos​**         | PostgreSQL, Redis |
| **Herramientas de análisis​** | Excel |
| **Librerías**           | flask-kafka, SQLAlchemy, python redis, requests, flask request, flask-RESTful, Celery​   |
| **Frameworks de desarrollo**           | Flask  |

## Distribución de actividades por integrante

|  Integrante​ | Tareas a realizar​  | Esfuerzo estimado  |
|------------|------------|------------|
| Santiago | Alistamiento del repositorio | 1 hora|
| Andrés | Creación de los microservicios de usuario y PQRs.​ | 5 horas|
| Daniel| Creación del microservicio de autenticación.​ |3 horas|
| Daniel| Creación cola de mensajería​ | 2 horas|
| Santiago | Configuración del ambiente de despliegue​ | 4 horas|
| Todos | Revisión de las herramientas de análisis e implementación en el experimento​ | 3 horas|

# **3. Diseño experimento Escalabilidad.**

| **Título del experimento**     |  Escalabilidad y Balanceo de Carga en el Registro de PQRs                                                       |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | Evaluar cómo el escalado horizontal y el balanceo de carga afectan la capacidad del sistema ABCall para registrar PQRs con éxito, incluso bajo un alto volumen de peticiones.|
| **Resultados esperados**        | El sistema debe ser capaz de manejar hasta 1000 solicitudes por segundo sin pérdida de datos ni degradación del rendimiento.​ |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Redis <br> - Infraestructura de servidores para escalar de manera horizontal <br> - Balanceador de carga en Azure <br> - Herramienta de monitoreo. |
| **Esfuerzo estimado**           | **30 horas estimadas** (10 horas/hombre)                                                            |

## Hipótesis de diseño.

| **Hipótesis de diseño**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Implementar escalamiento horizontal y balanceador de carga para lograr mantener el rendimiento en el registro de PQRs de usuarios, así el sistema esté bajo un número alto de peticiones. |
| **Historia de arquitectura asociada​**        |Como usuario Cuando registre un PQR desde la plataforma web Dado que el sistema opera de manera sobrecargada Quiero que la PQR se almacene con éxito incluso cuando hay un alto volumen de peticiones Para almacenar el incidente y proceder a solucionarlo Esto debe suceder hasta con 1000 solicitudes/segundo|
| **Nivel de incertidumbre​​**        | Alto – 70%​ | 

## Estilos de Arquitectura  asociados ​al experimento.
| **Estilos de Arquitectura  asociados ​al experimento​**     | **Análisis​ (Atributos de calidad que favorece y desfavorece)​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Microservicios​​**   | Favorece:​​ **Disponibilidad**: El fallo presente en un servicio no necesariamente afecta a todo el sistema. Esto puede aumentar la resistencia a fallos y la disponibilidad del sistema en su conjunto.​​ **Seguridad**: Dado la independencia manejada por los microservicios es posible definir diferentes políticas de seguridad y control de acceso. Desfavorece​​ **Latencia**: La comunicación entre microservicios a través de la red puede introducir latencia adicional comparada con una aplicación monolítica.​​ **Facilidad de pruebas**: La complejidad al probar la interacción entre microservicios puede resultar más compleja. |
| **Arquitectura basada en eventos.**   | Favorece:​​ **Latencia**: Los componentes van a responder de manera asíncrona, lo que permite una respuesta rápida, debido a que no esperan a que otros eventos finalicen para ejecutarse. **Desacoplamiento**: Permite una mayor flexibilidad y escalabilidad debido a que se están comunicando por eventos. Desfavorece​​ **Consistencia**: Debido a que se presenta el riesgo que los datos no estén sincronizados de inmediato. |
| **API Gateway**   | Favorece:​​ **Escalabilidad**: Facilita la distribución de solicitudes entre múltiples instancias mediante la gestión centralizada.
 Desfavorece​​ **Latencia**: Puede introducir latencia adicional debido al procesamiento centralizado de solicitudes.​​|

## Tácticas de Arquitectura  asociados ​al experimento.
| **Tácticas de Arquitectura  asociados ​al experimento​**     | **Descripción​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Almacenamiento en caché**   | Procesos como la autenticación y autorización son llevados a cabo en todas las solicitudes y se requiere de acceso a un sistema de almacenamiento, se integra una base de datos en memoria para el flujo, comunicándose con los demás microservicios por medio de eventos. |
| **Múltiples instancias de computación**   | Cada instancia de una aplicación corre como un proceso en el sistema operativo, utilizando un núcleo (core) para el procesamiento.  |
| **Balanceo de carga**   | Configurar un balanceador de carga en azure para que las solicitudes a los microservicios sean desviadas a instancias saluda bles. |
| **Escalado Horizontal**   | Se debe configurar escalado horizontal para que cada microservicio aumente los recursos de manera independiente y maneje un mayor número de peticiones sin sacrificar el rendimiento. |

## Listado de componentes (Microservicios) involucrados en el experimento​

|  Microservicio​ | Propósito y comportamiento esperado​  | Tecnología Asociada​  |
|------------|------------|------------|
| User| Debe obtener la información de las PQRs registradas.  | Flask-Python|
| PQR | Debe retornar la información de las PQRs asociadas al usuario. Debe devolverlas en máximo 3 segundos. | Flask-Python |
| Autenticación| Debe escuchar los eventos de User, para devolver la autenticación como requisito para consultar las PQR. | Flask-Python-Redis-Celery |
| Api Gateway | Es único punto de entrada de la aplicación back y enruta las peticiones a los componentes solicitados.| Flask-Python |                                                    

## Listado de conectores  involucrados en el experimento​

|   | Comportamiento deseado en el experimento​  | Tecnología Asociada  |
|------------|------------|------------|
| Publish-Suscribe| Los componentes deben publicar eventos a tópicos y suscribirse a tópicos para recibir eventos. Conector de tipo asíncrono.| KAFKA, FLASK, PYTHON, REDIS, CELERY.​|
| Request-Reply | El conector debe procesar la solicitud de manera efectiva, ejecutando las operaciones necesarias. Tras el procesamiento, el conector debe enviar una respuesta precisa y adecuada al solicitante.| REST, HTTP, FLASK Y PYTHON |

## Tecnología asociada con el ​experimento​

| **Tecnología asociada con el ​experimento​ (Desarrollo, infraestructura, almacenamiento)​**     |  Justificación                                             |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Lenguajes  de programación​**   | Python |
| **Plataforma de despliegue​**        | Azure Cloud |
| **Bases de datos​**         | PostgreSQL, Redis |
| **Herramientas de análisis​** | Excel |
| **Librerías**           | flask-kafka, SQLAlchemy, python redis, requests, flask request, flask-RESTful, Celery​   |
| **Frameworks de desarrollo**           | Flask  |

## Distribución de actividades por integrante

|  Integrante​ | Tareas a realizar​  | Esfuerzo estimado  |
|------------|------------|------------|
| Andrés | Alistamiento del repositorio | 1 hora|
| Andrés | Creación de los microservicios de usuario y PQRs.​ | 5 horas|
| Daniel| Creación del microservicio de autenticación.​ |3 horas|
| Daniel| Creación cola de mensajería​ | 2 horas|
| Santiago | Configuración del ambiente de despliegue​ | 3 horas|
| Santiago | Configuración del balanceador de carga​ | 3 horas|
| Todos | Revisión de las herramientas de análisis e implementación en el experimento​ | 3 horas|