# Leer resultados de axe sin declarar más de lo que prueban

axe-core devuelve resultados agrupados por resultado de regla. La documentación define cuatro colecciones: “passes”, “violations”, “incomplete” e “inapplicable”. Revisá nodos, checks, selectores y contexto, no solo el contador.

## Colecciones del resultado axe-core

| Colección | Interpretación prudente |
| --- | --- |
| passes | Check superado para los nodos/condiciones que axe evaluó en ese estado. No es una aprobación de la página completa. |
| violations | Regla marcada como incumplida por el análisis automatizado. Inspeccioná el elemento y confirma que la regla aplica al contexto. |
| incomplete | axe no pudo confirmar PASS o FAIL de forma automática. Requiere revisión adicional; no lo cuentes como conforme. |
| inapplicable | No se encontraron nodos aplicables a esa regla en ese DOM. No significa que todos los criterios de accesibilidad hayan sido cubiertos. |

Un nodo suele contener “target” (selector), fragmento HTML, “any”, “all”, “none” y “failureSummary”. Los checks incluyen mensaje, impacto y, cuando corresponde, datos adicionales como colores y ratio. La estructura exacta depende de regla y versión; consultá la referencia de la versión instalada.

Fuente oficial axe: https://www.deque.com/axe/core-documentation/api-documentation/.

## Impacto no es un nivel de conformidad

Los niveles WCAG A/AA/AAA y el campo de impacto de axe contestan preguntas diferentes. “Critical”, “serious”, “moderate” o “minor” son la clasificación que usa axe para priorizar impacto potencial; no reemplazan el nivel del criterio, una evaluación del impacto de negocio ni el juicio de severidad del equipo. Los criterios tienen que vincularse con sus tags WCAG y verificarse en la fuente normativa.

## Cómo leer un resultado de contraste

- Identificá el selector/nodo y la condición visual donde se detectó.
- Compará foreground, background, ratio medido y ratio esperado cuando estén disponibles.
- Revisá el tamaño/peso de fuente y estados para confirmar el umbral correspondiente.
- Si faltan colores, el fondo es ambiguo o el resultado es incompleto, dejá la conclusión abierta y revisá manualmente.
- Una recomendación CSS generada es una propuesta, no una corrección aplicada ni una revalidación.

La hoja “Paleta” del Excel de este proyecto representa pares que el reporte pudo derivar de checks de contraste en passes, violations e incomplete. “Revisión manual” significa que no hay base suficiente para declarar el par aprobado o fallido. No es un inventario de todo color CSS ni de elementos no textuales.

## Reportar resultados reproducibles

Conservá la versión de axe, URL final, hora, navegador/viewport, estado de la página, selector, mensaje y evidencia. Si los resultados cambian, investigá cambios de contenido, estilos, estado, viewport y versiones antes de atribuir causa.

## Fuentes

- axe-core API: https://www.deque.com/axe/core-documentation/api-documentation/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI sobre límites de las herramientas: https://www.w3.org/WAI/test-evaluate/tools/selecting/