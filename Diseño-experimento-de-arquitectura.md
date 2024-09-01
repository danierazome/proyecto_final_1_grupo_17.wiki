# Diseño experimento Disponibilidad.

| **Título del experimento**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Propósito del experimento**   | El objetivo del experimento es implementar una solución que permita garantizar la disponibilidad del sistema **ABCalls** cuando el usuario intente acceder al sistema para consultar sus incidentes desde la plataforma web y móvil, mediante la implementación de un **componente monitor** que se comunique con los distintos microservicios para comprobar su estado. |
| **Resultados esperados**        | Se espera que el servicio del monitor detecte los fallos que se presenten en los microservicios y los comunique en un **99.99%** de las veces. |
| **Recursos requeridos**         | - Python<br> - Flask<br> - SQLAlchemy<br> - Apache Kafka<br> - Celery<br> - Sistema operativo Windows o Linux |
| **Elementos de arquitectura involucrados** | - Componente **user**<br> - Componente **PQR**<br> - **API Gateway**<br> - Bases de datos de **user**, **PQR**<br> - Componente **monitor** |
| **Esfuerzo estimado**           | **30 horas estimadas** (10 horas/hombre)                                                            |

| **Hipótesis de diseño**     | **Disponibilidad en microservicios**                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Implementar un monitor que se comunique a través de una plataforma de mensajería para revisar el estado de los microservicios para obtener la información de PQRs. |
| **Historia de arquitectura asociada​**        | Como usuario, cuando seleccione la opción de consultar incidente desde la plataforma web y móvil, dado que el sistema opera normalmente, quiero visualizar todos los incidentes que tengo registrados, para consultar su estado y características, esto debe suceder el 99.99% de las veces​ |
| **Nivel de incertidumbre​​**        | Medio – 60%​ | 
