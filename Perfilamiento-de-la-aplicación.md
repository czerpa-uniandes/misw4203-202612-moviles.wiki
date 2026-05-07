# Perfilamiento de la aplicación

## Herramientas utilizadas

Para analizar el comportamiento y desempeño de la aplicación se utilizaron las herramientas de perfilamiento integradas en Android Studio:

- CPU Profiler
- Memory Profiler
- Network Inspector
- Layout Inspector
- Logcat

Las pruebas se realizaron ejecutando la aplicación sobre un emulador Android y navegando por los principales flujos funcionales:

- Consulta de álbumes
- Consulta de artistas
- Consulta de coleccionistas
- Navegación a pantallas de detalle
- Filtrado y búsqueda
- Adición de tracks
- Carga de imágenes

---

# Perfilamiento de CPU

## Objetivo

Identificar operaciones que generaran carga excesiva sobre el hilo principal y pudieran producir ralentización de interfaz o ANRs.

## Procedimiento

Se utilizó CPU Profiler mientras se realizaban:

- búsquedas en listas
- navegación entre pantallas
- carga de detalles
- renderizado de listas
- scroll sobre colecciones grandes

## Hallazgos

Se identificó que las operaciones de filtrado y normalización de texto podían ejecutarse sobre el hilo principal, especialmente en búsquedas y filtros dinámicos.

También se observó que el renderizado de listas completas generaba trabajo innecesario sobre la UI.

## Optimizaciones aplicadas

### Ejecución de operaciones pesadas fuera del Main Thread

Las búsquedas y filtros fueron movidos a `Dispatchers.Default`.

Archivos impactados:

- `AlbumViewModel.kt`
- `ArtistViewModel.kt`
- `BandViewModel.kt`
- `CollectorViewModel.kt`

### Renderizado eficiente de listas

Se reemplazaron estructuras no virtualizadas por `LazyColumn` usando `key = { it.id }`.

Archivos impactados:

- `AlbumsList.kt`
- `ArtistsList.kt`
- `BandsList.kt`
- `CollectorsList.kt`

## Resultado

Después de las optimizaciones se redujo el trabajo realizado sobre el hilo principal durante scroll, búsqueda y renderizado de listas.

---

# Perfilamiento de memoria

## Objetivo

Analizar el comportamiento del heap y detectar posibles fugas o consumo excesivo de memoria.

## Procedimiento

Se utilizó Memory Profiler durante:

- navegación repetitiva entre pantallas
- apertura de detalles
- carga de imágenes
- scroll continuo

## Hallazgos

Se identificó que la carga de imágenes y llamadas repetidas a la API podían generar consumo innecesario de memoria y recursos.

## Optimizaciones aplicadas

### Caché en memoria

Se implementó caché simple en memoria para evitar llamadas repetidas a servicios remotos.

Archivo impactado:

- `VinilosServiceAdapterImpl.kt`

### Optimización de imágenes

Se configuró Coil usando:

- `memoryCachePolicy`
- `diskCachePolicy`
- control de tamaño (`size()`)

Archivos impactados:

- `AlbumCard.kt`
- `ArtistCard.kt`
- `BandCard.kt`
- `CollectorCard.kt`
- `AlbumDetailScreen.kt`

## Resultado

La aplicación mantiene un consumo estable de memoria durante navegación continua y renderizado de imágenes.

No se identificaron fugas de memoria ni crecimiento descontrolado del heap.

---

# Perfilamiento de red

## Objetivo

Analizar llamadas HTTP y validar el comportamiento de la aplicación frente a operaciones de red.

## Procedimiento

Se utilizó Network Inspector mientras se realizaban consultas de:

- álbumes
- artistas
- coleccionistas
- detalles

## Hallazgos

Se detectó que múltiples pantallas realizaban llamadas repetidas a endpoints ya consultados anteriormente.

## Optimizaciones aplicadas

### Caché de respuestas

Se implementó almacenamiento temporal en memoria para:

- listas de álbumes
- listas de artistas
- listas de bandas
- listas de coleccionistas
- detalles previamente cargados

Archivo impactado:

- `VinilosServiceAdapterImpl.kt`

### Ejecución de red en background

Todas las llamadas HTTP fueron encapsuladas usando `Dispatchers.IO`.

## Resultado

Se redujo el número de llamadas repetidas a la API y se evitó bloquear el hilo principal durante operaciones de red.

---

# Perfilamiento de interfaz gráfica

## Objetivo

Validar la fluidez de navegación y renderizado de componentes.

## Procedimiento

Se realizaron pruebas de:

- navegación entre pantallas
- scroll continuo
- apertura de detalles
- renderizado de listas extensas

## Hallazgos

Se observó que el renderizado de listas completas podía afectar el desempeño de la interfaz.

## Optimizaciones aplicadas

### Virtualización de listas

Uso de `LazyColumn` para renderizar únicamente elementos visibles en pantalla.

### Keys estables

Uso de `key = { it.id }` para reducir recomposiciones innecesarias.

### Estado consciente del ciclo de vida

Uso de `collectAsStateWithLifecycle()` para evitar recolección innecesaria cuando la pantalla no está activa.

## Resultado

La aplicación mantiene navegación fluida y renderizado estable durante interacción continua.

---

# Prevención de ANRs

## Objetivo

Evitar bloqueos del hilo principal durante operaciones pesadas o de larga duración.

## Estrategias implementadas

- Uso de `Dispatchers.IO` para operaciones de red
- Uso de `Dispatchers.Default` para filtros y procesamiento
- Eliminación de operaciones pesadas en composables
- Optimización de renderizado de listas

## Resultado

Durante las pruebas realizadas no se presentaron ANRs ni congelamientos de interfaz.

---

# Compatibilidad

La aplicación fue configurada con:

```kotlin
minSdk = 21