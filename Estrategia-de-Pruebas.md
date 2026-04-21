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
|Lógica de presentación|AlbumViewModel y ArtistViewModel; exponen estados y orquestan casos de uso.|
|Acceso a datos | AlbumRepository, ArtistRepository, VinilosServiceAdapter.|
|Infraestructura|RetrofitProvider y VinilosApiService para consumo HTTP.|

## Restricciones y supuestos

* La configuración actual del proyecto declara minSdk = 24. Por tanto, la compatibilidad verificable hoy inicia en Android 7.0 (API 24).
* Si se desea cumplir literalmente un criterio de compatibilidad “desde Android L”, deberá evaluarse una reducción de minSdk y ejecutarse una regresión completa antes del cierre de la iteración.
* La automatización UI se ejecutará en emuladores Android API 24, 30 y 34 y, al menos, un dispositivo físico disponible para validación final.

## Contexto de la estrategia de pruebas

### Objetivos SMART

|ID|Objetivo|
|--|--|
|O1|Validar con pruebas automatizadas unitarias e integración la carga del catálogo de álbumes y del detalle de álbum, alcanzando al menos 90 % de ejecución exitosa antes del cierre de la iteración.|
|O2|Validar el listado de artistas y la búsqueda local de artistas con pruebas automatizadas de ViewModel y UI, garantizando cero defectos bloqueantes en los flujos principales de consulta.|
|O3|Automatizar con Compose Testing el flujo de creación de álbum, cubriendo campos obligatorios, feedback de éxito y navegación, con al menos 1 escenario feliz y 2 escenarios negativos.|
|O4|Automatizar con Compose Testing el flujo de asociación de tracks a un álbum, verificando persistencia visual en el detalle y ausencia de cierres inesperados durante la ejecución.|
|O5|Ejecutar regresión de compatibilidad en Android API 24, 30 y 34, reportando evidencias, métricas y defectos en el repositorio; cada error encontrado deberá registrarse como issue.|

## Alcance y no alcance

Esta estrategia cubre las historias seleccionadas en la iteración 1, la navegación principal asociada y la integración con la API remota o sus dobles de prueba. No incluye pruebas de rendimiento a gran escala, pruebas de seguridad ofensiva, automatización de iOS ni validación de módulos que no forman parte del alcance actual como collectors u otros catálogos no priorizados.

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

```
@get:Rule  
val composeTestRule = createAndroidComposeRule<MainActivity>()  

@Test  
fun hu01_muestraListadoDeAlbumes() {  
    composeTestRule.onNodeWithTag("albums_list").assertIsDisplayed()  
    composeTestRule.onNodeWithText("Álbumes").assertExists()  
}
```

Se recomienda agregar test tags y content descriptions estables a los elementos críticos de UI.

| **Elemento**               | **Tag sugerido**         |
| -------------------------- | ------------------------ |
| Lista de álbumes           | albums_list              |
| Botón crear álbum          | create_album_button      |
| Campo título álbum         | album_title_input        |
| Campo descripción álbum    | album_description_input  |
| Campo fecha de lanzamiento | album_release_date_input |
| Botón guardar álbum        | save_album_button        |
| Botón agregar track        | add_track_button         |
| Campo nombre del track     | track_name_input         |
| Campo duración del track   | track_duration_input     |
| Listado de artistas        | artists_list             |


## TNT de pruebas

La estrategia sigue una pirámide de pruebas: base unitaria, nivel medio de integración y una capa superior acotada de pruebas E2E. El objetivo es cubrir los flujos de negocio con buen costo de mantenimiento y evidencia suficiente para la rúbrica.

| **Nivel**   | **Tipo**                | **Técnica**                                         | **Cobertura / objetivo**                                                                               |
| ----------- | ----------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Unidad      | Funcional / caja blanca | JUnit sobre ViewModel y funciones utilitarias       | HU01, HU02 y HU03: carga de estados, manejo de errores, filtros y normalización.                       |
| Integración | Funcional / caja gris   | Repository + Service Adapter con dobles de servicio | HU01, HU02, HU07 y HU08: transformación de respuestas, éxito/error HTTP, contratos de entrada.         |
| Sistema     | Funcional / caja negra  | Compose UI Testing                                  | HU01 a HU08: navegación, render de pantallas, formularios, feedback al usuario y persistencia visible. |
| Aceptación  | Regresión funcional     | Ejecución manual guiada + checklist                 | Confirmación final de historias seleccionadas en API 24, 30 y 34.                                      |
| Sistema     | No funcional básica     | Smoke de estabilidad y rotación simple              | Verificar que no existan crashes, ANR ni pantallas en blanco en flujos críticos.                       |



## Cobertura por historia de usuario

| **HU** | **Descripción**               | **Pruebas automatizadas**             | **Herramienta principal** | **Resultado esperado**                                                  |
| ------ | ----------------------------- | ------------------------------------- | ------------------------- | ----------------------------------------------------------------------- |
| HU01   | Consultar catálogo de álbumes | 1 unitaria + 1 integración + 1 UI/E2E | JUnit + Compose Testing   | La pantalla muestra listado, loading y estado sin error.                |
| HU02   | Consultar detalle de álbum    | 1 unitaria + 1 integración + 1 UI/E2E | JUnit + Compose Testing   | Al seleccionar un álbum se visualizan nombre, artista, género y tracks. |
| HU03   | Consultar listado de artistas | 1 unitaria + 1 UI/E2E                 | JUnit + Compose Testing   | Se muestra listado de artistas y búsqueda local funcional.              |
| HU07   | Crear álbum                   | 1 integración + 3 UI/E2E              | Compose Testing           | Formulario válido crea álbum; formularios inválidos muestran feedback.  |
| HU08   | Asociar tracks con un álbum   | 1 integración + 2 UI/E2E              | Compose Testing           | Se agrega track y luego se visualiza dentro del detalle del álbum.      |


## Escenarios E2E mínimos requeridos

| **ID** | **Historia** | **Escenario**                                                                               | **Automatización** |
| ------ | ------------ | ------------------------------------------------------------------------------------------- | ------------------ |
| E2E-01 | HU01         | Abrir la app, navegar a Álbumes y validar que el listado sea visible.                       | Compose Testing    |
| E2E-02 | HU02         | Seleccionar un álbum desde el listado y validar el detalle.                                 | Compose Testing    |
| E2E-03 | HU03         | Abrir Artistas y validar render del listado; realizar búsqueda local si aplica.             | Compose Testing    |
| E2E-04 | HU07         | Navegar a Crear álbum, diligenciar campos válidos y confirmar feedback de éxito.            | Compose Testing    |
| E2E-05 | HU07         | Intentar crear un álbum con campos obligatorios vacíos y verificar validaciones.               | Compose Testing    |
| E2E-06 | HU08         | Desde el detalle o la pantalla de tracks, agregar un track válido y verificarlo en el detalle. | Compose Testing    |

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

- Dataset A: álbumes existentes suministrados por la API para HU01 y HU02.
- Dataset B: álbum nuevo válido para HU07 con título, género, descripción, fecha y carátula.
- Dataset C: track válido para HU08 con nombre y duración.
- Dataset D: entradas inválidas (campos vacíos, duración incorrecta o fecha no diligenciada cuando sea requerida).

### Criterios de entrada

- Build compilando sin errores en el branch Main.
- Ambiente con API accesible.
- Elementos de UI críticos identificados con text semantics o test tags.
- Historias HU01, HU02, HU03, HU07 y HU08 implementadas funcionalmente.

### Criterios de salida

- 100 % de las historias seleccionadas con al menos un caso de prueba automatizado.
- Ejecución exitosa de la suite E2E crítica en Compose Testing.
- Cero defectos bloqueantes abiertos al cierre de la iteración.
- Resultados publicados en el repositorio y defectos reportados como issues.

### Evidencias mínimas a publicar

- Resultados de Gradle test y connectedAndroidTest.
- Lista de issues encontrados, con severidad, pasos y evidencia.

## Conclusión

La estrategia propuesta cubre los criterios esperados de calidad para la iteración 1: define objetivos claros, incluye pruebas E2E, asigna al menos un caso automatizado por historia de usuario seleccionada y establece la publicación de resultados e issues en el repositorio. La automatización UI se fundamenta en Compose Testing por ser la tecnología más adecuada para una app Android construida con Jetpack Compose.