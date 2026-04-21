La estrategia prioriza pruebas unitarias, de integración y E2E sobre las historias HU01, HU02, HU03, HU07 y HU08. La automatización de interfaz se implementará con Compose Testing sobre Android Instrumentation, complementada con Espresso únicamente cuando se requiera interoperabilidad con vistas no-Compose o validación de Intents.

## Aplicación bajo pruebas

VinilosApp es una aplicación Android nativa orientada a la consulta de álbumes, artistas y detalles asociados, así como al registro de nuevos álbumes y la asociación de tracks con un álbum existente. La aplicación consume una API REST de Vinilos y utiliza Jetpack Compose para la capa de interfaz.

## Funcionalidades cubiertas en la iteración 1 

* HU01 – Consultar catálogo de álbumes. 
* HU02 – Consultar la información detallada de un álbum.
* HU03 – Consultar el listado de artistas.
* HU07 – Crear álbum.
* HU08 – Asociar tracks con un álbum.

## Arquitectura relevante para pruebas

La aplicación implementa MVVM, Repository y Service Adapter. Para pruebas, esto permite separar la validación en tres niveles: ViewModel y lógica de negocio (unidad), repositorios/adaptadores de servicio (integración) y flujos de usuario sobre UI Compose (sistema/E2E).

| Presentación | Pantallas Compose, navegación y manejo de eventos de usuario |
|--|--|
|||

