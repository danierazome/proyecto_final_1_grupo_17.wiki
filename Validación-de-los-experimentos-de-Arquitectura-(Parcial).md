# **Conclusiones del Experimento**

## **1. Disponibilidad**

### **Validación de la Hipótesis**
Se logró validar la hipótesis del experimento de disponibilidad mediante la construcción y despliegue de un microservicio (MS) para la gestión de usuarios en una máquina virtual (VM) de Azure. Este microservicio cuenta con un endpoint `/health`, que es el punto clave para monitorear la disponibilidad del servicio. Además, se diseñó e implementó toda la infraestructura necesaria para alojar el servicio, incluyendo un **API Gateway** con balanceador de carga.

![image](https://github.com/user-attachments/assets/3cc07586-d3b7-4c30-81e6-b06890727f3b)<br>
Imagen1 - Endpoint HealthCheck<br>
![image](https://github.com/user-attachments/assets/5eb4a375-ee39-404a-9bc2-052a73a2ac2c)<br>
Imagen2 - Repositorios de las imagenes para microservicios creados<br>

El monitoreo se realiza a través de una sonda configurada en el servicio de **Azure Monitor**, que permite enviar notificaciones por correo electrónico si se detectan fallas en el endpoint o cuando el servicio se recupera. Esta configuración asegura que el sistema notifique oportunamente cualquier interrupción del servicio, validando así la disponibilidad esperada.

![image](https://github.com/user-attachments/assets/16186c88-2032-48c2-8c27-0cab88d81daa)<br>
Imagen3 - Configuración del monitoreo usando load balancer<br>

![image](https://github.com/user-attachments/assets/c35ee8b5-d5e3-4b32-8a55-c4b3e1f1ca51)<br>
Imagen4 - Métricas para monitorear el servicio health check<br>

![image](https://github.com/user-attachments/assets/6af2269d-f8a6-414f-bcc0-6c116cac39d3)<br>
Imagen5 - Envío automático de alerta al correo.<br>

### **Conclusión General**
La configuración y el despliegue de la sonda de monitoreo en Azure demuestran que el sistema tiene una alta capacidad para detectar caídas del servicio y reaccionar a las mismas. La infraestructura de balanceo de carga asegura que el sistema esté disponible incluso cuando se monitorean múltiples instancias del microservicio.

---

## **2. Escalabilidad**

### **Validación de la Hipótesis**
Se validó la hipótesis de escalabilidad utilizando **Virtual Machine Scale Sets (VMSS)** en Azure, permitiendo aplicar reglas de autoescalado basadas en la carga de la CPU. Para este experimento, se definieron dos reglas:
- **Escalado "out"**: Cuando el uso de la CPU supera el 50%, se añade una nueva instancia.
- **Escalado "in"**: Cuando el uso de la CPU baja del 20%, se elimina una instancia.

![image](https://github.com/user-attachments/assets/47e85a8c-ffc3-47fc-84dc-60684104645d)<br>
Imagen6 - Reglas para el escalado automático<br>

El grupo de escalabilidad fue configurado dentro del **API Gateway** con balanceador de carga. Para validar la configuración, se utilizó **JMeter** para generar pruebas de carga. Se observó que una única instancia **Standard_B1s** era capaz de manejar el flujo propuesto, pero el grupo de autoescalado se implementó para soportar un aumento en la demanda, confirmando la validez de la hipótesis.

![image](https://github.com/user-attachments/assets/133348f8-09e9-4c8e-bdc6-6ba0cdc0961f)<br>
Imagen7 - Configuración de los backend pools del experimento para el load balancer<br>

![Image](https://github.com/user-attachments/assets/dc96ccf7-66aa-414b-ae96-0c60458928bf)<br>
Imagen8 - Grafica de uso CPU del servicio<br>

![Image](https://github.com/user-attachments/assets/271b8976-e276-4afd-ab94-0df87664c572)
Imagen9 - Despliegue automatico de VMSS al pasar el 50% de CPU

### **Conclusión General**
El uso de VMSS en conjunto con reglas de autoescalado y un balanceador de carga permitió validar la escalabilidad del sistema. El sistema pudo manejar adecuadamente la carga sin sobrecargarse (Sin activar la regla de balanceo de carga), lo que asegura su capacidad para gestionar picos de tráfico de forma eficiente.
![image](https://github.com/user-attachments/assets/987d6e39-eceb-49b1-aee3-3513442aa547)
Imagen10 - Pruebas JMETER del servicio