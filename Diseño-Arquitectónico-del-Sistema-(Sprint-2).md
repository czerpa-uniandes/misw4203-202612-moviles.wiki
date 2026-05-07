# Diseño arquitectónico de la aplicación

El diseño arquitectónico de la aplicación móvil se estructuró en capas para separar responsabilidades y facilitar mantenibilidad, pruebas y evolución del sistema. La solución implementa una arquitectura basada en MVVM, complementada con los patrones Repository y Service Adapter, lo que permite desacoplar la interfaz de usuario de la lógica de acceso a datos y de la integración con la API externa.

La aplicación fue desarrollada utilizando Jetpack Compose como framework de interfaz gráfica, Retrofit para integración HTTP y Kotlin Coroutines para manejo de operaciones asíncronas.

Las historias de usuario cubiertas por este diseño son:

- HU01: Consultar catálogo de álbumes
- HU02: Consultar la información detallada de un álbum
- HU03: Consultar el listado de artistas
- HU04: Consultar detalle de artistas
- HU05: Consultar listado de coleccionistas
- HU06: Consultar detalle de coleccionistas
- HU07: Crear álbum
- HU08: Asociar tracks con un álbum
- HU09: Asociar álbum a coleccionista
- HU10: Agregar comentarios
- HU11: Consultar bandas
- HU12: Consultar detalle de bandas
- HU13: Asociar músico a banda
- HU14: Crear premios

La arquitectura se encuentra organizada en capas siguiendo los principios de separación de responsabilidades:

- Capa de presentación (`ui`)
- Capa de navegación (`navigation`)
- Capa de acceso a datos (`data/repository`)
- Capa de integración (`data/adapters`)
- Capa de red (`data/network`)
- Modelos de dominio y UI (`data/models` y `ui/models`)

---

# 1. Diagrama de paquetes

La estructura principal del proyecto quedó organizada de la siguiente manera:

<img width="100%" alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/3d8f43c8-6e77-4e69-904f-3d87d945c0c1" />

## Explicación

### data
Contiene toda la lógica relacionada con acceso a datos, integración HTTP y modelos.

### navigation
Centraliza la definición de rutas y navegación Compose.

### ui/screens
Contiene las pantallas Compose agrupadas por funcionalidad.

### ui/viewmodels
Contiene los ViewModels responsables del estado y la lógica de presentación.

### ui/components
Contiene componentes reutilizables de interfaz.

### ui/models
Contiene modelos exclusivos de UI y formularios.

---

# 2. Diagrama de componentes

Este diagrama muestra cómo interactúan los grandes bloques del sistema.

<img width="100%" alt="mermaid-diagram (4)" src="https://github.com/user-attachments/assets/3f73e96d-a706-4a3c-bfdf-1c1add4ecd23" />

**Explicación**

* El usuario interactúa con las pantallas de la app.
* Las pantallas delegan la lógica a los ViewModel.
* Los ViewModel no consumen la API directamente, sino a través de los repositories.
* Los repositories usan el Service Adapter, que encapsula la integración con Retrofit y la API REST.
* Esto reduce el acoplamiento y facilita cambios futuros en la tecnología de integración.

# 3. Diagrama de clases general

La aplicación implementa una arquitectura MVVM complementada con Repository y Service Adapter.

<img width="100%" alt="mermaid-diagram (5)" src="https://github.com/user-attachments/assets/e26fc762-acfb-4c3f-accf-15a059df2148" />

Flujo principal:

```text
Compose Screen
    ↓
ViewModel
    ↓
Repository
    ↓
Service Adapter
    ↓
Retrofit Service
    ↓
API REST Vinilos
```

## Beneficios

- Separación de responsabilidades
- Bajo acoplamiento
- Alta mantenibilidad
- Facilidad para pruebas unitarias
- Escalabilidad
- Reutilización de componentes

---

# 4. Capa de presentación

La capa de presentación fue implementada utilizando Jetpack Compose.

## Screens principales

### Álbumes

- `AlbumsScreen`
- `AlbumDetailScreen`
- `CreateAlbumScreen`
- `AddTrackAlbumScreen`
- `CommentAlbumScreen`

### Artistas

- `ArtistsScreen`
- `ArtistDetailScreen`

### Bandas

- `BandsScreen`
- `BandDetailScreen`

### Coleccionistas

- `CollectorsScreen`
- `CollectorDetailScreen`
- `AddAlbumToCollectorScreen`

### Premios

- `CreatePrizeScreen`

## Componentes reutilizables

La aplicación implementa componentes reutilizables para:

- navegación inferior
- tarjetas de álbumes
- tarjetas de artistas
- tarjetas de bandas
- tarjetas de coleccionistas
- formularios Compose
- indicadores de carga
- mensajes de error

---

# 5. ViewModels

Los ViewModels encapsulan la lógica de presentación y el manejo de estado.

## ViewModels implementados

- `AlbumViewModel`
- `ArtistViewModel`
- `BandViewModel`
- `CollectorViewModel`
- `PrizeViewModel`

## Responsabilidades

- Manejo de estado UI
- Invocación de repositories
- Manejo de errores
- Gestión de loading states
- Búsqueda y filtrado
- Coordinación de operaciones asíncronas

## Buenas prácticas implementadas

- Uso de `viewModelScope`
- Uso de `StateFlow`
- Manejo de corrutinas
- Ejecución de operaciones pesadas en background
- Prevención de bloqueos del hilo principal

---

# 6. Repositories

Los repositories centralizan el acceso a datos y abstraen la fuente de información.

## Repositories implementados

- `AlbumRepository`
- `ArtistRepository`
- `BandRepository`
- `CollectorRepository`
- `PrizeRepository`

## Responsabilidades

- Coordinación de acceso a datos
- Abstracción de integración HTTP
- Comunicación con Service Adapter
- Centralización de lógica de consulta

---

# 7. Service Adapter

La aplicación implementa el patrón Service Adapter para desacoplar la lógica de negocio de la implementación HTTP.

## Componentes

- `VinilosServiceAdapter`
- `VinilosServiceAdapterImpl`

## Responsabilidades

- Encapsular Retrofit
- Gestionar llamadas HTTP
- Manejar respuestas de la API
- Implementar caché simple en memoria
- Centralizar integración externa

## Optimizaciones implementadas

### Caché en memoria

Se implementó almacenamiento temporal de:

- álbumes
- artistas
- bandas
- coleccionistas
- detalles previamente consultados

Esto reduce:

- llamadas redundantes
- consumo de red
- tiempos de carga

### Prevención de ANRs

Las operaciones de red fueron movidas a:

```kotlin
Dispatchers.IO
```

con el objetivo de evitar bloqueos del hilo principal.

---

# 8. Capa de red

La capa de red utiliza Retrofit como cliente HTTP.

## Componentes

- `VinilosApiService`
- `RetrofitProvider`

## Responsabilidades

- Definición de endpoints
- Configuración Retrofit
- Serialización JSON
- Manejo HTTP

---

# 9. Modelos

## data/models

Contiene las entidades provenientes de la API:

- `Album`
- `ArtistDetail`
- `BandDetail`
- `Collector`
- `CollectorDetail`
- `Comment`
- `Performer`
- entre otros.

## ui/models

Contiene modelos de formularios y UI:

- `NewAlbum`
- `AddTrack`
- `AddPrize`
- `AlbumFilter`

---

# 10. Navegación

La navegación fue implementada utilizando Navigation Compose.

## Componentes

- `NavGraph.kt`
- `Screen sealed class`

## Características

- navegación desacoplada
- rutas tipadas
- soporte para parámetros
- navegación entre detalles

---

# 11. Diseño orientado a desempeño

La arquitectura incorpora prácticas enfocadas en rendimiento.

## Microoptimizaciones implementadas

### LazyColumn

Uso de `LazyColumn` para renderizado eficiente de listas.

### Keys estables

Uso de:

```kotlin
key = { it.id }
```

para reducir recomposiciones innecesarias.

### Operaciones en background

- `Dispatchers.IO` para red
- `Dispatchers.Default` para filtros y procesamiento

### Coil

Optimización de imágenes mediante:

- caché de memoria
- caché de disco
- control de tamaño de imágenes

### collectAsStateWithLifecycle

Uso de recolección consciente del ciclo de vida para evitar trabajo innecesario.

---

# 12. Relación con historias de usuario

## HU01 – Consultar catálogo de álbumes

```text
AlbumsScreen
→ AlbumViewModel.fetchAlbums()
→ AlbumRepository.getAlbums()
→ VinilosServiceAdapter.getAlbums()
→ VinilosApiService.getAlbums()
→ API REST Vinilos
```

## HU02 – Consultar detalle de álbum

```text
AlbumDetailScreen
→ AlbumViewModel.loadAlbum(albumId)
→ AlbumRepository.getAlbumDetail(albumId)
→ VinilosServiceAdapter.getAlbumDetail(albumId)
→ API REST Vinilos
```

## HU03 – Consultar artistas

```text
ArtistsScreen
→ ArtistViewModel.fetchArtists()
→ ArtistRepository.getArtists()
→ VinilosServiceAdapter.getMusicians()
→ API REST Vinilos
```

## HU04 – Consultar detalle de artista

```text
ArtistDetailScreen
→ ArtistViewModel.loadArtist(id)
→ ArtistRepository.getArtistDetail(id)
→ VinilosServiceAdapter.getArtistDetail(id)
→ API REST Vinilos
```

## HU05 – Consultar coleccionistas

```text
CollectorsScreen
→ CollectorViewModel.fetchCollectors()
→ CollectorRepository.getCollectors()
→ VinilosServiceAdapter.getCollectors()
→ API REST Vinilos
```

## HU06 – Consultar detalle de coleccionista

```text
CollectorDetailScreen
→ CollectorViewModel.loadCollector(id)
→ CollectorRepository.getCollectorDetail(id)
→ VinilosServiceAdapter.getCollectorDetail(id)
→ API REST Vinilos
```

## HU07 – Crear álbum

```text
CreateAlbumScreen
→ AlbumViewModel.createAlbum()
→ AlbumRepository.createAlbum()
→ VinilosServiceAdapter.createAlbum()
→ API REST Vinilos
```

## HU08 – Asociar track a álbum

```text
AddTrackAlbumScreen
→ AlbumViewModel.addTrack()
→ AlbumRepository.addTrack()
→ VinilosServiceAdapter.addTrack()
→ API REST Vinilos
```

## HU09 – Asociar álbum a coleccionista

```text
AddAlbumToCollectorScreen
→ CollectorViewModel.addAlbumToCollector()
→ CollectorRepository.addAlbumToCollector()
→ VinilosServiceAdapter.addAlbumToCollector()
→ API REST Vinilos
```

## HU10 – Agregar comentarios

```text
CommentAlbumScreen
→ AlbumViewModel.addComment()
→ AlbumRepository.addComment()
→ VinilosServiceAdapter.addComment()
→ API REST Vinilos
```

## HU11 – Consultar bandas

```text
BandsScreen
→ BandViewModel.fetchBands()
→ BandRepository.getBands()
→ VinilosServiceAdapter.getBands()
→ API REST Vinilos
```

## HU12 – Consultar detalle de bandas

```text
BandDetailScreen
→ BandViewModel.loadBand(id)
→ BandRepository.getBandDetail(id)
→ VinilosServiceAdapter.getBandDetail(id)
→ API REST Vinilos
```

## HU13 – Asociar músico a banda

```text
BandDetailScreen
→ BandViewModel.addMusicianToBand()
→ BandRepository.addMusicianToBand()
→ VinilosServiceAdapter.addMusicianToBand()
→ API REST Vinilos
```

## HU14 – Crear premios

```text
CreatePrizeScreen
→ PrizeViewModel.addPrize()
→ PrizeRepository.addPrize()
→ VinilosServiceAdapter.addPrize()
→ API REST Vinilos
```

---

# 13. Justificación arquitectónica

La arquitectura implementada permite separar claramente la lógica de presentación, lógica de negocio e integración externa.

El patrón MVVM facilita:

- mantenibilidad
- reutilización
- desacoplamiento
- pruebas unitarias
- escalabilidad

El patrón Repository evita que los ViewModels dependan directamente de Retrofit o de la API.

El patrón Service Adapter encapsula completamente la integración HTTP y facilita futuros cambios tecnológicos.

La estructura modular por funcionalidades mejora la organización del proyecto y facilita la evolución incremental del sistema.

Finalmente, las optimizaciones de desempeño implementadas permiten reducir el consumo de memoria, evitar ANRs y mejorar la experiencia de usuario durante la navegación y el renderizado de listas.

