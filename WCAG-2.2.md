# WCAG 2.2: cómo leer los criterios que probamos

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) es una Recomendación W3C. Sus criterios de éxito se organizan en niveles A, AA y AAA. El nivel es parte del criterio, no una medida de calidad global. Una evaluación debe declarar versión, nivel, alcance y resultados.

Este proyecto configura axe-core para etiquetas WCAG 2.0 A/AA, 2.1 A/AA y 2.2 AA (ver config/settings.py). Eso no implica que todos los criterios puedan automatizarse ni que el reporte determine conformidad del producto.

## Criterios relevantes para esta práctica

| Criterio | Nivel | Qué pide, en breve | Tipo de revisión |
| --- | --- | --- | --- |
| [1.4.3 Contraste mínimo](https://www.w3.org/TR/WCAG22/#contrast-minimum) | AA | Contraste mínimo entre texto e imagen de texto y su fondo, con excepciones definidas por el criterio. | Axe puede detectar ciertos pares; confirmar contexto y casos incompletos. |
| [1.4.11 Contraste no textual](https://www.w3.org/TR/WCAG22/#non-text-contrast) | AA | Contraste de información visual necesaria para identificar componentes UI y estados, y de partes gráficas necesarias para comprender contenido, según alcance del criterio. | Revisar controles, gráficas, estados y colores adyacentes; no asumir cobertura total. |
| [1.4.1 Uso del color](https://www.w3.org/TR/WCAG22/#use-of-color) | A | El color no debe ser el único medio visual para transmitir información, indicar una acción o distinguir un elemento. | Revisión visual/contextual y de estados. |
| [2.1.1 Teclado](https://www.w3.org/TR/WCAG22/#keyboard) | A | Toda funcionalidad debe operarse por teclado, salvo excepciones del criterio para funciones dependientes de trayectoria. | Recorrido manual y pruebas de interacción. |
| [2.1.2 Sin trampas para el teclado](https://www.w3.org/TR/WCAG22/#no-keyboard-trap) | A | El foco debe poder salir de un componente usando teclado, y cualquier mecanismo no estándar para salir debe informarse. | Manual; recorrer entrada y salida de diálogos/widgets. |
| [2.4.3 Orden del foco](https://www.w3.org/TR/WCAG22/#focus-order) | A | El foco debe seguir un orden que preserve significado y operabilidad. | Manual sobre recorridos y estados. |
| [2.4.7 Foco visible](https://www.w3.org/TR/WCAG22/#focus-visible) | AA | Debe existir un modo donde el indicador de foco de teclado sea visible. | Revisión visual, incluyendo contraste del indicador cuando aplique 1.4.11. |
| [2.4.11 Foco no oculto (mínimo)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum) | AA, WCAG 2.2 | El componente con foco no puede quedar totalmente oculto por contenido creado por el autor. | Comprobar sticky headers, banners, overlays y desplazamiento. |

La tabla resume; el texto normativo de cada enlace prevalece. Para todas las condiciones, definiciones y excepciones, consultá el criterio y su guía WAI “Understanding”.

## Conformidad no es “pasó axe”

Conformidad WCAG se determina para contenido definido y bajo las condiciones de conformidad establecidas por WCAG. Un escaneo de una sola página y un solo estado es evidencia parcial. WCAG-EM propone definir alcance, explorar el producto, seleccionar páginas, evaluar y reportar; es metodología de evaluación, no una extensión de los requisitos WCAG: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/.

## Fuentes primarias

- Recomendación WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Comprender contraste mínimo: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Comprender contraste no textual: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- WAI, evaluación y herramientas: https://www.w3.org/WAI/test-evaluate/