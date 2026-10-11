# Teclado, foco y revisión con tecnología de asistencia

Esta página es una guía de prueba práctica, no una lista exhaustiva de WCAG. Las técnicas deben aplicarse al flujo real y contrastarse con el criterio normativo.

## Recorrido de teclado

Probá el flujo completo sin mouse, empezando desde la carga o recarga de la página:

1. Usá Tab para avanzar y Shift+Tab para retroceder. Observá si cada control operable recibe foco.
2. Confirmá que el indicador de foco se distingue visualmente del contenido y permanece visible.
3. Activá enlaces y botones con las teclas apropiadas (por convención suelen ser Enter para enlaces y Enter o Espacio para botones nativos).
4. En campos, ingresá y revisá texto; en listas y widgets, comprobá el patrón de teclado documentado por el componente.
5. Abrí diálogos y menús, verificá dónde empieza el foco y cómo se sale. Comprobá que no quede atrapado sin un mecanismo informado.
6. Completá los recorridos principales y estados de error/éxito; mirá si banners fijos u overlays ocultan el elemento enfocado.
7. Registrá orden, nombre/etiqueta accesible percibida, tecla usada, resultado y captura cuando aporte evidencia.

No hay un único orden de teclas válido para todos los widgets: preservá las convenciones de plataforma y usá el patrón específico del componente.

## Criterios WCAG relacionados

- [2.1.1 Teclado (A)](https://www.w3.org/TR/WCAG22/#keyboard): funcionalidad operable por interfaz de teclado, con la excepción del criterio para entradas que dependen del recorrido de movimiento.
- [2.1.2 Sin trampas para el teclado (A)](https://www.w3.org/TR/WCAG22/#no-keyboard-trap): debe poderse mover el foco fuera de componentes.
- [2.4.3 Orden del foco (A)](https://www.w3.org/TR/WCAG22/#focus-order): el orden conserva significado y operabilidad.
- [2.4.7 Foco visible (AA)](https://www.w3.org/TR/WCAG22/#focus-visible): existe un modo con indicador de foco visible.
- [2.4.11 Foco no oculto, mínimo (AA, WCAG 2.2)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum): el componente enfocado no queda totalmente oculto por contenido creado por el autor.
- [2.4.12 Foco no oculto, mejorado (AAA, WCAG 2.2)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-enhanced): requisito más estricto; no lo confundas con 2.4.11.

El indicador de foco como información visual también puede estar sujeto a 1.4.11 Non-text Contrast. Para alcance e interpretación, usá el texto normativo, no solo esta síntesis.

## Revisión complementaria con lector de pantalla

Con lector de pantalla y navegador compatibles con el producto, verifica que:

- Título de página, idioma, regiones, encabezados y orden de lectura ayuden a orientarse.
- Controles anuncien un nombre, rol y estado que reflejen su función y estado actual.
- Campos tengan instrucciones/etiquetas; errores se relacionen con el campo y sean perceptibles.
- Contenido que cambia (por ejemplo, resultado de una acción) pueda encontrarse y entenderse.
- Iconos informativos tengan alternativa apropiada; decorativos no agreguen ruido innecesario.

La combinación navegador/lector puede afectar el anuncio. Anotá el entorno y el comportamiento observado; no atribuyas automáticamente toda diferencia al sitio. Cuando sea posible, incluir personas usuarias de tecnologías de asistencia aporta evidencia de uso real (WAI: https://www.w3.org/WAI/test-evaluate/involving-users/).

## Pruebas existentes en este repositorio

La suite “tests/test_keyboard.py” verifica el orden de tabulación del login de SauceDemo y un login usando solo teclado. Ejecutá “pytest -m keyboard”. La automatización cubre solo los comportamientos codificados y el recorrido actual; no reemplaza una evaluación manual de otros componentes, navegadores o tecnologías de asistencia.

## Reportar un bloqueo

Incluí URL/estado, entorno, pasos con teclas, foco esperado y observado, resultado de la tarea, criterio candidato y evidencia. Evitá describir solo “no funciona con teclado”; indicá dónde se pierde operabilidad.

## Fuentes

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI, evaluación: https://www.w3.org/WAI/test-evaluate/
- Participación de usuarios: https://www.w3.org/WAI/test-evaluate/involving-users/