# Diseño arquitectónico del sistema

El diseño arquitectónico de la aplicación móvil se estructuró en capas para separar responsabilidades y facilitar mantenibilidad, pruebas y evolución del sistema. La solución implementa una arquitectura basada en MVVM, complementada con los patrones Repository y Service Adapter, lo que permite desacoplar la interfaz de usuario de la lógica de acceso a datos y de la integración con la API externa.

Las historias de usuario cubiertas por este diseño son:

* HU01: Consultar catálogo de álbumes
* HU02: Consultar la información detallada de un álbum
* HU03: Consultar el listado de artistas
* HU07: Crear álbum
* HU08: Asociar tracks con un álbum

Como se mencionaba antes, el sistema móvil fue diseñado siguiendo una arquitectura en capas basada en MVVM, Repository y Service Adapter. Esta organización permite separar la lógica de presentación, la lógica de acceso a datos y la integración con servicios externos. A continuación, se presentan los diagramas de paquetes, componentes y clases que soportan las historias de usuario priorizadas del proyecto.

## 1. Diagrama de paquetes

Este diagrama muestra la organización lógica del proyecto.

<img width="100%" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/a2332758-02cd-40d8-af16-96f9763cccb7" />

**Explicación**

* ui/screens contiene las pantallas Compose.
* ui/viewmodels contiene la lógica de presentación y manejo de estado.
* data/repository centraliza el acceso a los datos.
* data/adapters implementa el patrón Service Adapter.
* data/network concentra Retrofit y la definición de endpoints.
* data/models contiene las entidades del dominio/datos.

## 2. Diagrama de componentes

Este diagrama muestra cómo interactúan los grandes bloques del sistema.

<img width="100%" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/ef318717-b5d4-4fda-8c56-3e03670528de" />

**Explicación**

* El usuario interactúa con las pantallas de la app.
* Las pantallas delegan la lógica a los ViewModel.
* Los ViewModel no consumen la API directamente, sino a través de los repositories.
* Los repositories usan el Service Adapter, que encapsula la integración con Retrofit y la API REST.
* Esto reduce el acoplamiento y facilita cambios futuros en la tecnología de integración.

## 3. Diagrama de clases general

Este diagrama refleja las clases clave involucradas en las historias de usuario.

<img width="100%" alt="mermaid-diagram (2)" src="https://github.com/user-attachments/assets/cd72af64-d433-4e0a-85be-5572818711b6" />

## 4. Relación del diseño con las historias de usuario

### HU01 – Consultar catálogo de álbumes

Flujo arquitectónico:

AlbumsScreen → AlbumViewModel.fetchAlbums() → AlbumRepository.getAlbums() 
→ VinilosServiceAdapter.getAlbums() → VinilosApiService.getAlbums() → API

Componentes principales:

* AlbumsScreen
* AlbumViewModel
* AlbumRepository
* VinilosServiceAdapter
* VinilosApiService
* Album

### HU02 – Consultar detalle de un álbum

Flujo arquitectónico:

AlbumDetailScreen → AlbumViewModel.loadAlbum(albumId) → AlbumRepository.getAlbumDetail(albumId)
→ VinilosServiceAdapter.getAlbumDetail(albumId) → VinilosApiService.getAlbumDetail(albumId) → API

Componentes principales:

* AlbumDetailScreen
* AlbumViewModel
* AlbumRepository
* VinilosServiceAdapter
* Album

### HU07 – Crear álbum

Flujo arquitectónico:

CreateAlbumScreen → AlbumViewModel.createAlbum(...) → AlbumRepository.createAlbum(newAlbum)
→ VinilosServiceAdapter.createAlbum(newAlbum) → VinilosApiService.createAlbum(...) → API

Componentes principales:

* CreateAlbumScreen
* AlbumViewModel
* AlbumRepository
* NewAlbum
* VinilosServiceAdapter

### HU08 – Asociar tracks con un álbum

Flujo arquitectónico:

AddTrackScreen → AlbumViewModel.addTrack(albumId, ...) → AlbumRepository.addTrack(albumId, track)
→ VinilosServiceAdapter.addTrack(albumId, track) → VinilosApiService.addTrack(...) → API

Componentes principales:

* AddTrackScreen
* AlbumViewModel
* AlbumRepository
* AddTrack
* VinilosServiceAdapter

## 5. Justificación arquitectónica

La arquitectura propuesta permite que cada historia de usuario sea implementada de manera desacoplada y mantenible. La capa de presentación, compuesta por pantallas y ViewModels, se concentra en la interacción con el usuario y en el manejo del estado visual. La capa Repository abstrae el acceso a datos y centraliza la lógica de consulta o persistencia. Finalmente, la capa Service Adapter encapsula la comunicación con la API REST, evitando que la aplicación dependa directamente del cliente HTTP. Esta separación mejora la claridad estructural del sistema, favorece la reutilización de componentes y facilita pruebas unitarias y futuros cambios tecnológicos.