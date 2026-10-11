# Keyboard, focus, and assistive technology review

This page is a practical testing guide, not an exhaustive WCAG checklist. Apply techniques to real user flows and verify them against the normative criterion.

## Keyboard walkthrough

Test a complete flow without a mouse, starting from page load or reload:

1. Press Tab to move forward and Shift+Tab to move backward. Check whether every operable control receives focus.
2. Confirm that the focus indicator is visually distinguishable from the content and remains visible.
3. Activate links and buttons with appropriate keys (by convention, Enter for links and Enter or Space for native buttons).
4. Enter and review text in fields; for lists and widgets, check the keyboard pattern documented for that component.
5. Open dialogs and menus, check where focus starts and how to exit. Confirm that focus is not trapped without a communicated way out.
6. Complete key flows and error/success states; check whether fixed banners or overlays obscure the focused element.
7. Record focus order, perceived accessible name/label, key used, outcome, and a screenshot when it adds evidence.

There is no single valid key sequence for every widget: preserve platform conventions and use the component's specific pattern.

## Related WCAG criteria

- [2.1.1 Keyboard (A)](https://www.w3.org/TR/WCAG22/#keyboard): functionality is operable through a keyboard interface, with the criterion's exception for input dependent on movement paths.
- [2.1.2 No Keyboard Trap (A)](https://www.w3.org/TR/WCAG22/#no-keyboard-trap): focus can be moved away from components.
- [2.4.3 Focus Order (A)](https://www.w3.org/TR/WCAG22/#focus-order): order preserves meaning and operability.
- [2.4.7 Focus Visible (AA)](https://www.w3.org/TR/WCAG22/#focus-visible): there is a mode with a visible focus indicator.
- [2.4.11 Focus Not Obscured (Minimum) (AA, WCAG 2.2)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum): the focused component is not entirely hidden by author-created content.
- [2.4.12 Focus Not Obscured (Enhanced) (AAA, WCAG 2.2)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-enhanced): a stricter requirement; do not confuse it with 2.4.11.

The focus indicator as visual information may also be subject to 1.4.11 Non-text Contrast. Use the normative text for scope and interpretation, not only this summary.

## Complementary screen reader review

With a screen reader and browser combination compatible with the product, check that:

- Page title, language, regions, headings, and reading order support orientation.
- Controls announce a name, role, and state that reflect their function and current state.
- Fields have instructions/labels; errors are associated with the field and are perceivable.
- Changed content (for example, an action result) can be found and understood.
- Informative icons have appropriate alternatives; decorative icons do not add unnecessary noise.

Announcements can vary by browser/screen-reader combination. Record the environment and observed behavior; do not automatically attribute every difference to the site. Where possible, involving people who use assistive technologies adds evidence of real-world use (WAI: https://www.w3.org/WAI/test-evaluate/involving-users/).

## Existing tests in this repository

The `tests/test_keyboard.py` suite checks the tab order on the SauceDemo login and a login using only the keyboard. Run `pytest -m keyboard`. Automation covers only the coded behaviors and current flow; it does not replace manual evaluation of other components, browsers, or assistive technologies.

## Reporting a barrier

Include URL/state, environment, steps with keys, expected and observed focus, task outcome, candidate criterion, and evidence. Avoid only saying “keyboard does not work”; state where operability is lost.

## Sources

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI, evaluation: https://www.w3.org/WAI/test-evaluate/
- Involving users: https://www.w3.org/WAI/test-evaluate/involving-users/