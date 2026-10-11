# Reporting accessibility findings teams can reproduce and fix

A useful report describes the observed problem, who and what task may be affected, how to reproduce it, the evidence, and the expected result. Linking a WCAG criterion can explain the barrier, but does not replace steps or evidence.

## Finding template

**Title:** [component/action] — [observable barrier]  
**Product and scope:** [URL/page, environment, version/build, component]  
**Environment:** [browser/version, operating system, viewport, assistive technology if relevant]  
**Precondition:** [starting page, open dialog, validation state, focus, etc.]  
**Steps to reproduce:**  
1. [action and key/pointer]  
2. [action]  
3. [observed result]

**Actual result:** [what happened, affected selector/region, exact message]  
**Expected result:** [what the person needs to perceive or do]  
**Related criterion:** [ID, name, WCAG version/level; candidate until verified]  
**Task impact:** [specific barrier; do not assume every person has the same experience]  
**Evidence:** [screenshot/video/log/report; final URL and state; protect personal data]  
**Coverage:** [pages/states checked and not checked]  
**Initial recommendation:** [change to investigate; do not prescribe color without knowing background/context]  
**Post-fix validation:** [same steps, result, and regressions to check]

## Prioritization

Prioritize with the team based on whether essential tasks are blocked, scope, frequency, affected users, available alternatives, and regression risk. Record axe's technical impact, the related WCAG criterion, and product priority separately. Do not automatically map axe's “critical/serious” impact to final severity without context.

## Evidence practices

- Use concrete steps; note whether the issue depends on zoom, viewport, state, or interaction.
- Screenshots are supplementary; they do not replace text, measured ratio, observed navigation, or a key sequence.
- For contrast, record colors, ratio, content type, and actual background; state whether the evidence came from axe or manual measurement.
- For keyboard/screen-reader issues, record the key/command and observable announcement; identify the browser and assistive technology.
- Avoid sensitive data, real identifiers, banking information, and secrets in public reports.
- If the issue cannot be reproduced, the rule is inapplicable, or the result is incomplete, document the uncertainty instead of marking it confirmed.

## After a fix

Repeat the reproduction with the same environment and state; confirm the fix and explore related states. A visual change may affect hover, focus, dark theme, or overlapping content. Rerunning axe adds evidence but does not by itself validate user experience or overall conformance.

## References

- W3C, evaluation report template: https://www.w3.org/WAI/test-evaluate/report-template/
- WCAG-EM: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/
- WAI, combining expertise: https://www.w3.org/WAI/test-evaluate/combined-expertise/