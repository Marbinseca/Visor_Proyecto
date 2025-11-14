# 📊 Lector Avanzado de Notebooks y Markdown

## Descripción

Un programa interactivo en Python diseñado para visualizar y analizar archivos Jupyter Notebook (.ipynb) y Markdown (.md) directamente en la consola. Ofrece una interfaz visual atractiva con funcionalidades avanzadas para la exploración y documentación de proyectos de datos.

## ✨ Características Principales

### 🎨 Visualización Mejorada
- **Renderizado con Rich**: Interfaz colorida con paneles, tablas y sintaxis resaltada.
- **Syntax Highlighting**: Código Python con resaltado de sintaxis profesional.
- **Markdown Renderizado**: Visualización de contenido Markdown en la consola.
- **Paneles Organizados**: Presentación estructurada del contenido de celdas y metadatos.

### 📁 Formatos Soportados
- **Jupyter Notebooks** (.ipynb): Visualiza celdas de código, markdown y sus salidas (outputs).
- **Archivos Markdown** (.md): Renderizado completo de documentos.
- **Detección Automática**: Reconocimiento inteligente del tipo de archivo.

### 🔧 Funcionalidades Avanzadas
- **Dos Modos de Operación**: Un modo interactivo basado en menús y un modo directo por línea de comandos.
- **Vista por Lotes**: Explora y selecciona archivos de un directorio específico.
- **Metadatos Detallados**: Muestra información relevante del archivo como tamaño, fecha de modificación, y estadísticas del notebook (número de celdas, etc.).
- **Manejo de Errores**: Mensajes claros y manejo de errores como archivos no encontrados.

## 🚀 Instalación Rápida

### Prerrequisitos
- Python 3.7 o superior
- pip (gestor de paquetes de Python)

### Instalación de Dependencias

```bash
# Instalación de rich para visualización avanzada
pip install rich
```

## 📖 Uso

El programa tiene dos modos de operación:

### 1. Modo Interactivo
Inicia una interfaz basada en menús para navegar y seleccionar archivos de forma amigable.
```bash
python app.py
```

### 2. Modo de Línea de Comandos
Visualiza un archivo específico pasándolo como argumento. El programa detectará automáticamente el tipo de archivo.
```bash
# Visualizar un archivo Markdown
python app.py ruta/a/tu/archivo.md

# Visualizar un Jupyter Notebook
python app.py ruta/a/tu/notebook.ipynb
```

## 💡 Ejemplos de Uso

El proyecto incluye archivos de ejemplo para que puedas probar la herramienta de inmediato desde la raíz del proyecto.

```bash
# Probar con el archivo de documentación Markdown
python app.py examples/DOCUMENTACION.md

# Probar con el Jupyter Notebook de Machine Learning
python app.py examples/aurelionML.ipynb
```

## 🔮 Próximas Mejoras

- **Exportación**: Soporte para exportar la visualización a otros formatos (como HTML o PDF).
- **Integración VCS**: Conexión con sistemas de control de versiones como Git para ver cambios entre versiones de un archivo.
- **Análisis de Contenido**: Funciones para realizar análisis estadístico básico del contenido del notebook.
- **Búsqueda Avanzada**: Implementación de búsqueda y filtrado de contenido dentro de los archivos.
