# Latencia

## Tacticas

### Concurrencia

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | L1                                    |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Concurrencia                          |
| Modelo        | Concurrencia                          |

![proyecto_1-L-T-01](https://github.com/user-attachments/assets/83d11fb5-c432-4a5d-95e1-b837293aef72)

<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Concurrencia                                                   | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| Cada instancia de una aplicación será ejecutada como un proceso en el sistema de operativo el cual tendrá disponible un Core para realizar procesamientos. Con el fin de aumentar la cantidad de peticiones que una instancia de una aplicación puede atender en paralelo se crean dos Threads por Core dando la posibilidad de ejecutar más tareas de forma simultánea sacando provecho de toda la unidad de procesamiento asignada.    |

------

### Multiples instancias de computación  

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | L2                                    |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Despliegue                            |
| Modelo        | Despliegue                            |
 
![proyecto_1-L-T-02](https://github.com/user-attachments/assets/0a4b9418-f483-4fa5-a2af-9df51ca8c385)


<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Multiples instancias de computación                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| Cada instancia de una aplicación será ejecutada como un proceso en el sistema de operativo el cual tendrá disponible un Core para realizar procesamientos. Con el fin de aumentar la cantidad de peticiones que una instancia de una aplicación puede atender en paralelo se crean dos Threads por Core dando la posibilidad de ejecutar más tareas de forma simultánea sacando provecho de toda la unidad de procesamiento asignada. |

-----
### Caching

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | L3                                |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Información                           |
| Modelo        | Información                           |


![proyecto_1-L-T-03](https://github.com/user-attachments/assets/f6dcc366-71b0-407d-ac83-b1867f4b7b77)

 
<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Caching                                                        | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
|La autenticación y autorización son procesos que se deben llevar a cabo cada vez que una petición del exterior solicita el uso de un recurso del sistema con el fin de garantizar la confidencialidad e integridad de la información. Debido a que estos procesos se deben llevar a cabo en todas las peticiones y se requiere de acceso a un sistema de almacenamiento se decidió la integración de una base de datos en memoria para este el flujo de autenticación y autorización con el fin de disminuir la latencia que es paso agrega a las peticiones.    |

----
### Priorizar eventos 

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | L4                                |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Despliegue                            |
| Modelo        | Despliegue                            |
 
![proyecto_1-L-T-04](https://github.com/user-attachments/assets/c8c8eb22-ba2a-412f-91ca-4c85cefac80d)

<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Priorizar eventos                                              | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
|Dado que la compañía quiere priorizar el procesamiento de solicitudes de clientes que cumplan con ciertos requisitos se crean dos tópicos donde el destinado para atender las solicitudes de los usuarios importantes para los clientes de la compañía tendrán asignadas más particiones lo que dado la arquitectura de Kafka permite asignar un consumer por particion teniendo así más recursos para procesar las solicitudes de los usuarios importantes.    |

--

## Patrones de Diseño

### CQRS y partició

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | L5                                    |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Funcional                             |
| Modelo        | Componentes                           |
 
![proyecto_1-L-T-05](https://github.com/user-attachments/assets/34fc437c-ec7a-4654-9c37-ab74d28fad30)



<br>

| Patrones de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| CQRS (Command Query responsabily segregation)                  | 
| Partición de tablas                                            |

<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| El core de la compañía se encuentra en los procesamientos realizados por el componente PQR y la información de la base de datos asignada a este. Por este motivo, se aplica el patrón CQRS con el fin de asignar las funciones de CREAR, ACTUALIZAR Y BORRAR y mantener sincronizada la base de datos de lectura la cual tiene la responsabilidad de atender todos los requerimientos de lectura del componente PQR. Aplicando este patrón se disminuye especialmente los tiempos de consulta de información dado que las operaciones DML eventualmente puede llegar a causar degradación en los tiempos de respuesta de la base de datos. Se aplica el patrón de particion de tablas con el fin de asegurar la confidencialidad e integridad de la información creando subtablas por usuario. Esto afecta directamente también la latencia de las consultas, dado que la indexación y búsqueda de información en tablas más pequeñas es más eficiente para el DMS (Database Management System)   |


------------------ 


# Escalabilidad

## Tacticas
### Escalado Horizontal  

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-E1                                |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Despliegue                            |
| Modelo        | Despliegue                            |
 
![proyecto_1-G17-E1](https://github.com/user-attachments/assets/9d41cbee-e1db-40be-959d-064956943050)

<br>

| Tácticas de arquitectura utilizadas para favorecer la Escalabilidad|
| ---                                                            |
| Escalado Horizontal                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| El escalado horizontal implica añadir más instancias de servidores o nodos para distribuir la carga del sistema, en lugar de aumentar los recursos de una sola máquina (escalado vertical). Esta técnica es fundamental para manejar un mayor número de usuarios sin sacrificar el rendimiento, ya que el tráfico y las solicitudes se reparten entre múltiples servidores. Esta estrategia es esencial en ABCall, dado que se espera un crecimiento continuo de usuarios y la necesidad de mantener el servicio disponible sin degradación del rendimiento.|

-----

### Mensajería Asíncrona  

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-E2                                |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Funcional                             |
| Modelo        | Componentes                           |
 
![
![proyecto_1-G17-E2](https://github.com/user-attachments/assets/55214a47-e0a9-4af6-bd1f-f5253b2da8c4)


<br>

| Tácticas de arquitectura utilizadas para favorecer la Escalabilidad|
| ---                                                            |
| Mensajería Asíncrona                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
|La mensajería asíncrona, mediante colas o brokers de mensajes, desacopla los servicios y permite que se comuniquen de manera eficiente sin necesidad de que todas las partes del sistema estén activas o disponibles en tiempo real.<br> * Desacoplamiento y Escalabilidad: Permite que los microservicios envíen y reciban mensajes sin bloquearse entre sí. Esto es ideal para operaciones como el manejo de notificaciones o eventos, que pueden procesarse en segundo plano sin impactar la experiencia del usuario.<br> * Mejor Manejo de Picos de Carga: Al utilizar un sistema de mensajería como Apache Kafka o RabbitMQ, el sistema puede manejar picos de tráfico distribuyendo las tareas a través del tiempo, sin necesidad de sobrecargar el procesamiento en tiempo real.<br>En ABCall, la mensajería asíncrona es fundamental para manejar eventos en tiempo real, como el procesamiento de llamadas o la entrega de notificaciones, sin comprometer el rendimiento de otras funcionalidades.|

-----

### Base de Datos por Microservicio  

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-E3                                |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Informacion                             |
| Modelo        | Entidad - Relacion                           |
 
![proyecto_1-G17-E3](https://github.com/user-attachments/assets/efe342ce-e7fb-403b-9ed5-ccaab29baaf9)

<br>

| Tácticas de arquitectura utilizadas para favorecer la Escalabilidad|
| ---                                                            |
| Base de Datos por Microservicio                             | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| En lugar de centralizar todos los datos en una única base de datos, cada microservicio tendrá su propia base de datos. Esto permite una mayor independencia entre servicios, facilitando el escalado y mejorando el rendimiento del sistema. <br>* Independencia de Escalado: Cada microservicio puede escalar de manera independiente según su carga de trabajo y sus necesidades de almacenamiento, evitando cuellos de botella en una base de datos monolítica. <br>* Aislamiento de Fallos: Si una base de datos falla o se sobrecarga, solo afectará al microservicio asociado, minimizando el impacto en el sistema global.<br>Este enfoque es crucial en ABCall, ya que diferentes servicios, como autenticación, manejo de llamadas o notificaciones, pueden tener diferentes demandas de almacenamiento y rendimiento. |


-----
## Patrones de Diseño

### Arquitectura orientada a eventos

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-PE1                               |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Funcional|
| Modelo        | Componentes|
 
![proyecto_1-G17-PD1](https://github.com/user-attachments/assets/e8ddc890-afbe-4c08-a409-e2ef4f68bbda)


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este patrón |
| ---                                                                                  |
|La arquitectura orientada a eventos se basa en el principio de que las diferentes partes del sistema se comunican a través de eventos. Cuando ocurre un evento, este se publica en un sistema de mensajería, y los servicios interesados en ese evento pueden reaccionar en consecuencia.<br>*Desacoplamiento: Los componentes no están directamente conectados entre sí, sino que se comunican mediante eventos. Esto permite que los servicios evolucionen independientemente sin generar dependencias rígidas.<br>*Escalabilidad: El procesamiento de eventos se puede distribuir entre varios servicios, lo que permite manejar grandes volúmenes de eventos en paralelo.<br>*Resiliencia y Flexibilidad: Los servicios pueden responder a eventos de forma asíncrona, lo que mejora la tolerancia a fallos. Si un servicio está temporalmente inactivo, los eventos pueden almacenarse en una cola y ser procesados una vez que el servicio esté disponible.<br>Para ABCall, una arquitectura orientada a eventos es esencial para el manejo eficiente de operaciones en tiempo real, como el procesamiento de llamadas o notificaciones, sin afectar otras funcionalidades del sistema. Al usar un broker de mensajes como Kafka o RabbitMQ, ABCall podrá procesar grandes volúmenes de eventos y garantizar que las transacciones sean consistentes y resilientes.|


------------------ 

### Diseño por Microservicios

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-PE2                               |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Información|
| Modelo        | Información|
 
![proyecto_1-G17-PD1](https://github.com/user-attachments/assets/00ad8df8-9f2a-4015-868d-abb7601a6c6d)

<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este patrón |
| ---                                                                                  |
|El patrón de microservicios es una arquitectura en la que el sistema se divide en servicios pequeños y autónomos, cada uno responsable de una funcionalidad específica. Estos servicios se comunican entre sí mediante APIs y son independientes en cuanto a su desarrollo, despliegue y escalado.<br>*Escalabilidad Independiente: Cada microservicio puede escalar individualmente según las necesidades específicas de la funcionalidad que ofrece. Por ejemplo, el servicio de autenticación puede escalar de forma diferente al servicio de pqr's.<br>*Despliegue Independiente: Los microservicios se pueden desarrollar, probar y desplegar de manera independiente. Esto reduce el riesgo de afectar otros servicios al hacer cambios o actualizaciones.<br>*Resiliencia y Tolerancia a Fallos: Si un microservicio falla, los otros servicios pueden continuar operando, mejorando la disponibilidad del sistema en su conjunto.<br>En el caso de ABCall, los microservicios permiten modularizar funcionalidades críticas como la gestión de PQRs, la integración con sistemas de pago y el manejo de llamadas. Esto facilita el crecimiento del sistema sin comprometer su rendimiento ni disponibilidad.|


------------------ 


# Disponibilidad
## Tacticas
### Balanceo de Carga 

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-D1                                |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Funcional                            |
| Modelo        | Componentes                            |
 
![proyecto_1-G17-D1](https://github.com/user-attachments/assets/aa79fe7b-ccab-4d2e-ad82-270ad33eccc6)

<br>

| Tácticas de arquitectura utilizadas para favorecer la Escalabilidad|
| ---                                                            |
| Balanceo de Carga                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| El balanceo de carga es una técnica que distribuye el tráfico entrante entre múltiples instancias de servidores o microservicios. Esto asegura que ninguna instancia se vea sobrecargada y que, en caso de que una instancia falle, las solicitudes puedan ser redirigidas a otras que estén en funcionamiento.<br>mplementar un balanceador de carga en Azure para gestionar el tráfico que se dirige a los microservicios de ABCall. Al distribuir las solicitudes entre varias instancias, se previene la saturación de cualquier componente individual y se garantiza que el sistema continúe funcionando si una instancia falla.<br>Esta técnica aumenta la disponibilidad al eliminar puntos únicos de fallo, dado que el balanceador puede desviar el tráfico a instancias saludables. También mejora el rendimiento al distribuir de manera uniforme la carga de trabajo, asegurando que todas las instancias funcionen de manera eficiente.|

-----

### Despliegues Azules-Verdes 

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-D2                                |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Informacion                            |
| Modelo        | Informacion                            |
 
![proyecto_1-G17-D2](https://github.com/user-attachments/assets/8d9ebb79-86ec-4527-bd03-e23afeb15a23)

<br>

| Tácticas de arquitectura utilizadas para favorecer la Escalabilidad|
| ---                                                            |
| Despliegues Azules-Verdes                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| El despliegue azul-verde implica tener dos entornos de producción. Uno es el que está activo (azul), mientras que el otro (verde) permanece como respaldo. Cuando se realiza una actualización del sistema, se despliega en el entorno inactivo. Si todo funciona correctamente, el tráfico se redirige al entorno verde sin interrumpir el servicio.<br>En ABCall, los despliegues azules-verdes permitirán realizar actualizaciones de software sin tiempo de inactividad. Se puede actualizar el sistema en el entorno verde mientras el azul sigue funcionando. Una vez validado el nuevo entorno, todo el tráfico de los usuarios se dirige al entorno actualizado, asegurando una transición sin interrupciones.<br>Esta técnica elimina las interrupciones durante las actualizaciones, lo que garantiza la disponibilidad continua del sistema. En caso de problemas con la actualización, el tráfico se puede redirigir de vuelta al entorno anterior de manera rápida.|

-----

## Patrones de Diseño
### Arquitectura orientada a eventos

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | G17-PD1                               |
| Proyecto      | ABCall                                |
| Elaboración   | Santiago Sierra                       |
| Vista         | Funcional|
| Modelo        | Componentes|
 
![proyecto_1-G17-PD1](https://github.com/user-attachments/assets/a15a5f8e-6718-4823-9275-d24f350dd8f5)


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este patrón |
| ---                                                                                  |
| El patrón de Health Check implica realizar verificaciones periódicas del estado de los servicios y componentes críticos del sistema. Estas verificaciones de salud son vitales para detectar problemas antes de que afecten a los usuarios finales.<br>Se implementarán health checks para todos los microservicios y las bases de datos. Estos checks monitorearán la disponibilidad, latencia, y uso de recursos de cada componente. Si se detecta algún problema, el sistema puede tomar medidas proactivas, como reiniciar servicios o redirigir el tráfico a instancias saludables.<br>Los health checks garantizan que los problemas de disponibilidad se detecten y resuelvan rápidamente. Al monitorear continuamente el estado de los componentes, se pueden evitar fallos críticos que afecten la experiencia del usuario. Además, esta verificación continua facilita la integración con otros mecanismos de recuperación automática, como el balanceo de carga o los failovers automáticos.|


------------------ 
