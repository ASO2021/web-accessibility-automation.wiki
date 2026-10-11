# Project guide

This Python project uses Selenium, pytest, and a locally bundled copy of axe-core to run automated checks on web pages. It is an educational starting point and testing aid; its reports do not certify WCAG conformance.

## Requirements and setup

The repository README specifies Python 3.10 or later and Google Chrome. From the project root, install dependencies with `pip install -r requirements.txt`. Requirements include Selenium, pytest, pytest-html, and openpyxl. Selenium Manager resolves the browser driver at runtime when the environment permits.

## Main commands

- Run the configured WCAG scan with a visible browser: `python scan.py https://example.com/`.
- Run the scan headlessly: `python scan.py https://example.com/ --headless`.
- Run the text-contrast scan: `python scan_contrast.py https://example.com/`.
- Choose an output name: add `--name report_name`.
- Run unit tests only: `pytest -m unit`.
- Run keyboard tests: `pytest -m keyboard`.
- Run the SauceDemo audit: `pytest -m audit`.
- Run the W3C before/after demo comparison: `pytest -m demo`.
- Run the full suite: `pytest`.
- Slow down pytest browser actions for observation: `pytest --slow-mo 3`.

The CLI scans show the browser by default; `--headless` hides it. Pytest options are defined in `conftest.py`. A scan evaluates the DOM and state present when axe runs; it does not open every menu or complete every application flow on its own.

## Scan outputs

Reports are written to `reports/accessibility/`:

- HTML: visual summary and findings; the contrast scan also includes pairs and suggestions.
- JSON: summary, violations, and serialized contrast audit.
- XLSX: Summary, Findings, Contrast, and Palette sheets.
- `suggestions.css`: proposed overrides for contrast pairs with compatible HEX data.

CSS proposals are not injected or applied automatically. Review their context, selectors, cascade, responsive behavior, and interaction states. In this configuration, report files and the pytest report are ignored by Git.

## Configuration

`config/settings.py` contains the default browser, window size, timeouts, `WCAG_TAGS`, demo URLs, and report directory. SauceDemo credentials use the `SAUCE_USER` and `SAUCE_PASSWORD` environment variables, with demo defaults; do not use or publish real credentials. For another browser, pytest accepts `--browser firefox` or `--browser edge`.

## Tests and CI

Tests are marked `unit`, `demo`, `audit`, or `keyboard`. The workflow `.github/workflows/accessibility-tests.yml` runs unit tests and headless browser tests in GitHub Actions and uploads reports as an artifact even if the job fails. A green job means those encoded checks completed successfully; it is not WCAG certification.

## Project structure

| Path | Responsibility |
| --- | --- |
| `scan.py` | CLI for the configured WCAG scan. |
| `scan_contrast.py` | CLI for the text-contrast rule. |
| `config/settings.py` | Options, tags, demo URLs, and timeouts. |
| `conftest.py` | Pytest options, browser, and scan fixtures. |
| `utils/axe.py` | Injects and runs axe-core. |
| `utils/report.py` | Summary, suggestions, and HTML/JSON/XLSX/CSS formats. |
| `tests/` | Report, keyboard, audit, and demo comparison tests. |
| `vendor/axe.min.js` | Bundled axe-core version. |

## Known limitations

- A scan covers only the page and state reached; lazy content, closed dialogs, iframes, Shadow DOM, or inactive states may be missed or need further review.
- The automated text-contrast rule is not an inventory of all graphical colors and may return incomplete cases.
- Suggested selectors can be fragile and are not a fix to the design system.
- Automation cannot fully assess the meaning of alternatives, content quality, ease of use, real assistive-technology experience, or every WCAG criterion.
- External sites, browsers, networks, cookies, and content change; results can vary between runs.

For the recommended process, see [How to test](How-to-test), [Color contrast](Color-contrast), and [Reading axe reports](Reading-axe-reports). References: https://www.w3.org/WAI/test-evaluate/ and https://www.w3.org/TR/WCAG22/.