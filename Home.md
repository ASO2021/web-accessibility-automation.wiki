# Web accessibility: from evidence to improvement

A practical, evidence-based guide to evaluating web pages, finding barriers, and communicating actionable findings. It combines W3C standards, automated checks, and manual review: **no automated result by itself demonstrates WCAG conformance**.

> **Editorial principle:** each normative criterion links to WCAG/WAI. Engineering recommendations are identified as practices, not presented as requirements of the standard.

## Start here

1. [How to test a page](How-to-test): scope, preparation, automated scans, and human review.
2. [WCAG 2.2: key criteria](WCAG-2.2): interpreting levels A/AA and criteria for contrast, keyboard, and focus.
3. [Color contrast](Color-contrast): ratios, exceptions, examples, and limits of automated analysis.
4. [Keyboard and focus](Keyboard-and-focus): a reproducible walkthrough and what to observe.
5. [Reading axe reports](Reading-axe-reports): `passes`, `violations`, `incomplete`, and `inapplicable`.
6. [Reporting and prioritizing findings](Reporting-findings): useful evidence, scope, and follow-up.
7. [This project](Project-guide): setup, commands, reports, and actual limitations.

## What “accessible” means in this guide

WCAG defines testable success criteria and conformance levels A, AA, and AAA. An evaluation should state the version, level, pages, states, and content included. This tool runs axe-core with WCAG A/AA tags configured in `config/settings.py`; that is an **automated filter**, not a complete WCAG-EM evaluation or a conformance claim.

## How to interpret results

- **Violation (`violation`)**: axe found an automated failure under a rule. Review the node and context before fixing it.
- **Manual review (`incomplete`)**: the tool could not reach a conclusive decision. Do not count it as a pass or a confirmed failure.
- **Pass (`pass`)**: the tested element passed that rule in the observed state; this does not mean the whole page is accessible.
- **Not applicable (`inapplicable`)**: no matching content was present for that rule in the analyzed state.
- **No automated findings** does not mean “no issues”: keyboard use, screen-reader experience, comprehension, content, and real task flows require human evaluation.

## Recommended workflow

**Define scope → explore pages and states → run automated checks → review manually → record evidence → fix → retest.** Repeat the evaluation on the same pages, states, and conditions to compare before and after. For formal evaluation of an entire site, use the [WCAG-EM methodology](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/).

## Normative and official sources

- [WCAG 2.2, W3C Recommendation](https://www.w3.org/TR/WCAG22/)
- [WAI: Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/)
- [WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/)
- [axe-core repository and documentation](https://github.com/dequelabs/axe-core)
- [The axe-core API: results](https://www.deque.com/axe/core-documentation/api-documentation/)

## Scope and responsibility

This wiki is educational technical material and documents this project's behavior. It does not replace legal advice, research with people with disabilities, or a comprehensive evaluation. The real needs of users and the product context should be part of the process.

## Go deeper

- [Reporting findings](Reporting-findings): a reproducible issue-report template.
- [Project guide](Project-guide): commands, structure, reports, and implementation limits.
