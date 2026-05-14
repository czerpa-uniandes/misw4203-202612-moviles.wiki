# Estrategia de Pruebas – Sprint 3

## Introducción

La estrategia de pruebas del Sprint 3 consolida el trabajo realizado durante los Sprint 1 y Sprint 2, manteniendo la cobertura funcional, las pruebas automatizadas y el análisis de desempeño previamente definido.  

Durante esta iteración el foco principal está orientado a accesibilidad y usabilidad de la aplicación móvil VinilosApp, específicamente sobre los módulos de Álbumes, Artistas, Coleccionistas, Premios y Bandas.

La estrategia prioriza pruebas unitarias, de integración y E2E sobre las historias HU16, HU17, HU18 y HU19, integrando además validaciones manuales y automatizadas de accesibilidad utilizando Accessibility Scanner de Google y Compose Testing.

---

# Aplicación bajo pruebas

VinilosApp es una aplicación Android nativa orientada a la consulta de álbumes, artistas, bandas y coleccionistas, así como a la creación y asociación de entidades relacionadas con música.  

La aplicación consume una API REST de Vinilos y utiliza Jetpack Compose para la construcción de interfaz gráfica.

---

# Funcionalidades cubiertas en la iteración 3

* HU16 – Verificar accesibilidad en módulo Albums.
* HU17 – Verificar accesibilidad en módulo Artista.
* HU18 – Verificar accesibilidad en módulos Premios y Coleccionistas.
* HU19 – Verificar accesibilidad en módulo Bandas.

---

# Arquitectura relevante para pruebas

La aplicación implementa MVVM, Repository y Service Adapter. Para pruebas, esto permite separar la validación en tres niveles: ViewModel y lógica de negocio (unidad), repositorios/adaptadores de servicio (integración) y flujos de usuario sobre UI Compose (sistema/E2E).

| Capa | Descripción |
|--|--|
| Presentación | Pantallas Compose, navegación y manejo de eventos de usuario |
| Lógica de presentación | AlbumViewModel, ArtistViewModel, CollectorViewModel y BandViewModel |
| Acceso a datos | AlbumRepository, ArtistRepository, CollectorRepository y BandRepository |
| Infraestructura | RetrofitProvider y VinilosApiService |

---

# Restricciones y supuestos

* La configuración actual del proyecto declara minSdk = 24.
* La automatización UI se ejecutará en Android API 24, 30 y 34.
* Se utilizarán dispositivos físicos y emuladores Android.
* El análisis de accesibilidad se ejecutará usando Accessibility Scanner.
* Las validaciones de accesibilidad se enfocan principalmente en contraste visual, legibilidad y accesibilidad semántica.

---

# Contexto de la estrategia de pruebas

## Objetivos SMART

| ID | Objetivo |
|--|--|
| O1 | Validar la accesibilidad visual y semántica de los módulos Albums, Artistas, Premios, Coleccionistas y Bandas. |
| O2 | Ejecutar pruebas E2E automatizadas sobre los módulos intervenidos para garantizar estabilidad funcional después de los cambios visuales. |
| O3 | Reducir problemas de accesibilidad reportados por Accessibility Scanner relacionados con contraste, labels duplicados y descripciones faltantes. |
| O4 | Ejecutar regresión funcional completa sobre las funcionalidades acumuladas de los Sprint 1 y 2. |
| O5 | Publicar evidencias, resultados e issues encontrados en el repositorio del proyecto. |

---

# Alcance y no alcance

La estrategia cubre:

* Validaciones funcionales y visuales de accesibilidad.
* Validación de contraste y legibilidad.
* Verificación de labels semánticos.
* Validación de navegación accesible.
* Ejecución de pruebas automatizadas E2E.
* Regresión funcional acumulada.

No incluye:

* Pruebas de seguridad ofensiva.
* Pruebas de carga masiva.
* Compatibilidad iOS.
* Auditorías WCAG avanzadas externas.

---

# Herramientas

| Herramienta | Uso | Nivel |
|--|--|--|
| JUnit 4 | Pruebas unitarias | Unidad |
| Compose UI Testing | Automatización UI | Sistema / E2E |
| Espresso Core | Instrumentación Android | Integración |
| Accessibility Scanner | Validación de accesibilidad | No funcional |
| MockWebServer | Simulación de servicios | Integración |
| Android Studio Profiler | Perfilamiento | Desempeño |
| Gradle + AndroidJUnitRunner | Ejecución automatizada | Todos |

---

# Decisión técnica: Compose Testing como base de UI

La automatización de interfaz se implementará principalmente con Compose Testing debido a que la aplicación está construida completamente con Jetpack Compose.  

Esto permite:

* Selectores más estables.
* Menor fragilidad frente a cambios visuales.
* Validación de estados accesibles.
* Verificación de contenido semántico.
* Validación de navegación.

```kotlin
@get:Rule
val composeTestRule = createAndroidComposeRule<MainActivity>()

@Test
fun hu16_albumesAccesibles() {
    composeTestRule.onNodeWithTag("albums_list")
        .assertIsDisplayed()
}
```

---

# Estrategia de accesibilidad

Durante el Sprint 3 se ejecutará una revisión completa utilizando Accessibility Scanner sobre los módulos intervenidos.

Los principales hallazgos encontrados en los reportes corresponden a:

* Contrastes insuficientes entre texto y fondo.
* Descripciones repetidas.
* Elementos clickeables sin descripción adecuada.
* Labels ambiguos o duplicados.
* Falta de descripciones semánticas.
* Problemas de legibilidad visual.
* Targets táctiles reducidos.

---

# Validaciones de accesibilidad implementadas

| Tipo de validación | Descripción |
|--|--|
| Contraste de color | Validación de relación de contraste entre texto y fondo |
| Labels semánticos | Validación de contentDescription y labels únicos |
| Legibilidad | Validación de tamaño y claridad del texto |
| Targets táctiles | Verificación de tamaños mínimos interactivos |
| Navegación accesible | Validación de navegación correcta con lectores de pantalla |
| Jerarquía visual | Validación de orden lógico de contenido |

---

# Módulos evaluados

| HU | Módulo | Validaciones principales |
|--|--|--|
| HU16 | Albums | Contraste, labels y navegación |
| HU17 | Artistas | Contraste y descripciones |
| HU18 | Premios y Coleccionistas | Legibilidad y accesibilidad visual |
| HU19 | Bandas | Labels, navegación y contraste |

---

# TNT de pruebas

La estrategia sigue una pirámide de pruebas:

| Nivel | Tipo | Técnica | Cobertura |
|--|--|--|--|
| Unidad | Caja blanca | JUnit | ViewModels y validaciones |
| Integración | Caja gris | Repository + fakes | Integración API |
| Sistema | Caja negra | Compose Testing | Flujos E2E |
| Accesibilidad | No funcional | Accessibility Scanner | Accesibilidad visual y semántica |
| Aceptación | Manual | Checklist | Validación final |

---

# Cobertura por historia de usuario

| HU | Descripción | Pruebas automatizadas | Resultado esperado |
|--|--|--|--|
| HU16 | Accesibilidad Albums | UI + Accessibility Scanner | Navegación y contraste correctos |
| HU17 | Accesibilidad Artistas | UI + Accessibility Scanner | Labels y descripciones válidas |
| HU18 | Accesibilidad Premios y Coleccionistas | UI + Accessibility Scanner | Legibilidad adecuada |
| HU19 | Accesibilidad Bandas | UI + Accessibility Scanner | Accesibilidad visual correcta |

---

# Escenarios E2E mínimos requeridos

| ID | Historia | Escenario | Automatización |
|--|--|--|--|
| E2E-01 | HU16 | Navegar al módulo Albums y validar accesibilidad | Compose Testing |
| E2E-02 | HU17 | Navegar al detalle de artista y validar labels | Compose Testing |
| E2E-03 | HU18 | Validar contraste y legibilidad en Premios | Compose Testing |
| E2E-04 | HU18 | Validar navegación accesible en Coleccionistas | Compose Testing |
| E2E-05 | HU19 | Navegar al módulo Bandas y validar accesibilidad visual | Compose Testing |

---

# Pruebas de reconocimiento

Durante la iteración se ejecutarán pruebas de reconocimiento aleatorias y de exploración sistemática enfocadas en:

* Navegación continua entre módulos.
* Cambios de orientación.
* Navegación rápida entre listas.
* Interacción con elementos visuales.
* Validación de comportamiento ante configuraciones de accesibilidad Android.

Estas pruebas buscan detectar:

* Pantallas en blanco.
* Textos ilegibles.
* Elementos inaccesibles.
* Navegación inconsistente.
* Errores visuales posteriores a cambios de contraste.

---

# Ambientes

| Ambiente | Propósito | Configuración |
|--|--|--|
| Local dev | Desarrollo y depuración | API real o fake |
| QA estable | Regresión funcional | Datos controlados |
| Dispositivo físico | Validación final | Android físico |

---

# Matriz mínima de compatibilidad

| API Android | Tipo de ejecución | Objetivo |
|--|--|--|
| 24 | Smoke + E2E críticos | Compatibilidad mínima |
| 30 | Regresión funcional | Cobertura intermedia |
| 34 | Regresión completa | Validación principal |

---

# Datos de prueba

* Dataset A: álbumes existentes.
* Dataset B: artistas existentes.
* Dataset C: coleccionistas existentes.
* Dataset D: bandas existentes.
* Dataset E: componentes con cambios de contraste y accesibilidad.

---

# Criterios de entrada

* Build compilando correctamente.
* API accesible.
* Historias implementadas funcionalmente.
* Cambios de accesibilidad integrados.
* Test tags configurados.

---

# Criterios de salida

* Todas las historias cuentan con validación E2E.
* Accessibility Scanner ejecutado sobre módulos modificados.
* Resultados publicados en repositorio.
* Issues documentados.
* Cero defectos bloqueantes abiertos.

---

# Evidencias mínimas a publicar

* Resultados de Gradle test.
* Resultados connectedAndroidTest.
* Capturas de Accessibility Scanner.
* Evidencias E2E.
* Registro de issues encontrados.

---

# Reporte de resultados acumulados

| Tipo | Cantidad |
|--|--:|
| Unitarias | 79 |
| E2E | 23 |
| Total | 102 |

---

# Análisis de desempeño

Con el fin de evaluar el desempeño de la aplicación móvil, se definió una estrategia de análisis enfocada en identificar problemas relacionados con CPU, memoria, renderizado de interfaz y operaciones de red.

El análisis se realizó tomando como referencia los principales riesgos de desempeño en aplicaciones móviles:

- Bloqueos del hilo principal (ANR)
- Ralentización de interfaz gráfica
- Consumo excesivo de memoria
- Llamadas redundantes a servicios remotos
- Renderizado ineficiente de listas e imágenes

## Aspectos evaluados

### 1. Uso de CPU

Se evaluó el impacto de:

- Búsquedas y filtros dinámicos
- Renderizado de listas
- Navegación entre pantallas
- Operaciones de transformación de datos

Para esto se utilizó CPU Profiler de Android Studio.

Como estrategia de mitigación se movieron operaciones pesadas a `Dispatchers.Default` y operaciones de red a `Dispatchers.IO`.

---

### 2. Consumo de memoria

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

### 3. Operaciones de red

Se inspeccionó el comportamiento de llamadas HTTP usando Network Inspector.

Se validó:

- Número de llamadas realizadas
- Repetición innecesaria de consultas
- Tiempos de respuesta

Como mitigación se implementó almacenamiento temporal en memoria para reducir llamadas repetidas.

---

### 4. Fluidez de interfaz gráfica

Se realizaron pruebas de navegación y scroll para validar la estabilidad visual de la aplicación y detectar posibles ralentizaciones.

Se optimizó el renderizado usando:

- LazyColumn
- Keys estables
- CollectAsStateWithLifecycle

---

# Perfilamiento por historias de usuario en dispositivos físicos

Se realizó perfilamiento de desempeño sobre tres dispositivos móviles físicos con el fin de conocer el consumo de recursos de las historias de usuario implementadas.

> Nota: El perfilamiento se mantiene igual a los Sprint anteriores debido a que el Sprint 3 está enfocado principalmente en mejoras de accesibilidad y contraste visual.

---

# Conclusión

La estrategia de pruebas del Sprint 3 mantiene la base definida en Sprint 1 y Sprint 2, incorporando ahora validaciones específicas de accesibilidad y usabilidad.  

Se asegura la continuidad de la cobertura funcional mediante pruebas unitarias, integración y E2E, complementadas con Accessibility Scanner y pruebas exploratorias orientadas a detectar problemas visuales y semánticos en la aplicación móvil.
