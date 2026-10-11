# WCAG 2.2: understanding the criteria covered by our checks

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) is a W3C Recommendation. Its success criteria are organized into levels A, AA, and AAA. The level is part of the criterion, not a measure of overall quality. An evaluation should state the version, level, scope, and results.

This project configures axe-core with WCAG 2.0 A/AA, 2.1 A/AA, and 2.2 AA tags (see `config/settings.py`). This does not mean every criterion can be automated or that the report determines product conformance.

## Criteria relevant to this guide

| Criterion | Level | In brief | Type of review |
| --- | --- | --- | --- |
| [1.4.3 Contrast (Minimum)](https://www.w3.org/TR/WCAG22/#contrast-minimum) | AA | Minimum contrast between text/images of text and their background, subject to the criterion's exceptions. | Axe may detect some pairs; confirm context and incomplete cases. |
| [1.4.11 Non-text Contrast](https://www.w3.org/TR/WCAG22/#non-text-contrast) | AA | Contrast for visual information needed to identify UI components and states, and parts of graphics needed to understand content, within the criterion's scope. | Review controls, graphics, states, and adjacent colors; do not assume complete coverage. |
| [1.4.1 Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color) | A | Color must not be the only visual means of conveying information, indicating an action, or distinguishing an element. | Visual/contextual and state review. |
| [2.1.1 Keyboard](https://www.w3.org/TR/WCAG22/#keyboard) | A | All functionality must be operable through a keyboard, except for the criterion's path-dependent input exception. | Manual walkthrough and interaction testing. |
| [2.1.2 No Keyboard Trap](https://www.w3.org/TR/WCAG22/#no-keyboard-trap) | A | Keyboard focus can move away from a component; any non-standard method to exit must be communicated. | Manual; test entering and leaving dialogs/widgets. |
| [2.4.3 Focus Order](https://www.w3.org/TR/WCAG22/#focus-order) | A | Focus follows an order that preserves meaning and operability. | Manual review of flows and states. |
| [2.4.7 Focus Visible](https://www.w3.org/TR/WCAG22/#focus-visible) | AA | There is a mode in which the keyboard focus indicator is visible. | Visual review, including indicator contrast when 1.4.11 applies. |
| [2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum) | AA, WCAG 2.2 | The focused component is not entirely hidden by author-created content. | Check sticky headers, banners, overlays, and scrolling. |

This table is a summary; the normative text at each link takes precedence. Consult the criterion and WAI's “Understanding” guidance for all conditions, definitions, and exceptions.

## Conformance is not “axe passed”

WCAG conformance is determined for defined content and under WCAG's conformance requirements. A scan of one page and one state is partial evidence. WCAG-EM proposes defining scope, exploring the product, selecting pages, evaluating, and reporting; it is an evaluation methodology, not an extension of WCAG requirements: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/.

## Primary sources

- WCAG 2.2 Recommendation: https://www.w3.org/TR/WCAG22/
- Understanding Contrast (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Understanding Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- WAI, evaluation and tools: https://www.w3.org/WAI/test-evaluate/