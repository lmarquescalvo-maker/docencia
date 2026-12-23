# Herramientas Docentes — BG1 y FQ2 (Suite de Evaluación LOMLOE)

## Introducción: arquitectura Skills de IA + Compiladores Web Locales

Este repositorio reúne las aplicaciones web locales que completan el flujo de trabajo de la suite de evaluación para **Biología y Geología (1.º ESO)** y **Física y Química (2.º ESO)** bajo el marco **LOMLOE (RD 217/2022)**, desarrollada en el **IES Profesor Julio Pérez**.

El sistema se basa en una arquitectura desacoplada en dos capas:

1. **Generación pedagógica de archivos JSON mediante Skills de IA:** los contenidos didácticos, las soluciones, las correcciones y los planes de refuerzo se crean previamente con las cuatro skills especializadas que hemos definido:
   * **`creador-examenes-bg1-fq2`** → genera `examen.json`
   * **`solucionador-examenes-bg1-fq2`** → genera `solucionario.json`
   * **`corrector-examenes-bg1-fq2`** → genera `correcciones.json` (o lotes `correcciones_lote_*.json`)
   * **`refuerzo-examenes-bg1-fq2`** → genera `repasos.json` (o lotes `repasos_lote_*.json`)
2. **Compilación A4 dúplex, anonimización y empaquetado 100 % locales en navegador:** las aplicaciones de este repositorio toman esos JSON validados para maquetar PDFs listos para imprimir a doble cara (con fórmulas KaTeX y paginación independiente `1 / N`), y añaden dos utilidades **100 % sin IA** (`anonimizador.html` y `empaquetador.html`) para ocultar nombres en exámenes escaneados y empaquetar las entregas individuales en `{N}.zip`. Todo el procesamiento ocurre en la memoria del navegador sin enviar archivos del alumnado a servidores externos.

Portal publicado en GitHub Pages:

**https://lmarquescalvo-maker.github.io/docencia/**

## Ciclo completo de evaluación

```
1. Crear        →  2. Solucionar      →  3. Anonimizar (Sin IA)  →  4. Corregir          →  5. Reforzar / Ampliar  →  6. Empaquetar (Sin IA)
examen.json        solucionario.json     PDF escaneado plano        correcciones.json       repasos.json               {N}.zip por alumno
```

## Las 6 utilidades de la suite

| \# | Utilidad | Archivo | Skill asociada | Entrada principal | Salida principal |
| ----- | ----- | ----- | ----- | ----- | ----- |
| **1** | **Compilador de Exámenes** | [`creador.html`](https://lmarquescalvo-maker.github.io/docencia/creador.html) | `creador-examenes-bg1-fq2` | `examen.json` (+ gráficas/imágenes opcionales) | PDF A4 dúplex multimodelo (`1 / N` por modelo y cara trasera en blanco automática). |
| **2** | **Compilador de Solucionarios** | [`solucionario.html`](https://lmarquescalvo-maker.github.io/docencia/solucionario.html) | `solucionador-examenes-bg1-fq2` | `solucionario.json` (o lotes por modelos) | PDF Solucionario Alumnado (A4 vertical) + PDF Rúbrica Docente cerrada (A4 horizontal). |
| **3** | **Anonimizador de Exámenes** | [`anonimizador.html`](https://lmarquescalvo-maker.github.io/docencia/anonimizador.html) | *Ninguna (100 % sin IA)* | PDF(s) de exámenes manuscritos escaneados | PDF(s) RGB planos con rectángulo negro irreversible sobre *Nombre y Apellidos*, sin capa de texto ni metadatos, divididos en bloques (40, 30, 20 o 10 págs.). |
| **4** | **Compilador de Correcciones** | [`corrector.html`](https://lmarquescalvo-maker.github.io/docencia/corrector.html) | `corrector-examenes-bg1-fq2` | `correcciones.json` (o lotes `correcciones_lote_*.json`) | PDF Informes individuales (A4 dúplex) + PDF Informe Analítico Docente (5 tablas estadísticas) + exportación CSV. |
| **5** | **Compilador de Repasos y Ampliación** | [`repaso.html`](https://lmarquescalvo-maker.github.io/docencia/repaso.html) | `refuerzo-examenes-bg1-fq2` | `repasos.json` (o lotes `repasos_lote_*.json`) | PDF Cuadernillos individualizados (teoría, ejemplo resuelto, práctica isomorfa y ortografía; A4 dúplex) + PDF Solucionario Docente. |
| **6** | **Empaquetador Individual** | [`empaquetador.html`](https://lmarquescalvo-maker.github.io/docencia/empaquetador.html) | *Ninguna (100 % sin IA)* | PDF escaneado anonimizado + PDF Informes + PDF Repasos | Un archivo `{N}.zip` por cada examen (`1.zip`, `2.zip`…) con sus tres PDFs divididos sin pérdida de calidad. |

## Detalle de cada herramienta

### 1. Compilador de Exámenes (`creador.html`)

* Soporta **17 tipologías estructurales** (`relacionar`, `huecos`, `vf`, `desarrollo`, `tabla`, `secuenciacion`, `intruso`, `errores_texto`, `comparacion`, `glosario`, `comentario`, `operaciones`, `problema`, `clasificacion`, `apartados`, `grafica`, `imagen`).
* Renderizado matemático y científico con **KaTeX**, carga dinámica de Google Fonts y editor visual/JSON en vivo.
* Paginación independiente `1 / N` por modelo y hoja trasera en blanco dúplex automática.

### 2. Compilador de Solucionarios (`solucionario.html`)

* Genera dos salidas independientes desde un mismo JSON: **Vista Alumnado** (resolución paso a paso) y **Vista Docente** (rúbrica cerrada en tabla horizontal con avisos de auditoría).
* Fusiona lotes multimodelo y valida automáticamente los sumatorios a `10,0` puntos.

### 3. Anonimizador de Exámenes (`anonimizador.html`) — *Sin IA*

* **Detección determinista de portadas:** compara píxeles de la franja superior (correlación NCC en escala de grises) para localizar cada portada aunque los exámenes tengan distinto número de páginas o páginas adicionales.
* **Anonimización irreversible:** rasteriza todas las páginas a imagen RGB plana (`150 DPI` por defecto), sobrescribe los píxeles de la zona *Nombre y Apellidos* en negro sólido (`#000000`) y destruye cualquier capa de texto OCR previa y metadatos del PDF.
* **División por lotes sin partir exámenes:** divide automáticamente en bloques (40 páginas por defecto; configurable a 30, 20, 10 o personalizado) cortando siempre justo antes de una portada.

### 4. Compilador de Correcciones (`corrector.html`)

* Fusiona lotes `correcciones_lote_*.json` y permite editar notas o criterios ortográficos en vivo con recálculo determinista instantáneo.
* Genera **Informes individuales** (A4 dúplex con desglose, campo *qué faltó* y ortografía deduplicada), **Informe Analítico Docente** (5 tablas estadísticas y alertas automáticas) y **CSV** de calificaciones.

### 5. Compilador de Repasos y Ampliación (`repaso.html`)

* Fusiona lotes `repasos_lote_*.json` y genera **Cuadernillos individualizados** para perfiles de *Recuperación*, *Refuerzo*, *Consolidación* o *Ampliación*.
* Incluye conmutadores en vivo (sin regenerar el JSON) para activar o desactivar pistas en las actividades, bloque de autocorrección, visibilidad de la nota, refuerzo ortográfico, tipografía y filtros por perfil o número de examen.
* Mantiene el **Solucionario Docente** de los nuevos ejercicios en una vista PDF independiente.

### 6. Empaquetador Individual (`empaquetador.html`) — *Sin IA*

* Divide los **exámenes escaneados** detectando automáticamente el rectángulo negro de anonimización en cada nueva portada (con inspector visual para ajustar cortes manualmente).
* Divide los **informes de corrección** y los **cuadernillos de refuerzo** leyendo `Examen N.º X` y eliminando automáticamente las caras traseras en blanco dúplex.
* Copia páginas sin pérdida (`pdf-lib`) y empaqueta un **`{N}.zip`** por alumno (`1.zip`, `2.zip`…), con guardado directo en carpeta local (Chrome/Edge), descarga en lote único o descarga individual.

## Estructura del repositorio

```
docencia/
├── index.html          # Portal principal con acceso a las 6 utilidades
├── creador.html        # 1. Compilador de Exámenes (A4 dúplex)
├── solucionario.html   # 2. Compilador de Solucionarios y Rúbricas
├── anonimizador.html   # 3. Anonimizador de Exámenes (100 % local, sin IA)
├── corrector.html      # 4. Compilador de Correcciones e Informes
├── repaso.html         # 5. Compilador de Repasos y Ampliación
├── empaquetador.html   # 6. Empaquetador Individual en {N}.zip (sin IA)
└── README.md           # Documentación del repositorio
```

## Recomendaciones de uso e impresión PDF

* **Navegador recomendado:** Google Chrome o Microsoft Edge actualizados.
* **Ajustes de impresión a PDF** (en `creador.html`, `solucionario.html`, `corrector.html` y `repaso.html`):
  * Destino: **Guardar como PDF**
  * Tamaño de papel: **A4**
  * Márgenes: **Ninguno**
  * Opciones: activar **Gráficos de fondo** y desmarcar **Encabezados y pies de página**.
* **Privacidad:** todos los archivos JSON y PDF se procesan exclusivamente en el navegador del docente. Ningún examen ni calificación se sube a servidores externos.

## Autoría y licencia

* **Autor:** Luis Ángel Marqués Calvo (IES Profesor Julio Pérez, 2026)
* **Licencia:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es)