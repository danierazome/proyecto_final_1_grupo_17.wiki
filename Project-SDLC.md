# Ciclo de Vida del Desarrollo de Software (SDLC) con GitFlow y Pull Requests

## 1. Planificación

- **Definición de Requisitos**: Reúne y documenta los requisitos del proyecto en función de las necesidades del cliente y las expectativas del equipo.
- **Planificación de Sprints**: Define los objetivos y tareas para los próximos sprints o ciclos de desarrollo.
- **Asignación de Tareas**: Distribuye las tareas entre los miembros del equipo y establece fechas límite.

## 2. Diseño

- **Arquitectura del Sistema**: Diseña la arquitectura del sistema y define los componentes principales.
- **Diseño de la Base de Datos**: Crea el esquema de la base de datos y define las relaciones entre las entidades.
- **Documentación de Diseño**: Documenta el diseño del sistema, incluyendo diagramas y descripciones técnicas.

## 3. Implementación

### Uso de GitFlow

1. **Rama Principal**:
   - **`main`**: Contiene la versión estable y en producción del código.

2. **Rama de Desarrollo**:
   - **`develop`**: Contiene la última versión en desarrollo del código y se actualiza con las características y correcciones de bugs que están en progreso.

3. **Ramas de Funcionalidad**:
   - **`feature/{nombre-de-la-característica}`**: Se crean a partir de `develop` para implementar nuevas funcionalidades. Una vez completadas, se fusionan de vuelta a `develop`.

4. **Ramas de Corrección de Errores**:
   - **`hotfix/{nombre-del-hotfix}`**: Se crean a partir de `main` para solucionar problemas críticos en producción. Una vez corregidos, se fusionan tanto a `main` como a `develop`.

5. **Ramas de Liberación**:
   - **`release/{nombre-de-la-liberación}`**: Se crean a partir de `develop` para preparar una nueva versión para producción. Se realizan pruebas y se ajustan los detalles finales antes de fusionar a `main` y `develop`.

### Proceso de Pull Requests (PRs)

1. **Creación de PR**:
   - Crea un PR para fusionar una rama de funcionalidad, corrección de errores o liberación en `develop` (o `main` para hotfixes). Incluye una descripción detallada de los cambios y las pruebas realizadas.

2. **Revisión de PR**:
   - Solicita la revisión de al menos dos miembros del equipo. Los revisores deben verificar el código, realizar pruebas y asegurarse de que cumpla con los estándares de calidad.

3. **Aprobación de PR**:
   - Una vez aprobados, los PRs se fusionan en la rama correspondiente. Asegúrate de resolver cualquier conflicto antes de la fusión.

4. **Pruebas de Integración**:
   - Ejecuta pruebas de integración para verificar que las nuevas funcionalidades y correcciones no introduzcan problemas en el sistema existente.

## 4. Pruebas

- **Pruebas Unitarias**: Realiza pruebas unitarias para validar que cada componente del sistema funciona correctamente de forma aislada.
- **Pruebas de Integración**: Asegúrate de que los diferentes componentes del sistema funcionen correctamente juntos.
- **Pruebas de Aceptación**: Verifica que el sistema cumple con los requisitos y expectativas del cliente.

## 5. Despliegue

- **Preparación para Producción**: Prepara el código para el despliegue en el entorno de producción. Asegúrate de que se haya completado toda la documentación y las pruebas.
- **Despliegue en Producción**: Realiza el despliegue del código a producción. Monitorea el sistema para identificar posibles problemas.

## 6. Mantenimiento

- **Corrección de Errores**: Soluciona cualquier problema que surja en producción.
- **Actualizaciones y Mejoras**: Realiza actualizaciones y mejoras continuas en el sistema en función de los comentarios del cliente y los cambios en los requisitos.

## 7. Revisión Post-Implementación

- **Revisión de Sprint**: Evalúa el desempeño del sprint y revisa los objetivos alcanzados.
- **Lecciones Aprendidas**: Documenta las lecciones aprendidas y las mejoras para futuros proyectos.
