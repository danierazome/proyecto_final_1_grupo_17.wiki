# Diseño experimento Disponibilidad.

| **Título del experimento**     |                                                          |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | El objetivo del experimento es implementar una solución que permita garantizar la disponibilidad del sistema **ABCalls** cuando el usuario intente acceder al sistema para consultar sus incidentes desde la plataforma web y móvil, mediante la implementación de un **componente monitor** que se comunique con los distintos microservicios para comprobar su estado. |
| **Resultados esperados**        | Se espera que el servicio del monitor detecte los fallos que se presenten en los microservicios y los comunique en un **99.99%** de las veces. |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Componente **monitor** |
| **Esfuerzo estimado**           | **30 horas estimadas** (10 horas/hombre)                                                            |

# Hipótesis de diseño.

| **Hipótesis de diseño**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Implementar un monitor que se comunique a través de una plataforma de mensajería para revisar el estado de los microservicios para obtener la información de PQRs. |
| **Historia de arquitectura asociada​**        | Como usuario, cuando seleccione la opción de consultar incidente desde la plataforma web y móvil, dado que el sistema opera normalmente, quiero visualizar todos los incidentes que tengo registrados, para consultar su estado y características, esto debe suceder el 99.99% de las veces​ |
| **Nivel de incertidumbre​​**        | Medio – 60%​ | 

# Estilos de Arquitectura  asociados ​al experimento.
| **Estilos de Arquitectura  asociados ​al experimento​**     | **Análisis​ (Atributos de calidad que favorece y desfavorece)​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Microservicios​​**   | Favorece:​​ **Disponibilidad**: El fallo presente en un servicio no necesariamente afecta a todo el sistema. Esto puede aumentar la resistencia a fallos y la disponibilidad del sistema en su conjunto.​​ **Seguridad**: Dado la independencia manejada por los microservicios es posible definir diferentes políticas de seguridad y control de acceso. Desfavorece​​ **Latencia**: La comunicación entre microservicios a través de la red puede introducir latencia adicional comparada con una aplicación monolítica.​​ **Facilidad de pruebas**: La complejidad al probar la interacción entre microservicios puede resultar más compleja. |

# Tácticas de Arquitectura  asociados ​al experimento.
| **Tácticas de Arquitectura  asociados ​al experimento​**     | **Descripción​** |                                                  
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Health Check**   | Se utiliza un componente Monitor que evalua el estado de los microservicios. Esto permite que los microservicios no tengan que preocuparse por controlar su propio estado, ya que el Monitor se encarga de hacerlo por ellos. |

# Listado de componentes (Microservicios) involucrados en el experimento​

| **Listado de componentes (Microservicios) involucrados en el experimento​**     |                                                          |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | El objetivo del experimento es implementar una solución que permita garantizar la disponibilidad del sistema **ABCalls** cuando el usuario intente acceder al sistema para consultar sus incidentes desde la plataforma web y móvil, mediante la implementación de un **componente monitor** que se comunique con los distintos microservicios para comprobar su estado. |
| **Resultados esperados**        | Se espera que el servicio del monitor detecte los fallos que se presenten en los microservicios y los comunique en un **99.99%** de las veces. |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Componente **monitor** |
| **Esfuerzo estimado**           | **30 horas estimadas** (10 horas/hombre)                                                            |