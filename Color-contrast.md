# Color contrast: measuring, interpreting, and fixing

Contrast is a luminance relationship between foreground and background, not a property of color in isolation. Two hues can look different yet have luminances too similar for legible text.

## Text: WCAG 2.2, criterion 1.4.3 (AA)

- Normal text: minimum ratio **4.5:1**.
- Large text: minimum **3:1**. WCAG defines large-scale text as at least 18 pt (about 24 CSS px) or 14 pt bold (about 18.67 CSS px), subject to the normative definition.
- The criterion includes specific exceptions, including incidental text, logos/brand names, and text that is part of a significant visual image. Consult the normative text; do not infer an exception simply because a color is part of a brand.
- Placeholder text, hover text, and focus-state text should also be considered when present.

Sources: https://www.w3.org/TR/WCAG22/#contrast-minimum and https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html.

## Components and graphics: criterion 1.4.11 (AA)

The criterion requires at least **3:1** between adjacent colors for visual information needed to identify user interface components and their states, and for parts of graphics needed to understand the content. Normative exceptions include, for example, inactive components and essential presentations. The 4.5:1 text threshold does not apply to these elements: first identify which criterion governs the case.

Sources: https://www.w3.org/TR/WCAG22/#non-text-contrast and https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html.

## How it is calculated

WCAG uses the relative luminance of sRGB colors. Each sRGB channel is linearized and luminance is calculated with weighted channels; then:

**ratio = (lighter L + 0.05) / (darker L + 0.05)**

The result ranges from 1:1 to 21:1. Thresholds are boundaries and are not rounded up to pass: for example, 4.499:1 does not meet 4.5:1. For conformance decisions, use the underlying/rendered colors as specified by the criterion, not screenshot antialiasing.

## Recommended workflow

1. Identify the text, control, or graphical information and the applicable criterion.
2. Record foreground, background, font size/weight when axe reports it, state, and element.
3. Compare against the relevant threshold and check exceptions in the normative source.
4. If the background is an image, gradient, transparency, overlay, or cannot be determined, do not invent a HEX pair: flag manual review and inspect the real context.
5. Change source variables/tokens or component styles; avoid fragile one-page selectors.
6. Retest all affected backgrounds, themes, and states; check that other components have not lost contrast.

## What this project does

`python scan_contrast.py URL` runs the axe-core `color-contrast` rule on the loaded page, prints results, and generates HTML, JSON, Excel, and suggested CSS. axe may report PASS, FAIL, or incomplete items requiring review. The Palette sheet lists contrast pairs axe could process; it is not an inventory of every decorative color and does not test states that are not visible or loaded.

Suggestions are **not applied**. They are calculated from known HEX data and may produce DOM-specific selectors; do not use them in production without checking the selector, CSS cascade, background context, hover/focus states, and design. If axe cannot determine the background, human inspection is needed.

## axe's specific coverage for contrast

The axe-core `color-contrast` rule evaluates text contrast and is associated with WCAG 1.4.3; it must not be treated as an automated check of criterion 1.4.11 for non-text contrast. For controls, states, and necessary graphics, identify adjacent colors and manually review 1.4.11 as applicable. Transparency, gradients, pseudo-elements, borders, overlays, and content outside the viewport may limit what the rule can determine; treat incomplete results or unresolved backgrounds as pending review, not as passes.

Sources: [axe-core color-contrast rule definition](https://github.com/dequelabs/axe-core/blob/44f5b6c5ef14bb02659bf3a47f6ef04d83dd2faa/lib/rules/color-contrast.json) · [Deque axe 4.10: color-contrast](https://dequeuniversity.com/rules/axe/4.10/color-contrast).

## Primary sources

- WCAG 2.2 1.4.3: https://www.w3.org/TR/WCAG22/#contrast-minimum
- WCAG 2.2 1.4.11: https://www.w3.org/TR/WCAG22/#non-text-contrast
- Understanding 1.4.3: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Understanding 1.4.11: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- axe-core: https://github.com/dequelabs/axe-core