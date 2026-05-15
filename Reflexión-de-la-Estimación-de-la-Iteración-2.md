
Durante la segunda iteración del proyecto realizamos la estimación de las historias de usuario de la misma manera que en la primera iteración, utilizando una aproximación basada en complejidad técnica, dependencias y esfuerzo esperado de implementación.

El equipo mantuvo los riesgos identificados en la primera iteración:

- Integración con servicios remotos
- Navegación entre pantallas
- Manejo de estado en Compose
- Implementación de pruebas automatizadas
- Sincronización del trabajo entre integrantes

Nuevamente las estimaciones realizadas permitió al equipo completar en su totalidad las tareas planificadas para esta iteración dentro del tiempo esperado. Para esta iteración los conflictos fueron resueltos sin mayor complejidad y no se requirió esfuerzo adicional. 

También se identificó que tareas aparentemente pequeñas, como ajustes de UI o pruebas E2E, podían consumir más tiempo debido a dependencias técnicas y problemas de sincronización entre componentes.

Como aprendizaje principal, el equipo concluyó que:

- Ejecutar los escenarios varias veces y en diferentes versiones de Android
- Mergear las ramas a main tan pronto se tenga la aprobación para evitar retrocesos

Para futuras iteraciones se decidió:

- Cada desarrollador se compromete a hacer varias ejecuciones de las pruebas que realice con el fin de evitar errores al acumular data repetida o requerir scroll.
- Ajustar los tests para que generen o inserten más de un record y tener siempre presente que el volumen de la data va a crecer.
- Agregar a todo el equipo como revisor para que cada uno de los miembros sea notificado via correo.
- Seguir publicando los PRs en Slack.
- Estar atentos a los canales de comunicación tanto para aprobar PRs como para saber cuando su propio PR tiene las 3 aprobaciones requeridas y proceder a completarlo.