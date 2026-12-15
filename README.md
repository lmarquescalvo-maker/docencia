# Suite de Evaluación Docente — BG1 / FQ2

Herramientas web estáticas para el ciclo completo de evaluación (**Crear → Solucionar → Corregir**) en **Biología y Geología (1.º ESO)** y **Física y Química (2.º ESO)** bajo el marco curricular LOMLOE.

🌐 **Portal en línea:** https://lmarquescalvo-maker.github.io/docencia/

## 🔒 Privacidad y arquitectura

- **100 % procesamiento local en el navegador:** los archivos `.json` de exámenes, solucionarios, correcciones e imágenes nunca se suben ni se almacenan en GitHub ni en ningún servidor externo. Todo el cálculo y renderizado ocurre en la memoria local del navegador.
- **Sin dependencias de instalación:** basta con abrir las herramientas en cualquier navegador moderno (recomendado **Google Chrome** o **Microsoft Edge** para exportación exacta a PDF).
- **Motor de composición:** utiliza **Paged.js** para la paginación A4 dúplex (inserción automática de caras traseras en blanco y numeración independiente `1 / N`), **KaTeX** para notación matemática y química en LaTeX, y carga dinámica desde **Google Fonts** (con `Roboto Mono` por defecto para facilitar la lectura al alumnado con dislexia).

## 🛠️ Herramientas incluidas

| Archivo | Herramienta | Función principal |
| :--- | :--- | :--- |
| `index.html` | **Portal de inicio** | Punto de acceso unificado con la identidad del centro a las tres utilidades de evaluación del departamento. |
| `creador.html` | **1 · Compilador de Exámenes** | Convierte `examen.json` (y sus imágenes asociadas, si las hay) en exámenes listos para imprimir en A4 dúplex, admitiendo 17 tipologías estructurales de pregunta. |
| `solucionario.html` | **2 · Compilador de Solucionarios y Rúbricas** | Valida baremos, fusiona lotes multimodelo y genera dos PDFs independientes desde `solucionario.json`: **Solucionario para el alumnado** (A4 vertical) y **Rúbrica docente cerrada** (A4 horizontal con avisos de auditoría). |
| `corrector.html` | **3 · Compilador de Correcciones e Informes** | Valida calificaciones, aplica criterios ortográficos configurables y genera desde `correcciones.json` dos PDFs independientes y un CSV: **Informes Individuales del Alumnado** (A4 dúplex con filtro de rango) e **Informe Analítico Docente** (5 tablas estadísticas, alertas automáticas y plan de refuerzo). |

## ✨ Funcionalidades principales

- **Editor visual y JSON avanzado integrado:** los tres compiladores permiten editar enunciados, criterios de rúbrica, notas, faltas de ortografía, diagnóstico docente, metadatos y tipografía (con carga dinámica de Google Fonts o fuentes del sistema) directamente en pantalla, recalculando y repaginando al instante con descarga del `.json` actualizado.
- **Fusión inteligente de lotes:** tanto `solucionario.html` como `corrector.html` permiten arrastrar simultáneamente varios lotes `.json` para unificarlos en un único archivo completo.
- **Exportación de calificaciones a CSV:** `corrector.html` genera un archivo `.csv` (UTF-8 con BOM, separado por `;`) listo para abrir directamente en LibreOffice Calc o Excel.
- **Logotipo personalizable:** incluye el escudo del IES Profesor Julio Pérez incrustado por defecto y permite cargar temporalmente el logotipo de cualquier otro centro educativo.

## 🖨️ Recomendaciones al guardar como PDF (Chrome / Edge)

En el cuadro de diálogo de impresión del navegador (`Ctrl + P` o botón **Imprimir / Guardar PDF**):

- **Destino:** *Guardar como PDF*.
- **Márgenes:** *Ninguno* (los márgenes de impresión y reflejo dúplex ya están definidos en la hoja de estilos).
- **Opciones:** activar **Gráficos de fondo** y **desmarcar Encabezados y pies de página**.

## 📄 Autoría y licencia

- **Autoría:** Luis Ángel Marqués Calvo — Departamento de Biología y Geología (IES Profesor Julio Pérez).
- **Licencia:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es) (configurable en los metadatos del JSON).