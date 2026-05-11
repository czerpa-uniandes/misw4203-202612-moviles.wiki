
La estrategia prioriza pruebas unitarias, de integración y E2E sobre las historias HU04, HU05, HU07, HU09, HU13 y HU15. La automatización de interfaz se implementará con Compose Testing sobre Android Instrumentation, complementada con Espresso únicamente cuando se requiera interoperabilidad con vistas no-Compose o validación de Intents.

## Aplicación bajo pruebas

VinilosApp es una aplicación Android nativa orientada a la consulta de álbumes, artistas y coleccionistas, así como a la creación de álbumes, comentarios y asociaciones entre entidades. La aplicación consume una API REST de Vinilos y utiliza Jetpack Compose para la capa de interfaz.

## Funcionalidades cubiertas en la iteración 2 

* HU04 – Consultar la información detallada de un artista. 
* HU05 – Consultar el listado de coleccionistas.
* HU07 – Crear álbum.
* HU09 – Comentar un álbum.
* HU13 – Crear premios.
* HU15 – Agregar un álbum a un artista.

## Arquitectura relevante para pruebas

La aplicación implementa MVVM, Repository y Service Adapter. Para pruebas, esto permite separar la validación en tres niveles: ViewModel y lógica de negocio (unidad), repositorios/adaptadores de servicio (integración) y flujos de usuario sobre UI Compose (sistema/E2E).

| Presentación | Pantallas Compose, navegación y manejo de eventos de usuario |
|--|--|
|Lógica de presentación|AlbumViewModel, ArtistViewModel, CollectorViewModel y PrizeViewModel; exponen estados y orquestan casos de uso.|
|Acceso a datos | AlbumRepository, ArtistRepository, CollectorRepository, PrizeRepository, VinilosServiceAdapter.|
|Infraestructura|RetrofitProvider y VinilosApiService para consumo HTTP.|

## Restricciones y supuestos

* La configuración actual del proyecto declara minSdk = 24. Por tanto, la compatibilidad verificable inicia en Android 7.0 (API 24).
* La automatización UI se ejecutará en emuladores Android API 24, 30 y 34 y al menos un dispositivo físico.
* Se utilizarán datos reales de la API o dobles de prueba según el nivel de prueba.

## Contexto de la estrategia de pruebas

### Objetivos SMART

|ID|Objetivo|
|--|--|
|O1|Validar con pruebas automatizadas unitarias e integración el detalle de artista y listado de coleccionistas, alcanzando al menos 90% de ejecución exitosa.|
|O2|Automatizar con Compose Testing los flujos de creación de álbum y comentarios, incluyendo escenarios positivos y negativos.|
|O3|Validar la creación de premios y la asociación de álbumes a artistas mediante pruebas de integración y UI.|
|O4|Ejecutar regresión sobre las pruebas acumuladas (102 pruebas) garantizando estabilidad.|
|O5|Publicar resultados, métricas y evidencias en el repositorio.|

## Alcance y no alcance

Esta estrategia cubre las historias HU04, HU05, HU07, HU09, HU13 y HU15, así como la navegación principal asociada y la integración con la API. No incluye pruebas de rendimiento, seguridad ofensiva ni plataformas distintas a Android.

## Herramientas

| **Herramienta**                      | **Uso**                                                                                                                                        | **Nivel**                |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| JUnit 4                              | Pruebas unitarias de ViewModel, mapeos y validaciones.                                                                                         | Unidad                   |
| Compose UI Testing                   | Interacción y validación de UI Compose mediante Android Instrumentation.                                                                       | Sistema / E2E            |
| Espresso Core                        | Soporte de interoperabilidad con Android Instrumentation; uso puntual cuando exista integración con vistas no-Compose o validación de Intents. | Sistema / Integración UI |
| MockWebServer o fakes de repositorio | Aislamiento del backend en pruebas de integración y escenarios determinísticos.                                                                | Integración              |
| Gradle + AndroidJUnitRunner          | Ejecución automatizada en CI local o GitHub Actions.                                                                                           | Todos                    |

## Decisión técnica: Compose Testing como base de UI

La automatización de interfaz se implementará principalmente con Compose Testing porque la aplicación está construida con Jetpack Compose. Esto ofrece selectores más estables sobre nodos semánticos, reduce fragilidad frente a cambios visuales y simplifica la validación de estados, textos, clics y navegación. Espresso se mantendrá como complemento de la infraestructura de instrumentación y no como framework principal de interacción.

```kotlin
@get:Rule
val composeTestRule = createAndroidComposeRule<MainActivity>()

@Test
fun hu04_muestraDetalleDeArtista() {
    composeTestRule.onNodeWithTag("artist_detail").assertIsDisplayed()
}
```

Se recomienda el uso de test tags:

| Elemento | Tag sugerido |
|--|--|
| Detalle artista | artist_detail |
| Lista coleccionistas | collectors_list |
| Botón crear álbum | create_album_button |
| Campo comentario | comment_input |
| Botón guardar | save_button |
| Premio | prize_form |

## TNT de pruebas

La estrategia sigue una pirámide de pruebas: base unitaria, nivel medio de integración y una capa superior acotada de pruebas E2E. El objetivo es cubrir los flujos de negocio con buen costo de mantenimiento y evidencia suficiente para la rúbrica.

| Nivel | Tipo | Técnica | Cobertura |
|--|--|--|--|
| Unidad | Caja blanca | JUnit | ViewModels y lógica |
| Integración | Caja gris | Repository + fakes | API |
| Sistema | Caja negra | Compose Testing | Flujos E2E |
| Aceptación | Manual | Checklist | Validación final |

## Cobertura por historia de usuario

| HU | Descripción | Pruebas automatizadas | Resultado esperado |
|--|--|--|--|
| HU04 | Detalle artista | Unidad + UI | Información correcta |
| HU05 | Coleccionistas | Unidad + UI | Listado visible |
| HU07 | Crear álbum | Integración + UI | Creación exitosa |
| HU09 | Comentar álbum | Integración + UI | Comentario visible |
| HU13 | Crear premios | Integración + UI | Premio creado |
| HU15 | Asociar álbum | Integración + UI | Asociación reflejada |

## Escenarios E2E mínimos requeridos

| ID | Historia | Escenario | Automatización |
|--|--|--|--|
| E2E-01 | HU04 | Ver detalle artista | Compose Testing |
| E2E-02 | HU05 | Ver listado coleccionistas | Compose Testing |
| E2E-03 | HU07 | Crear álbum válido | Compose Testing |
| E2E-04 | HU07 | Validar campos obligatorios | Compose Testing |
| E2E-05 | HU09 | Crear comentario | Compose Testing |
| E2E-06 | HU13 | Crear premio | Compose Testing |
| E2E-07 | HU15 | Asociar álbum | Compose Testing |

## Ambientes

| **Ambiente**       | **Propósito**                    | **Configuración**                                               |
| ------------------ | -------------------------------- | --------------------------------------------------------------- |
| Local dev          | Desarrollo y depuración rápida   | Emulador Android API 34, backend real o fake local.             |
| QA estable         | Ejecución repetible de regresión | API controlada, datos conocidos y limpieza entre ejecuciones.   |
| Dispositivo físico | Validación final de smoke test   | Un equipo Android disponible con build debug/release candidate. |

### Matriz mínima de compatibilidad

| **API Android** | **Tipo de ejecución**        | **Objetivo**                                                   |
| --------------- | ---------------------------- | -------------------------------------------------------------- |
| 24              | Smoke + E2E críticos         | Línea base de compatibilidad actualmente soportada por minSdk. |
| 30              | Regresión funcional          | Cobertura intermedia de comportamiento y navegación.           |
| 34              | Regresión funcional completa | Plataforma principal de validación para iteración 1.           |

### Datos de prueba

- Dataset A: artistas existentes suministrados por la API para HU04.
- Dataset B: coleccionistas para HU05.
- Dataset C: álbum válido para HU07.
- Dataset D: comentarios válidos para HU09.
- Dataset E: premios válidos para HU13.
- Dataset F: asociación válida álbum-artista para HU15.
- Dataset G: entradas inválidas para validaciones negativas.

### Criterios de entrada

- Build compilando sin errores en el branch Main.
- API accesible o simulada.
- UI con test tags.
- Historias implementadas funcionalmente.

### Criterios de salida

- 100 % de las historias seleccionadas con al menos un caso de prueba automatizado.
- Ejecución exitosa de la suite E2E crítica en Compose Testing.
- Cero defectos bloqueantes abiertos al cierre de la iteración.
- Resultados publicados en el repositorio y defectos reportados como issues.

### Evidencias mínimas a publicar

- Resultados de Gradle test y connectedAndroidTest.
- Lista de issues encontrados, con su severidad, pasos y evidencia.

## Reporte de resultados en el repositorio

| Tipo | Cantidad |
|--|--:|
| Unitarias | 79 |
| E2E | 23 |
| Total | 102 |

## Análisis de desempeño

Con el fin de evaluar el desempeño de la aplicación móvil, se definió una estrategia de análisis enfocada en identificar problemas relacionados con CPU, memoria, renderizado de interfaz y operaciones de red.

El análisis se realizó tomando como referencia los principales riesgos de desempeño en aplicaciones móviles:

- Bloqueos del hilo principal (ANR)
- Ralentización de interfaz gráfica
- Consumo excesivo de memoria
- Llamadas redundantes a servicios remotos
- Renderizado ineficiente de listas e imágenes

### Aspectos evaluados

#### 1. Uso de CPU

Se evaluó el impacto de:

- Búsquedas y filtros dinámicos
- Renderizado de listas
- Navegación entre pantallas
- Operaciones de transformación de datos

Para esto se utilizó CPU Profiler de Android Studio.

Como estrategia de mitigación se movieron operaciones pesadas a `Dispatchers.Default` y operaciones de red a `Dispatchers.IO`.

---

#### 2. Consumo de memoria

Se analizó el comportamiento de memoria durante:

- Navegación continua
- Apertura de pantallas de detalle
- Carga de imágenes
- Scroll sobre listas

Para esto se utilizó Memory Profiler.

Se implementaron optimizaciones como:

- Caché en memoria
- Configuración de caché de imágenes con Coil
- Renderizado eficiente mediante LazyColumn

---

#### 3. Operaciones de red

Se inspeccionó el comportamiento de llamadas HTTP usando Network Inspector.

Se validó:

- Número de llamadas realizadas
- Repetición innecesaria de consultas
- Tiempos de respuesta

Como mitigación se implementó almacenamiento temporal en memoria para reducir llamadas repetidas.

---

#### 4. Fluidez de interfaz gráfica

Se realizaron pruebas de navegación y scroll para validar la estabilidad visual de la aplicación y detectar posibles ralentizaciones.

Se optimizó el renderizado usando:

- LazyColumn
- Keys estables
- CollectAsStateWithLifecycle

---

## Perfilamiento por historias de usuario en dispositivos físicos

Se realizó perfilamiento de desempeño sobre tres dispositivos móviles físicos con el fin de conocer el consumo de recursos de las historias de usuario implementadas.

# Perfilamiento de historias de usuario

## Dispositivos utilizados

| Dispositivo | Android | RAM | Categoría |
|---|---|---|---|
| Xiaomi Redmi Note 8 | Android 11 (API 30) | 4GB | Gama Media |
| Xiaomi Redmi 9 | Android 11 (API 30) | 4GB | Gama Media / Baja |
| Dispositivo 3 | Android 11 (API 30) | 3GB | Gama Baja |

---

# HU01 - Consultar catálogo de álbumes

## Flujo evaluado

- Apertura del módulo de álbumes
- Renderizado del listado
- Scroll sobre la lista de álbumes

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (4%) | Consumo estable (~235 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (9%) | Consumo estable (~194.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo bajo y estable (6%) | Consumo estable (~285 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- No se evidenciaron picos críticos de CPU durante el renderizado y la navegación del catálogo.
- No se evidencian errores durante la aplicación de las pruebas

---

# HU02 - Consultar detalle de álbum

## Flujo evaluado

- Apertura del detalle del álbum
- Carga de información del álbum
- Renderizado de tracks y comentarios

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (5%) | Consumo estable (~231,5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (12%) | Consumo estable (~218.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (7%) | Consumo estable (~285 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- La carga de tracks y comentarios se realizó correctamente en todos los dispositivos evaluados.
- En dispositivos de gama baja se observó un leve incremento en el uso de memoria durante el renderizado del detalle del álbum.

---

# HU03 - Consultar listado de artistas

## Flujo evaluado

- Apertura del módulo de artistas
- Renderizado del listado
- Búsqueda y filtrado de artistas

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (5%) | Consumo estable (~231 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (14%) | Consumo estable (~216.4 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (7%) | Consumo estable (~280 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El filtrado y la búsqueda respondieron correctamente en los tres dispositivos evaluados.
- En dispositivos de gama baja se observó una ligera disminución de la fluidez durante el scroll rápido.
- Se evidencia un leve aumento de consumo de CPU en el dispositivo gama media / baja durante el scroll

---

# HU04 - Consultar detalle de artista

## Flujo evaluado

- Apertura del detalle del artista
- Renderizado de álbumes y premios
- Navegación sobre el detalle

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (10%) | Consumo estable (~240.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo moderado (26%) | Consumo estable (~206.6 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (13%) | Consumo estable (~315 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El renderizado de álbumes, premios e integrantes se ejecutó correctamente en todos los dispositivos evaluados.
- En dispositivos de gama baja se percibió una ligera disminución en la fluidez durante el scroll sobre el detalle del artista.
- Se evidencia un consumo moderado de CPU al cargar la información del artista en el dispositivo de gama media / baja

---

# HU05 - Consultar listado de coleccionistas

## Flujo evaluado

- Apertura del módulo de coleccionistas
- Renderizado del listado
- Scroll sobre la lista

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (1%) | Consumo estable (~242.9 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (3%) | Consumo estable (~200.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo bajo y estable (3%) | Consumo estable (~285 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El scroll y la navegación sobre la lista se ejecutaron correctamente en todos los dispositivos evaluados.
- No se evidenciaron bloqueos ni cierres inesperados durante la carga del listado.

---

# HU06 - Consultar detalle de coleccionista

## Flujo evaluado

- Apertura del detalle del coleccionista
- Renderizado de comentarios y artistas favoritos
- Navegación sobre el detalle

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (5%) | Consumo estable (~243.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (7%) | Consumo estable (~196.3 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (8%) | Consumo estable (~320 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El renderizado de comentarios y artistas favoritos presentó una ligera disminución en la fluidez en dispositivos de gama baja.
- La navegación y carga de información se completaron correctamente sin errores de red.

---

# HU07 - Crear álbum

## Flujo evaluado

- Apertura del formulario
- Registro de información
- Envío de datos del álbum

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (2%) | Consumo estable (~199 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (1%) | Consumo estable (~219.5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo bajo y estable (4%) | Consumo estable (~245 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El registro y el envío de información se completaron correctamente en todos los dispositivos.
- No se evidenciaron retrasos significativos durante el envío del formulario.

---

# HU08 - Asociar tracks con un álbum

## Flujo evaluado

- Apertura del formulario de tracks
- Registro de información del track
- Asociación del track con el álbum

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (2%) | Consumo estable (~203,1 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (1%) | Consumo estable (~212 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo bajo y estable (4%) | Consumo estable (~255 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- La asociación de tracks se realizó correctamente sin pérdidas de información.
- En dispositivos de gama baja se observó una leve disminución en la fluidez al navegar entre formularios.

---

# HU09 - Asociar álbum a coleccionista

## Flujo evaluado

- Apertura del formulario de asociación
- Selección del álbum
- Asociación del álbum al coleccionista

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (1%) | Consumo estable (~216,7 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (8%) | Consumo estable (~223.4 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo bajo y estable (3%) | Consumo estable (~255 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- La asociación del álbum al coleccionista se realizó correctamente en todos los dispositivos evaluados.
- No se presentaron errores durante la selección y envío de información.
- Se evidencia un leve aumento de CPU del dispositivo media / baja.

---

# HU10 - Agregar comentarios

## Flujo evaluado

- Apertura del formulario de comentarios
- Registro del comentario
- Envío de información

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo moderado (26%) | Consumo estable (~204,3 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo moderado (21%) | Consumo estable (~234.2 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado (33%) | Consumo estable (~275 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- Se evidencia un alza en el consumo de CPU en la navegación y a la hora de agregar el comentario, aunque no representa una subida crítica 
- En dispositivos de gama baja se observó un incremento moderado en el uso de CPU durante el envío del comentario.
- No se evidenciaron errores de red ni pérdidas de información durante el registro del comentario. 

---

# HU11 - Consultar bandas

## Flujo evaluado

- Apertura del módulo de bandas
- Renderizado del listado
- Búsqueda y filtrado de bandas

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (6%) | Consumo estable (~214,5 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (12%) | Consumo estable (~222.8 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (8%) | Consumo estable (~265 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- La búsqueda y filtrado de bandas respondió correctamente en todos los dispositivos evaluados.
- En dispositivos de gama baja se observó una leve disminución de la fluidez durante el scroll rápido. 

---

# HU12 - Consultar detalle de bandas

## Flujo evaluado

- Apertura del detalle de la banda
- Renderizado de músicos y álbumes
- Navegación sobre el detalle

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (7%) | Consumo estable (~219 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (1%) | Consumo estable (~230.3 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (10%) | Consumo estable (~293 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El renderizado de músicos y álbumes se ejecutó correctamente en todos los dispositivos evaluados.
- En dispositivos de gama baja se observó un ligero incremento en el uso de memoria durante la navegación sobre el detalle.

---

# HU13 - Asociar músico a banda

## Flujo evaluado

- Selección de músico
- Asociación a la banda
- Actualización visual del detalle

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (11%) | Consumo estable (~208,8 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (2%) | Consumo estable (~218.2 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (14%) | Consumo estable (~255 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- La asociación del músico y la actualización visual del detalle se ejecutaron correctamente en todos los dispositivos evaluados.
- En dispositivos de gama baja se observó una ligera disminución de la fluidez durante la actualización de la interfaz.

---

# HU14 - Crear premios

## Flujo evaluado

- Apertura del formulario
- Registro de información del premio
- Envío de información

## Resultados

| Dispositivo | CPU | Memoria | Red | Resultado |
|---|---|---|---|---|
| Xiaomi Redmi Note 8 | Consumo bajo y estable (7%) | Consumo estable (~209,1 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Xiaomi Redmi 9 | Consumo bajo y estable (5%) | Consumo estable (~218.6 MB)  | Llamadas HTTP ejecutadas correctamente (200) | Ok |
| Samsung A12 | Consumo moderado y estable (10%) | Consumo estable (~250 MB) | Llamadas HTTP ejecutadas correctamente (200) | Ok |

## Observaciones

- El registro y el envío de premios se realizaron correctamente en todos los dispositivos evaluados.
- No se evidenciaron errores de red ni pérdidas de información durante la creación del premio.

### Herramienta utilizada

Se utilizó Android Studio Profiler para medir CPU, memoria y red durante la ejecución de los flujos principales de la aplicación.

---

### Resultado esperado

La estrategia busca garantizar que la aplicación:

- No bloquee el hilo principal
- Mantenga navegación fluida
- Controle adecuadamente el consumo de memoria
- Reduzca llamadas redundantes
- Evite ANRs y ralentizaciones de interfaz

## Conclusión

La estrategia mantiene la base del Sprint 1, ampliando la cobertura hacia nuevas funcionalidades. Se asegura calidad mediante pruebas unitarias, integración y E2E, incorporando la publicación de resultados en el repositorio y cumpliendo los criterios de la rúbrica.
