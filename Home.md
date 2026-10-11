# Accesibilidad web, de la evidencia a la mejora

Una guía práctica y verificable para evaluar páginas web con criterio, encontrar barreras y comunicar hallazgos que puedan corregirse. Combina estándares W3C, pruebas automatizadas y revisión manual: **ningún resultado automático, por sí solo, demuestra conformidad WCAG**.

> **Principio editorial:** cada criterio normativo enlaza a WCAG/WAI. Las recomendaciones de ingeniería se identifican como prácticas; no se presentan como requisitos del estándar.

## Empezar aquí

1. [Cómo evaluar una página](How-to-test): alcance, preparación, escaneo automatizado y revisión humana.
2. [WCAG 2.2: criterios clave](WCAG-2.2): cómo interpretar niveles A/AA y criterios de contraste, teclado y foco.
3. [Contraste de color](Color-contrast): ratios, excepciones, ejemplos y límites del análisis automático.
4. [Teclado y foco](Keyboard-and-focus): recorrido reproducible y qué observar.
5. [Entender los resultados de axe](Reading-axe-reports): `passes`, `violations`, `incomplete` e `inapplicable`.
6. [Registrar y priorizar hallazgos](Reporting-findings): evidencia útil, alcance y seguimiento.
7. [Este proyecto](Project-guide): instalación, comandos, reportes y límites reales.

## Qué significa “accesible” en esta guía

WCAG define criterios de éxito comprobables y niveles de conformidad A, AA y AAA. El objetivo de una evaluación debe declarar la versión, el nivel, las páginas, los estados y el contenido incluidos. Esta herramienta ejecuta axe-core con etiquetas WCAG A/AA configuradas en `config/settings.py`; eso es un **filtro automatizado**, no una evaluación completa WCAG-EM ni una declaración de conformidad.

## Reglas de lectura de resultados

- **Violación (`violation`)**: axe encontró un incumplimiento automático según una regla. Revisá el nodo y el contexto antes de corregir.
- **Revisión manual (`incomplete`)**: la herramienta no pudo decidir de forma concluyente. No lo cuentes como aprobado ni como fallo confirmado.
- **Aprobado (`pass`)**: el elemento comprobado satisface esa regla en ese estado observado; no implica que la página completa sea accesible.
- **No aplicable (`inapplicable`)**: no había contenido coincidente para esa regla en el estado analizado.
- **Sin hallazgos automáticos** no significa “sin problemas”: teclado, lector de pantalla, comprensión, contenido y flujos reales exigen evaluación humana.

## Flujo recomendado

**Definir alcance → explorar páginas y estados → automatizar checks → revisar manualmente → registrar evidencia → corregir → volver a probar.** Repetí la evaluación sobre las mismas páginas, estados y condiciones para poder comparar antes/después. Para evaluaciones formales de un sitio completo, usá la metodología [WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/).

## Fuentes normativas y oficiales

- [WCAG 2.2, Recomendación W3C](https://www.w3.org/TR/WCAG22/)
- [WAI: evaluar accesibilidad](https://www.w3.org/WAI/test-evaluate/)
- [WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/)
- [axe-core: repositorio y documentación](https://github.com/dequelabs/axe-core)
- [The axe-core API: resultados](https://www.deque.com/axe/core-documentation/api-documentation/)

## Alcance y responsabilidad

Esta wiki es material técnico educativo y documenta el comportamiento del proyecto; no sustituye asesoramiento legal, investigación con personas con discapacidad, ni una evaluación integral. Las necesidades reales de las personas usuarias y el contexto del producto deben formar parte del proceso.

## Profundizar

- [Registrar hallazgos](Reporting-findings): plantilla de reporte reproducible.
- [Guía del proyecto](Project-guide): comandos, estructura, informes y límites de esta implementación.
