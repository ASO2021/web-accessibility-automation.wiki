# Contraste de color: medir, interpretar y corregir

El contraste es una relación de luminancia entre un primer plano y el fondo, no una propiedad del color aislado. Dos colores distintos en tono pueden tener luminancias demasiado parecidas para leerse bien.

## Texto: WCAG 2.2, criterio 1.4.3 (AA)

- Texto normal: ratio mínimo **4.5:1**.
- Texto grande: mínimo **3:1**. WCAG define texto grande como al menos 18 pt (aprox. 24 CSS px) o 14 pt (aprox. 18.67 CSS px) en negrita, salvo fuentes muy finas o inusuales según la definición normativa.
- El criterio contiene excepciones específicas, entre ellas texto incidental, logotipos/nombres de marca y texto que forma parte de una imagen de contenido visual significativo. Consultá el texto normativo; no infieras excepciones solo porque un color sea de marca.
- Placeholder, texto en hover y texto al recibir foco también deben considerarse cuando están presentes.

Fuente: https://www.w3.org/TR/WCAG22/#contrast-minimum y https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html.

## Componentes y gráficos: criterio 1.4.11 (AA)

El criterio requiere al menos **3:1** entre colores adyacentes para la información visual necesaria para identificar componentes de interfaz y sus estados, y para partes de gráficos necesarias para comprender el contenido. Hay excepciones normativas, por ejemplo componentes inactivos y presentaciones esenciales. No aplica el umbral 4.5:1 de texto a estos elementos: primero identificá qué criterio gobierna el caso.

Fuente: https://www.w3.org/TR/WCAG22/#non-text-contrast y https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html.

## Cómo se calcula

WCAG usa luminancia relativa de colores sRGB. Se linealiza cada canal sRGB y se calcula luminancia con sus ponderaciones; luego:

**ratio = (L más clara + 0.05) / (L más oscura + 0.05)**

El resultado va de 1:1 a 21:1. Los umbrales son límites, no se redondean para aprobar: por ejemplo, 4.499:1 no alcanza 4.5:1. Para decisiones de conformidad, usá colores subyacentes/renderizados según el criterio, no el suavizado de antialiasing de una captura.

## Flujo recomendado

1. Identificá texto, control o información gráfica y el criterio aplicable.
2. Registrá primer plano, fondo, tamaño/peso de texto cuando axe lo reporte, estado y elemento.
3. Compará contra el umbral aplicable y revisá excepciones en la fuente normativa.
4. Si el fondo es imagen, degradado, transparencia, contenido superpuesto o no puede determinarse, no inventes un par HEX: marcá revisión manual y comprueba el contexto real.
5. Cambiá variables/tokens o estilos del componente en el código fuente; evita selectores frágiles de una sola página.
6. Repite el test en todos los fondos, temas y estados afectados; revisa que los demás componentes no pierdan contraste.

## Qué hace este proyecto

“python scan_contrast.py URL” ejecuta la regla axe-core color-contrast en la página cargada, imprime resultados y genera HTML, JSON, Excel y un CSS de sugerencias. axe puede reportar PASS, FAIL o elementos incompletos que necesitan revisión. La hoja Paleta enumera pares de contraste que axe pudo procesar; no es un inventario de todo color decorativo, ni prueba estados que no estén visibles/cargados.

Las propuestas son **sugerencias no aplicadas**. Se calculan desde datos HEX conocidos y pueden producir selectores específicos del DOM; no las pegues a producción sin verificar el selector, CSS en cascada, contexto de fondo, estados hover/focus y diseño. Si axe no determina el fondo, la resolución requiere inspección humana.

## Fuentes

- WCAG 2.2 1.4.3: https://www.w3.org/TR/WCAG22/#contrast-minimum
- WCAG 2.2 1.4.11: https://www.w3.org/TR/WCAG22/#non-text-contrast
- Understanding 1.4.3: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Understanding 1.4.11: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- axe-core: https://github.com/dequelabs/axe-core

### Alcance específico de axe en contraste

La regla axe-core `color-contrast` evalúa contraste de texto y está asociada a WCAG 1.4.3; no debe interpretarse como una comprobación automática del criterio 1.4.11 para contraste no textual. Para controles, estados y gráficos necesarios, identifica los colores adyacentes y revisa manualmente 1.4.11 conforme al caso. La transparencia, gradientes, pseudo-elementos, bordes, capas superpuestas y contenido fuera del viewport pueden limitar lo que la regla determina; trata resultados incompletos o fondos que no puede resolver como pendientes de revisión, no como aprobación.

Fuentes: [definición de la regla color-contrast en axe-core](https://github.com/dequelabs/axe-core/blob/44f5b6c5ef14bb02659bf3a47f6ef04d83dd2faa/lib/rules/color-contrast.json) · [Deque axe 4.10: color-contrast](https://dequeuniversity.com/rules/axe/4.10/color-contrast).