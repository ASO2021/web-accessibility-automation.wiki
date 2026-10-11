# How to test a page without overinterpreting a scan

A sound evaluation has a defined scope, reproducible evidence, and a combination of tools and human review. This is a practical workflow; for evaluating a site's conformance, follow [WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/).

## 1. Define the scope

Before testing, record:

- Product, URL, and environment (production, staging, or other).
- Date, browser, operating system, and viewport.
- WCAG version and target conformance level.
- Pages, components, and flows included and excluded.
- Relevant states: initial, validation, error, success, expanded, selected, focused, and responsive.
- Any authentication or test data needed; never include real credentials in evidence.

A single URL or screenshot does not automatically represent an entire application. For formal sampling, consult the WCAG-EM process.

## 2. Explore the experience

Navigate the page as a user would: understand its structure, locate controls, complete tasks, and observe state changes. Identify dynamic content, iframes, external content, and elements loaded on scroll or interaction. Note what the scan cannot see unless it is activated first.

## 3. Run automated checks

In this repository, axe-core runs through Selenium against the current DOM. Install dependencies with `pip install -r requirements.txt`. Examples:

- `python scan.py https://example.com/` runs the configured WCAG tags.
- `python scan_contrast.py https://example.com/` runs the text-contrast check.
- `python scan_contrast.py https://example.com/ --headless` hides the browser.
- `pytest -m unit` runs unit tests.
- `pytest` runs the full suite, including browser flows.

The browser is visible by default; `--slow-mo 3` adds pauses during pytest runs. Browser and tag settings are in `config/settings.py`.

## 4. Review every result

Open the JSON and HTML reports; the contrast scan also generates Excel and suggested CSS. Verify the page, state, selector, context, and criterion. Treat `incomplete` as pending review. A selector or CSS suggestion does not replace inspecting the component and its design.

## 5. Complete manual testing

At minimum, use the keyboard to complete key flows and check focus, order, operability, names/labels, and messages. Test zoom and reflow where relevant. Use a screen reader and assistive technologies relevant to the product. WAI notes that tools are helpful but no tool alone determines whether a site conforms; human evaluation is required: https://www.w3.org/WAI/test-evaluate/.

## 6. Fix and retest

Record the finding, agree on a solution with design/development, test the change in affected states, and repeat the same checks. Ensure the fix does not introduce regressions in color, focus, keyboard operation, or content. Keep outputs as evidence of limited scope, not as certification.

## Closing checklist

- [ ] Scope, version, level, and states documented.
- [ ] Automated scans reviewed; incomplete cases have a decision/evidence.
- [ ] Keyboard tested on key flows.
- [ ] Content and messages reviewed in context.
- [ ] Findings include reproducible steps and elements.
- [ ] Retest completed after fixes.
- [ ] Limitations and uncovered areas reported.

## Sources

- WAI, evaluation: https://www.w3.org/WAI/test-evaluate/
- WAI, WCAG-EM: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/