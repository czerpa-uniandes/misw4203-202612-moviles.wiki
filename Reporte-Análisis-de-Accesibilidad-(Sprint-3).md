# Reporte de Análisis de Accesibilidad

## 1. Objetivo

Se realizó un análisis de accesibilidad sobre la aplicación VinilosApp utilizando Android Accessibility Scanner con el objetivo de identificar problemas de contraste, semántica y navegación accesible en componentes Compose.

## 2. Herramientas Utilizadas

* Aplicación Android Accessibility Scanner
* APIs de Semantics de Jetpack Compose
* Estándar WCAG 2.1 AA

## 3. Resumen general de la evaluación

| HU | Módulo | Pantallas evaluadas | Evidencias | Evidencia Hallazgos corregidos | Estado |
|----|---------|---------------------|-------------|----------------------|---------|
| HU16 | Álbumes | • Agregar álbum a coleccionista<br>• Agregar canción a álbum<br>• Detalle del álbum<br>• Comentar un álbum<br>• Crear un álbum<br>• Mostrar todos los álbumes | [Resultado Albums](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAuW407lJ4AT71sM0gVNQcVAXPiD3RuCpTr0srnMikQqCs?e=Kj6I1F) | [Resultado Corregido Albums](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAv9ggfYTJgT7uD2Ik72LPWAaPF3BM8xURBupL9Bmiq0pU?e=sidPl4) | Completado |
| HU17 | Artistas | • Agregar álbum a artista<br>• Detalle del artista<br>• Mostrar todos los artistas | [Resultado Artistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgDwkW8YCmHATrKStAPT1HAZAUFqNV4Bos7REAZEQfLYQHI?e=GDz5aa) | [Resultado Corregido Artistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAPxvYTTNR3RLJddePxDAE2Acq3RwwcnwguTFPJPUzNrJg?e=8w7tpC) | Completado |
| HU18 | Premios | • Crear Premio<br>• Asociar Premio a un artista<br>• Mostrar todos los premios | [Resultado Premios](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgAAIxhuISq6TLw5WEOmJOXoARng3Ae8kp9PZzBtQicm9bE?e=G2usPi) | [Resultado Corregido Premios](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBKbYecrnogRL3PCu42RneGARZxzw3LlQSli8ZYBhd_CYk?e=rOlxKa) | Completado |
| HU18 | Coleccionistas | • Detalle del coleccionista<br>• Mostrar todos los coleccionistas | [Resultado Coleccionistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBa12ZVN2ydTIgDXIqINBIYAQPv90nZYghtVBqxmIJaazw?e=feiQuE) | [Resultado Corregido Coleccionistas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgB_4KVSnIXIQLgvy6PB3jaBAaziEPJ5MJo3nbMRkrmmA7E?e=fZEfYs) | Completado |
| HU19 | Bandas | • Detalle de la banda<br>• Mostrar todas las bandas | [Resultado Bandas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgBb_TQEmkEIRbWHkiH1k-lfATtUs81Ed8FicB3m2JV5-DI?e=XRfTFJ) | [Resultado Corregido Bandas](https://uniandes-my.sharepoint.com/:f:/g/personal/js_rodriguezm1234568_uniandes_edu_co/IgDXAl2htDrJSZ7mBMI8E4quAY23ctHw9afaZRzakFFmn8o?e=9woeUM) | Completado |

> Debido al volumen de evidencias generadas durante el proceso de validación de accesibilidad, se consolidó un repositorio externo con las capturas obtenidas mediante Android Accessibility Scanner y las validaciones posteriores a las correcciones implementadas.

## 4. Hallazgos agrupados por tipo

### 4.1.	Problemas de contraste

### Descripción General:

Se identificaron múltiples componentes con contraste insuficiente en diferentes módulos de la aplicación.

### Módulos afectados:

* Álbumes
* Artistas
* Bandas
* Coleccionistas
* Premios

### Evidencias:

<img width="300" height="700" alt="image" src="https://github.com/user-attachments/assets/d0a53026-631b-484b-a3c6-559c61e6455b" />

**Figura 1. Problema de contraste detectado mediante Android Accessibility Scanner.**

### Causa Técnica:

Uso de colores predeterminados con bajo contraste en componentes secundarios y estados deshabilitados.
Se identificó el uso de colores predeterminados como:

```

Color.Gray
Color.LightGray

```

### Solución:

Se implementaron colores con mayor nivel de contraste para placeholders, textos secundarios, botones deshabilitados y componentes de navegación.

### Resultado:

Se mejoró el cumplimiento de las recomendaciones WCAG 2.1 AA aumentando el contraste visual de elementos secundarios, placeholders y estados deshabilitados.

***

### 4.2. Problemas de semántica accesible

### Descripción general:

Se identificaron múltiples componentes con descripciones repetidas o ambiguas en listas dinámicas y elementos de navegación.

### Módulos Afectados:

* Artistas
* Coleccionistas
* Premios
* Álbumes
* Bandas

### Componentes Afectados:

* Botones de navegación
* Listas dinámicas
* Ratings y labels repetidos
* Formularios y placeholders
* Componentes de navegación inferior

### Evidencias:

<img width="300" height="700" alt="image" src="https://github.com/user-attachments/assets/efdf5dc4-82f4-4f3a-b08b-856bb12607fe" />

**Figura 2. Problemas de semántica accesible en listas dinámicas.**

### Causa técnica:

Uso de textos y descripciones idénticas en componentes dinámicos como ratings, premios y botones de navegación.

### Solución:

Se implementaron descripciones semánticas contextuales utilizando APIs de Semantics de Jetpack Compose, incluyendo:

```

contentDescription
stateDescription
mergeDescendants

```

### Resultado:

Los componentes dinámicos ahora poseen contexto accesible único, mejorando la interpretación de herramientas de accesibilidad Android.

***

## Conclusiones

El análisis realizado permitió identificar y corregir problemas relacionados con contraste visual, navegación accesible y semántica en múltiples módulos de VinilosApp.

Las correcciones implementadas permitieron mejorar la legibilidad visual, reducir ambigüedades semánticas y fortalecer la accesibilidad general de la aplicación en múltiples módulos funcionales.

Adicionalmente, el uso de APIs de Semantics de Jetpack Compose permitió mejorar la interpretación de componentes dinámicos por herramientas de accesibilidad Android.
