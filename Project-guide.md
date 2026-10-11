# Guía de uso de este repositorio

Este proyecto Python usa Selenium, pytest y una copia local de axe-core para ejecutar comprobaciones automatizadas sobre páginas web. Está pensado como punto de partida y herramienta de aprendizaje; los reportes no certifican conformidad WCAG.

## Requisitos y preparación

El README del repositorio indica Python 3.10 o superior y Google Chrome. Instala dependencias desde la raíz con “pip install -r requirements.txt”. Los requisitos incluyen Selenium, pytest, pytest-html y openpyxl. Selenium Manager resuelve el controlador del navegador durante ejecución cuando el entorno lo permite.

## Comandos principales

- Escaneo WCAG configurado, visible: “python scan.py https://example.com/”.
- Escaneo completo en modo headless: “python scan.py https://example.com/ --headless”.
- Escaneo de contraste de texto: “python scan_contrast.py https://example.com/”.
- Nombre de archivos propio: agrega “--name nombre_del_reporte”.
- Solo pruebas unitarias: “pytest -m unit”.
- Recorrido teclado: “pytest -m keyboard”.
- Auditoría SauceDemo: “pytest -m audit”.
- Comparación demo W3C antes/después: “pytest -m demo”.
- Suite completa: “pytest”.
- Hacer más observables acciones en pruebas: “pytest --slow-mo 3”.

Los escaneos CLI muestran el navegador por defecto; “--headless” lo oculta. Las opciones de pytest están en conftest.py. El escaneo inspecciona el DOM y estado presentes al correr axe; no abre por sí mismo todos los menús ni completa todas las rutas de una aplicación.

## Qué generan los escaneos

En reports/accessibility/ se guardan:

- HTML: resumen visual, errores y, para contraste, pares y sugerencias.
- JSON: resumen, violaciones y auditoría de contraste serializada.
- XLSX: hojas Resumen, Hallazgos, Contraste y Paleta.
- suggestions.css: overrides propuestos para contrastes con datos HEX compatibles.

Las propuestas CSS no se inyectan ni se aplican automáticamente. Revisá contexto, selectores, cascada, responsive y estados interactivos. Archivos de reportes y el informe de pytest están ignorados por Git en esta configuración.

## Configuración

config/settings.py contiene navegador por defecto, tamaño de ventana, timeouts, WCAG_TAGS, URLs de demostración y carpeta de reportes. Las credenciales de SauceDemo usan variables de entorno SAUCE_USER y SAUCE_PASSWORD con valores de demostración por defecto; no uses credenciales reales ni las publiques. Para otro navegador, pytest admite “--browser firefox” o “--browser edge”.

## Pruebas y CI

Los tests están marcados como unit, demo, audit o keyboard. El workflow .github/workflows/accessibility-tests.yml corre pruebas unitarias y pruebas de navegador headless en GitHub Actions y carga los reportes como artefacto incluso si el job falla. Un job verde confirma que esos checks codificados terminaron bien; no es una certificación WCAG.

## Estructura

| Ruta | Responsabilidad |
| --- | --- |
| scan.py | CLI de escaneo WCAG configurado. |
| scan_contrast.py | CLI para regla de contraste de texto. |
| config/settings.py | Opciones, etiquetas, URLs de demo y timeouts. |
| conftest.py | Opciones pytest, navegador y fixtures de escaneo. |
| utils/axe.py | Inyección y ejecución de axe-core. |
| utils/report.py | Resumen, sugerencias y formatos HTML/JSON/XLSX/CSS. |
| tests/ | Pruebas de reporte, teclado, auditoría y demo comparativa. |
| vendor/axe.min.js | Versión de axe-core incluida localmente. |

## Límites conocidos

- Un escaneo analiza solo la página y estado alcanzados; contenido lazy, diálogos cerrados, iframes, Shadow DOM o estados no activados pueden quedar fuera o necesitar revisión.
- La regla automática de color-contrast no es un inventario de todos los colores gráficos y puede dejar casos incomplete.
- Selectores sugeridos pueden ser frágiles y no equivalen a arreglar el sistema de diseño.
- La automatización no puede valorar por completo significado de alternativas, calidad de contenido, facilidad de uso, experiencia real con tecnologías de asistencia o todos los criterios WCAG.
- El sitio externo, navegador, red, cookies y contenido cambian; los resultados pueden variar por ejecución.

Para el proceso recomendado, volvé a [How-to-test](How-to-test), [Color contrast](Color-contrast) y [Reading axe reports](Reading-axe-reports). Fuentes: https://www.w3.org/WAI/test-evaluate/ y https://www.w3.org/TR/WCAG22/.