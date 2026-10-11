# Reading axe reports without overstating what they prove

axe-core returns results grouped by rule outcome. Its documentation defines four collections: `passes`, `violations`, `incomplete`, and `inapplicable`. Review nodes, checks, selectors, and context—not just the counts.

## axe-core result collections

| Collection | Careful interpretation |
| --- | --- |
| passes | The check passed for the nodes/conditions axe evaluated in that state. This is not approval of the entire page. |
| violations | The automated analysis marked a rule as failed. Inspect the element and confirm the rule applies to the context. |
| incomplete | axe could not automatically confirm PASS or FAIL. Further review is required; do not count it as conforming. |
| inapplicable | No nodes applicable to that rule were found in that DOM. This does not mean all accessibility criteria were covered. |

A node often contains `target` (selector), an HTML snippet, `any`, `all`, `none`, and `failureSummary`. Checks include a message, impact, and, where applicable, additional data such as colors and ratio. The exact structure depends on the rule and version; consult the documentation for the installed version.

Official axe source: https://www.deque.com/axe/core-documentation/api-documentation/.

## Impact is not a conformance level

WCAG levels A/AA/AAA and axe's impact field answer different questions. “Critical,” “serious,” “moderate,” or “minor” are axe's classifications of potential impact for prioritization; they do not replace a criterion's level, a business-impact assessment, or the team's severity judgment. Map findings to WCAG criteria and verify them against the normative source.

## How to read a contrast result

- Identify the selector/node and the visual condition where it was detected.
- Compare foreground, background, measured ratio, and expected ratio when available.
- Review font size/weight and states to confirm the applicable threshold.
- If colors are missing, the background is ambiguous, or the result is incomplete, leave the conclusion open and review manually.
- Generated CSS advice is a proposal, not an applied fix or a revalidation.

This project's Excel “Palette” sheet represents pairs the report could derive from contrast checks in passes, violations, and incomplete results. “Manual review” means there is not enough basis to declare the pair a pass or failure. It is not an inventory of all CSS colors or non-text elements.

## Reporting reproducible results

Keep the axe version, final URL, time, browser/viewport, page state, selector, message, and evidence. If results change, investigate changes in content, styles, state, viewport, and versions before assigning a cause.

## Sources

- axe-core API: https://www.deque.com/axe/core-documentation/api-documentation/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI on tool limitations: https://www.w3.org/WAI/test-evaluate/tools/selecting/