# Soporte de MCP4Unreal

Este es el repositorio público oficial de soporte para MCP4Unreal.

**Idiomas:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Compatibilidad: MCP4Unreal 1.0.1 para Unreal Engine 5.8 en Windows x64, solo editor. Otras versiones del motor, otras plataformas y los juegos empaquetados no son compatibles.

## Documentación

Este repositorio no aloja las guías. La documentación viene dentro del plugin, en su carpeta `Docs`: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: requisitos, instalación y activación del plugin, el punto de conexión del editor, el puente STDIO, verificación de la configuración, actualización y desinstalación.
- `QUICK_START.md`: tus primeras llamadas: una comprobación de estado, listar herramientas y actores, previsualizar un cambio y ejecutar un flujo de demostración.
- `CLIENT_SETUP.md`: cómo conectar un cliente MCP por Streamable HTTP o STDIO, el token de autenticación, plantillas de clientes, verificación y fallos de conexión habituales.
- `COMPATIBILITY.md`: el motor y la plataforma compatibles, los transportes y clientes cubiertos, y notas sobre los módulos opcionales.
- `LIMITATIONS.md`: lo que la versión 1.0.1 no cubre y el alcance de cada área de herramientas.
- `SECURITY.md`: la guía de seguridad del plugin: el token de autenticación, el valor predeterminado solo loopback, los límites de tasa, la ejecución de Python, los controles de confirmación y la privacidad de los informes de soporte.
- `TROUBLESHOOTING.md`: síntomas habituales con sus causas y soluciones, y cómo exportar un paquete de soporte.
- `EXAMPLES.md`: ejemplos completos que usan las herramientas incluidas en el plugin.

## Antes de abrir una incidencia

1. Confirma las versiones de MCP4Unreal y Unreal Engine.
2. Busca en las incidencias existentes e intenta reproducir el problema con los pasos mínimos.
3. Usa el formulario de [informe de error](../../issues/new?template=bug_report.yml&language=Espa%C3%B1ol) o [solicitud de función](../../issues/new?template=feature_request.yml&language=Espa%C3%B1ol).
4. Puedes escribir en español; no necesitas traducir el informe al inglés.

En Unreal Editor, la acción **Abrir incidencia en GitHub** (en Preferencias del editor, en MCP4Unreal, en las acciones rápidas de Estado MCP y en el diálogo que aparece tras un fallo) abre en tu navegador el formulario de informe de error cuando lo confirmas. Rellena previamente el idioma, la versión de MCP4Unreal, la versión de Unreal Engine, la versión de Windows y un resumen. Revisa esos campos y añade el resto. No se envía nada automáticamente.

## Qué debes incluir

- La versión de MCP4Unreal y la versión o compilación de Unreal Engine.
- La versión de Windows, el cliente MCP que usas y el modo de conexión (Streamable HTTP o STDIO).
- El nombre exacto de la herramienta, si lo conoces.
- Pasos de reproducción claros, el resultado esperado y el resultado real.
- Si una llamada fallida indicó `possibly_applied`.
- El código y el mensaje de error de la respuesta de la herramienta, y los parámetros de la solicitud que enviaste (quita antes los tokens, las rutas privadas y los nombres privados).
- Si la respuesta incluía `truncated` o un rechazo.
- Un extracto breve del registro, con los datos sensibles omitidos, solo cuando sea relevante.
- Opcional: un paquete de soporte local saneado. En tu cliente MCP, ejecuta `diagnostics.preview_support_bundle` y revisa el resultado; después ejecuta `diagnostics.export_support_bundle {"confirm_mutation": true}`. El archivo ZIP se escribe en `Saved/MCP4Unreal/SupportBundles`, dentro de tu proyecto. Si adjuntas un paquete revisado, indica su `bundle_id`.

## Protege tus datos

Nunca publiques tokens de autenticación, instrucciones privadas, detalles de proyectos sin publicar, credenciales, puntos de conexión privados, rutas absolutas, minidumps ni paquetes de soporte sin revisar. MCP4Unreal nunca debe crear una incidencia ni subir un paquete automáticamente. Revisa todo el texto rellenado previamente y cada adjunto antes de enviarlos.

Para vulnerabilidades de seguridad, sigue [SECURITY.md](SECURITY.md) y no abras una incidencia pública.
