# Administrador de Modelos Web

Este proyecto se encuentra en la fase inicial de **planificación y preparación**. En esta etapa se definen los requerimientos, la interfaz de usuario y los flujos de interacción con la API de Ollama antes de proceder con el desarrollo de código.

## Propósito

El objetivo principal de este proyecto es construir un panel web interactivo e intuitivo para administrar modelos locales de Ollama, facilitando su control, monitoreo e instalación a través de una interfaz de usuario moderna.

## Características Clave

- **Lista de Modelos en Tiempo Real**: Visualización dinámica de los modelos activos (`ollama list`). Incluye:
  - Nombre del modelo.
  - Descripción y metadatos relevantes.
  - Recursos consumidos actualizados en tiempo real.
  - Logo/icono correspondiente a cada modelo.
- **Acciones y Control de Ciclo de Vida**: Cada modelo expone controles directos para:
  - **Run** (Ejecutar el modelo).
  - **Stop** (Parar el modelo y liberar recursos).
  - **Rm** (Eliminar el modelo del sistema).
- **Detalle de Modelos (Pop-up)**: Al hacer clic en un área vacía de la tarjeta de un modelo, se abrirá un panel emergente con información detallada obtenida del comando `ollama show <modelo>`.
- **Descarga Directa (Pull)**: Un campo de texto principal en la parte superior para ingresar el nombre de un modelo (por ejemplo, `deepseek-r1:14b`) y ejecutar el comando `ollama pull` para descargarlo e instalarlo de manera interactiva.

## ⚠️ Advertencias de Desarrollo

- **Entorno de Red Local**: Ollama debe estar ejecutándose localmente y con la API accesible (generalmente en `http://localhost:11434`).
- **Control de Recursos**: La descarga y ejecución de modelos grandes (como de 14b o más) consumen cantidades significativas de memoria RAM y VRAM.
- **Permisos de Ejecución**: La aplicación requiere permisos de ejecución en el sistema para interactuar con la línea de comandos de Ollama.

---

**Última actualización:** 2026-06-18
