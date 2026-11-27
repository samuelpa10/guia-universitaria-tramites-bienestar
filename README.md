# Guía Universitaria de Trámites y Bienestar

**Proyecto:** Procesos universitarios y bienestar estudiantil  
**Curso:** Práctica Aplicada de Sistemas  
**Institución:** Politécnico Grancolombiano

## Descripción
Prototipo web de orientación para que los estudiantes identifiquen una categoría de consulta y encuentren una ruta general para trámites académicos, certificados, trámites financieros, bienestar estudiantil y plataformas/soporte.

La aplicación presenta una descripción, un canal donde consultar, información que se puede preparar, pasos sugeridos, una referencia de tiempo y una nota de validación. También permite guardar hasta ocho consultas en el historial local del navegador y borrar ese historial.

## Alcance y advertencia
Este proyecto es un prototipo académico de orientación. **No está conectado a SmartCampus ni a los sistemas institucionales**, no autentica usuarios, no consulta expedientes, no radica solicitudes, no procesa pagos, no agenda citas y no garantiza que los procedimientos descritos estén vigentes. Los canales, requisitos, tiempos y pasos deben confirmarse con la institución antes de iniciar cualquier gestión. Nunca se deben compartir contraseñas ni datos privados en el prototipo.

## Tecnologías
- HTML5 (`index.html`)
- CSS (`styles.css`)
- JavaScript sin frameworks (`script.js`)
- `localStorage` del navegador para el historial local

## Requisitos
- Navegador actualizado (Chrome, Edge, Firefox u otro compatible).
- No requiere instalación de paquetes ni base de datos.
- Conexión a internet no es necesaria para ejecutar los archivos localmente.

## Instalación y ejecución local
1. Clona o descarga este repositorio.
2. Abre la carpeta del proyecto.
3. Abre `index.html` directamente en un navegador.
4. Selecciona una categoría.
5. Selecciona un trámite y pulsa **Ver ruta sugerida**.
6. Revisa la información presentada.
7. Usa **Guardar en mi historial local** para conservar la consulta en ese navegador.
8. Usa **Borrar historial** para eliminar los registros locales.

También se puede abrir con la extensión Live Server de Visual Studio Code, si está instalada; no es obligatoria.

## Datos de demostración
Los contenidos de las categorías y trámites están definidos en el objeto `data` de `script.js`. Son rutas orientativas de demostración, no datos institucionales confirmados. El historial se almacena en el navegador del usuario mediante la clave `guiaUniversitariaHistorial` y no se sincroniza con otros dispositivos.

## Funcionalidades incluidas
1. Selección entre cinco categorías.
2. Carga de trámites según la categoría seleccionada.
3. Validación cuando falta seleccionar categoría o trámite.
4. Presentación de descripción, canal de consulta, elementos que se pueden preparar, pasos sugeridos, tiempo y nota.
5. Guardado de consultas en historial local.
6. Visualización de hasta ocho consultas recientes.
7. Eliminación del historial local.

## Estructura
- `index.html`: estructura y controles de la interfaz.
- `styles.css`: estilos visuales y adaptación de la página.
- `script.js`: catálogo de orientación, validaciones, renderizado y almacenamiento local.
- `BACKLOG_FINAL.md`: elementos implementados, pendientes y fuera de alcance.
- `PRUEBAS.md`: casos de prueba y formato para registrar resultados.
- `DEFINICION_TERMINADO.md`: criterios de terminado aplicados al incremento.
- `MATRIZ_CUMPLIMIENTO.md`: trazabilidad de etapas y evidencias.


## Equipo
- Samuel Payan Torres
- Yenny Uribe Bedoya
- Juan Saldarriaga Rojas

Los tres integrantes participaron en el proyecto. El detalle de tareas y contribuciones debe completarse con los registros reales de trabajo y GitHub.

## Repositorio
https://github.com/samuelpa10/guia-universitaria-tramites-bienestar
