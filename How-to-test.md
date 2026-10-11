# Cómo evaluar una página sin sobreinterpretar el escaneo

Una evaluación sólida tiene alcance definido, evidencia reproducible y una combinación de herramientas y revisión humana. Esta guía es un flujo práctico; para evaluar conformidad de un sitio completo, seguí [WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/).

## 1. Definí el alcance

Antes de probar, registrá:

- Producto, URL y entorno (producción, staging u otro).
- Fecha, navegador, sistema operativo y viewport.
- Versión WCAG y nivel que se pretende evaluar.
- Páginas, componentes y recorridos incluidos y excluidos.
- Estados relevantes: inicial, validación, error, éxito, expandido, seleccionado, con foco y responsive.
- Autenticación o datos de prueba necesarios; nunca incluyas credenciales reales en evidencias.

Una única URL o captura no representa automáticamente una aplicación entera. Para muestreo formal, consultá el proceso WCAG-EM.

## 2. Explorá la experiencia

Recorré la página como una persona usuaria: entendé la estructura, encontrá controles, completá tareas y observá cómo cambian los estados. Identificá contenido dinámico, iframes, contenido externo y elementos que se cargan al desplazarse o interactuar. Anotá lo que el escaneo no podrá ver si no se activa antes.

## 3. Ejecutá automatización

En este repositorio, axe-core se ejecuta dentro de Selenium sobre el DOM actual. Instalá dependencias con “pip install -r requirements.txt”. Ejemplos:

- “python scan.py https://example.com/” ejecuta las etiquetas WCAG configuradas.
- “python scan_contrast.py https://example.com/” ejecuta el chequeo de contraste de texto.
- “python scan_contrast.py https://example.com/ --headless” oculta el navegador.
- “pytest -m unit” corre las pruebas unitarias.
- “pytest” corre la suite completa, incluidos recorridos de navegador.

El navegador es visible por defecto; “--slow-mo 3” agrega pausas durante las pruebas de pytest. La configuración de navegador y etiquetas está en config/settings.py.

## 4. Revisá cada resultado

Abrí los reportes JSON y HTML; para contraste también se genera Excel y CSS sugerido. Verificá la página, el estado, el selector, el contexto y el criterio. Tratá “incomplete” como revisión pendiente. Un selector o una recomendación de CSS no reemplaza la inspección del componente y su diseño.

## 5. Completá pruebas manuales

Como mínimo, recorré los flujos principales con teclado y comprobá foco, orden, operación, nombres/etiquetas y mensajes. Probá ampliación y reflow cuando sea pertinente. Usá lector de pantalla y tecnologías de asistencia relevantes para el producto. WAI advierte que las herramientas ayudan pero ninguna determina por sí sola si un sitio cumple; se requiere evaluación humana: https://www.w3.org/WAI/test-evaluate/.

## 6. Corregí y repetí

Registrá el hallazgo, acordá una solución con diseño/desarrollo, probá el cambio en los estados afectados y repetí las mismas verificaciones. Asegurate de que la corrección no introduzca regresiones de color, foco, teclado o contenido. Conservá las salidas como evidencia de alcance acotado, no como certificación.

## Checklist de cierre

- [ ] Alcance, versión, nivel y estados documentados.
- [ ] Escaneos automáticos revisados; los casos incompletos tienen decisión/evidencia.
- [ ] Teclado probado en recorridos clave.
- [ ] Contenido y mensajes revisados en contexto.
- [ ] Hallazgos con pasos y elementos reproducibles.
- [ ] Reprueba posterior a la corrección.
- [ ] Limitaciones y áreas no cubiertas informadas.

## Fuentes

- WAI, evaluación: https://www.w3.org/WAI/test-evaluate/
- WAI, WCAG-EM: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/