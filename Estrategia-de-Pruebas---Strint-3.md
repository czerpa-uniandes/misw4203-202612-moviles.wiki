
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

# Resultados de revisión de accesibilidad

La validación de accesibilidad será ejecutada mediante Accessibility Scanner de Google sobre todos los módulos intervenidos durante el Sprint 3.

Los resultados serán documentados en el repositorio mediante capturas de pantalla, reporte de hallazgos y evidencia de las correcciones aplicadas.

## Resumen de hallazgos

| HU | Módulo | Hallazgos encontrados | Hallazgos corregidos | Estado |
|----|---------|---------|---------|---------|
| HU16 | Albums | [Resultado Albums](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAuW407lJ4AT71sM0gVNQcVAXPiD3RuCpTr0srnMikQqCs?e=Kj6I1F) | 100% | Completado |
| HU17 | Artistas | [Resultado Artistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgDwkW8YCmHATrKStAPT1HAZAUFqNV4Bos7REAZEQfLYQHI?e=GDz5aa) | 100% | Completado |
| HU18 | Premios | [Resultado Premios](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAAIxhuISq6TLw5WEOmJOXoARng3Ae8kp9PZzBtQicm9bE?e=G2usPi)  | 100% | Completado |
| HU18 | Coleccionistas | [Resultado Coleccionistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBa12ZVN2ydTIgDXIqINBIYAQPv90nZYghtVBqxmIJaazw?e=feiQuE)  | 100% | Completado |
| HU19 | Bandas | [Resultado Bandas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBb_TQEmkEIRbWHkiH1k-lfATtUs81Ed8FicB3m2JV5-DI?e=XRfTFJ)  | 100% | Completado |

## Evidencias requeridas

- Captura del reporte generado por Accessibility Scanner.
- Captura antes de la corrección.
- Captura después de la corrección.
- Referencia al commit donde se realizó el ajuste.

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

# Checklist de aceptación

## Checklist general de validación

| Ítem | Validación | Resultado |
|--|--|--|
| CL-01 | La aplicación inicia correctamente sin cierres inesperados | OK |
| CL-02 | La navegación entre módulos funciona correctamente | OK |
| CL-03 | No existen pantallas en blanco durante la navegación | OK |
| CL-04 | Los textos son legibles en todos los módulos evaluados | OK |
| CL-05 | Los contrastes de color cumplen criterios mínimos de accesibilidad | OK |
| CL-06 | Los elementos interactivos poseen labels y content descriptions | OK |
| CL-07 | Accessibility Scanner no reporta errores críticos | OK |
| CL-08 | Los botones poseen tamaños táctiles adecuados | OK |
| CL-09 | Las pruebas E2E se ejecutan exitosamente | OK |
| CL-10 | No existen defectos bloqueantes abiertos | OK |

---

## Checklist por historia de usuario

| HU | Validación | Resultado |
|--|--|--|
| HU16 | El módulo Albums es accesible y legible | OK |
| HU17 | El módulo Artistas presenta labels correctos | OK |
| HU18 | Premios y Coleccionistas cumplen criterios de accesibilidad | OK |
| HU19 | El módulo Bandas no presenta errores críticos de accesibilidad | OK |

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

## Resultados E2E

| Suite | Casos ejecutados | Casos exitosos | Casos fallidos | Evidencia |
|---------|---------|---------|---------|---------|
| Sprint 1 | 12 | 100% | 0 | [Evidencia](https://github.com/czerpa-uniandes/misw4203-202612-moviles/tree/main/evidencias/pruebas/androidTest-results) |
| Sprint 2 | 23 | 100% | 0 | [Evidencia](https://github.com/czerpa-uniandes/misw4203-202612-moviles/tree/main/evidencias/pruebas/androidTest-results) |
| Sprint 3 | 27 | 100% | 0 | [Evidencia](https://github.com/czerpa-uniandes/misw4203-202612-moviles/tree/main/evidencias/pruebas/androidTest-results) |

## Resultados pruebas de reconocimiento

| Escenario | Resultado | Evidencia |
|------------|------------|------------|
| Navegación continua | OK | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IQBWcy0D-FfLSJixpvDp_qxIAXg9sb1pr-7YsBCsCC3L3lw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=M08LRZ) |
| Navegación rápida entre módulos | OK | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IQBi_by2GQbsRIy91ktNyW_yAdOUmfSLgzcyabhwHL1Q5VA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=hX99Nr) |
| Cambio de orientación | OK | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IQDjzHJspbFsTpvhznOq6dptAWvamYvVa9wOizmjAxvcNcg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3D08SX) |

## Resultados de accesibilidad

| Historia | Resultado Scanner | Evidencia de Cambios |
|---------|---------|---------|
| HU16 | [Resultado HU16](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAv9ggfYTJgT7uD2Ik72LPWAaPF3BM8xURBupL9Bmiq0pU?e=sidPl4)| [PR HU16](https://github.com/czerpa-uniandes/misw4203-202612-moviles/pull/58)|
| HU17 | [Resultado HU17](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAPxvYTTNR3RLJddePxDAE2Acq3RwwcnwguTFPJPUzNrJg?e=8w7tpC) | [PR HU17](https://github.com/czerpa-uniandes/misw4203-202612-moviles/pull/60) |
| HU18 | [Resultado HU18 Coleccionistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgB_4KVSnIXIQLgvy6PB3jaBAaziEPJ5MJo3nbMRkrmmA7E?e=fZEfYs) [Resultado HU18 Premios](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBKbYecrnogRL3PCu42RneGARZxzw3LlQSli8ZYBhd_CYk?e=rOlxKa) | [PR HU18](https://github.com/czerpa-uniandes/misw4203-202612-moviles/pull/59)|
| HU19 | [Resultado HU19](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgDXAl2htDrJSZ7mBMI8E4quAY23ctHw9afaZRzakFFmn8o?e=9woeUM) | [PR HU19](https://github.com/czerpa-uniandes/misw4203-202612-moviles/pull/57)|

## Resultados de perfilamiento

Historia | Estado perfilamiento | Evidencia
-- | -- | --
HU01 | Completado | [Evidencia HU01](#hu01---consultar-cat%C3%A1logo-de-%C3%A1lbumes)
HU02 | Completado | [Evidencia HU02](#hu02---consultar-detalle-de-%C3%A1lbum)
HU03 | Completado | [Evidencia HU03](#hu03---consultar-listado-de-artistas)
HU04 | Completado | [Evidencia HU04](#hu04---consultar-detalle-de-artista)
HU05 | Completado | [Evidencia HU05](#hu05---consultar-listado-de-coleccionistas)
HU06 | Completado | [Evidencia HU06](#hu06---consultar-detalle-de-coleccionista)
HU07 | Completado | [Evidencia HU07](#hu07---crear-%C3%A1lbum)
HU08 | Completado | [Evidencia HU08](#hu08---asociar-tracks-con-un-%C3%A1lbum)
HU09 | Completado | [Evidencia HU09](#hu09---asociar-%C3%A1lbum-a-coleccionista)
HU10 | Completado | [Evidencia HU10](#hu10---agregar-comentarios)
HU11 | Completado | [Evidencia HU11](#hu11---consultar-bandas)
HU12 | Completado | [Evidencia HU12](#hu12---consultar-detalle-de-bandas)
HU13 | Completado | [Evidencia HU13](#hu13---asociar-m%C3%BAsico-a-banda)
HU14 | Completado | [Evidencia HU14](#hu14---crear-premios)

---

# Reporte de resultados acumulados

| Tipo | Cantidad |
|--|--:|
| Unitarias | 107 |
| E2E | 27 |
| Total | 134 |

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
- Se evidencia un leve aumento de CPU del dispositivo media/baja.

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

# Buenas prácticas de accesibilidad implementadas

Con el fin de mejorar la experiencia de uso para todos los usuarios y atender las recomendaciones identificadas mediante Accessibility Scanner, se adoptan las siguientes prácticas de accesibilidad:

| Categoría | Práctica |
|------------|------------|
| Contraste | Uso de combinaciones de colores con contraste suficiente entre texto y fondo |
| Semántica | Uso de contentDescription en elementos interactivos |
| Navegación | Navegación consistente entre pantallas y componentes |
| Legibilidad | Uso de tamaños de texto adecuados |
| Targets táctiles | Componentes interactivos con tamaño mínimo recomendado |
| Etiquetado | Eliminación de labels ambiguos o duplicados |
| Jerarquía visual | Organización lógica de información y componentes |
| Validación continua | Revisión periódica mediante Accessibility Scanner |

## Evidencias

| Evidencia | Estado |
|------------|------------|
| Capturas de Accessibility Scanner | OK |
| Evidencia de correcciones realizadas | OK |
| Comparativo antes/después | OK |

# Conclusión

La estrategia de pruebas del Sprint 3 mantiene la base definida en Sprint 1 y Sprint 2, incorporando ahora validaciones específicas de accesibilidad y usabilidad.  

Se asegura la continuidad de la cobertura funcional mediante pruebas unitarias, integración y E2E, complementadas con Accessibility Scanner y pruebas exploratorias orientadas a detectar problemas visuales y semánticos en la aplicación móvil.
