# Suite de Evaluación Docente — BG1 / FQ2

Herramientas web estáticas para la generación, edición y maquetación en **PDF dúplex A4** de exámenes, solucionarios y rúbricas de **Biología y Geología (1.º ESO)** y **Física y Química (2.º ESO)**.

🌐 **Portal en línea:** https://lmarquescalvo-maker.github.io/docencia/

## 🔒 Privacidad y arquitectura

- **100 % procesamiento local en el navegador:** los archivos `.json` de exámenes, solucionarios e imágenes nunca se suben ni se almacenan en GitHub ni en ningún servidor externo. Todo el renderizado ocurre en la memoria local del navegador.
- **Sin dependencias de instalación:** basta con abrir las herramientas en cualquier navegador moderno (recomendado **Google Chrome** o **Microsoft Edge** para exportación exacta a PDF).
- **Motor de composición:** utiliza **Paged.js** para la paginación A4 dúplex (inserción automática de caras traseras en blanco entre modelos y numeración independiente `1 / N`), **KaTeX** para notación matemática y química en LaTeX, y carga dinámica desde **Google Fonts** (con `Roboto Mono` por defecto para facilitar la lectura al alumnado con dislexia).

## 🛠️ Herramientas incluidas

| Archivo | Herramienta | Función principal |
| :--- | :--- | :--- |
| `index.html` | **Portal de inicio** | Punto de acceso unificado a las utilidades de evaluación del departamento. |
| `creador.html` | **Compilador de Exámenes** | Convierte `examen.json` (y sus imágenes asociadas, si las hay) en exámenes listos para imprimir en A4 dúplex, admitiendo 17 tipologías estructurales de pregunta. |
| `solucionario.html` | **Compilador de Solucionarios y Rúbricas** | Valida baremos, fusiona lotes de modelos y genera dos PDFs independientes desde `solucionario.json`: **Solucionario para el alumnado** (A4 vertical) y **Rúbrica docente cerrada** (A4 horizontal con avisos de auditoría). |

## ✨ Funcionalidades principales

- **Editor visual y JSON integrado:** ambos compiladores permiten editar enunciados, criterios de rúbrica, puntuaciones, metadatos, tipografía (con carga dinámica de Google Fonts o fuentes del sistema), tamaño de letra e interlineado directamente en pantalla, repaginando al instante y permitiendo descargar el `.json` actualizado.
- **Logotipo personalizable:** incluye el escudo por defecto y permite cargar temporalmente el logotipo de cualquier otro centro educativo.
- **Fusión de lotes de modelos:** en `solucionario.html` se pueden arrastrar simultáneamente varios archivos (por ejemplo, `solucionario_A_B.json` y `solucionario_C_D.json`) para unificarlos y descargar el archivo completo.

## 🖨️ Recomendaciones al guardar como PDF (Chrome / Edge)

En el cuadro de diálogo de impresión del navegador (`Ctrl + P`):

- **Destino:** *Guardar como PDF*.
- **Márgenes:** *Ninguno* (los márgenes de impresión y reflejo dúplex ya están definidos en la hoja de estilos).
- **Opciones:** activar *Gráficos de fondo* y desmarcar *Encabezados y pies de página*.

## 📄 Licencia

Los materiales generados con estas herramientas se distribuyen por defecto bajo licencia **CC BY-NC-SA 4.0** (configurable en los metadatos del JSON).
