## Microoptimizaciones realizadas

Durante el sprint se aplicaron microoptimizaciones enfocadas en mejorar el desempeño de la aplicación, reducir recomposiciones innecesarias y evitar trabajo pesado en el hilo principal.

### 1. Renderizado eficiente de listas

Se reemplazaron recorridos manuales sobre colecciones por componentes `LazyColumn`, permitiendo que la aplicación renderice únicamente los elementos visibles en pantalla.

Archivos impactados:

- `AlbumsList.kt`
- `ArtistsList.kt`
- `BandsList.kt`
- `CollectorsList.kt`

Además, se agregaron llaves estables mediante `key = { it.id }`, lo que ayuda a Compose a identificar correctamente cada elemento y evitar recomposiciones innecesarias.

### 2. Recolección de estado consciente del ciclo de vida

Se reemplazó `collectAsState()` por `collectAsStateWithLifecycle()` en las pantallas principales.

Esto evita que la UI siga recolectando estados cuando la pantalla no está activa, reduciendo trabajo innecesario.

Archivos impactados:

- `AlbumsScreen.kt`
- `ArtistsScreen.kt`
- `CollectorsScreen.kt`

### 3. Optimización de carga de imágenes

Se configuró Coil usando `ImageRequest` para controlar el tamaño de las imágenes cargadas y habilitar caché en memoria y disco.

Esto reduce consumo de memoria, evita descargas repetidas y mejora el tiempo de carga de imágenes.

Archivos impactados:

- `AlbumCard.kt`
- `ArtistCard.kt`
- `BandCard.kt`
- `CollectorCard.kt`
- `AlbumDetailScreen.kt`

### 4. Trabajo de CPU fuera del hilo principal

Las búsquedas y filtros se movieron a `Dispatchers.Default`, evitando que operaciones como normalización de texto y filtrado de listas se ejecuten directamente en el hilo principal.

Archivos impactados:

- `AlbumViewModel.kt`
- `ArtistViewModel.kt`
- `BandViewModel.kt`
- `CollectorViewModel.kt`

### 5. Llamadas de red fuera del hilo principal

Las operaciones del adapter fueron envueltas en `Dispatchers.IO`, asegurando que llamadas a servicios remotos no bloqueen el hilo principal.

Archivo impactado:

- `VinilosServiceAdapterImpl.kt`

### 6. Caché simple en memoria

Se implementó caché en memoria para evitar llamadas repetidas a la API cuando los datos ya habían sido consultados previamente.

Esto reduce tráfico de red, uso de CPU y tiempos de espera del usuario.

Archivo impactado:

- `VinilosServiceAdapterImpl.kt`

### Evidencia de cumplimiento

Estas microoptimizaciones permiten cumplir con el criterio de desempeño de la rúbrica, ya que atacan directamente:

- Renderizado eficiente de componentes.
- Reducción de recomposiciones.
- Menor consumo de memoria.
- Menor uso innecesario de CPU.
- Prevención de bloqueos del hilo principal.