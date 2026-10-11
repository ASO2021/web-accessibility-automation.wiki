# Registrar hallazgos que un equipo pueda reproducir y corregir

Un informe útil describe el problema observado, a quién y a qué tarea puede afectar, cómo reproducirlo, la evidencia y el resultado esperado. Vincular un criterio WCAG ayuda a explicar la barrera, pero no reemplaza los pasos ni la evidencia.

## Plantilla de hallazgo

**Título:** [componente/acción] — [barrera observable]  
**Producto y alcance:** [URL/página, ambiente, versión/build, componente]  
**Entorno:** [navegador, versión, sistema operativo, viewport, tecnología de asistencia si aplica]  
**Estado previo:** [página inicial, modal abierto, validación, foco, etc.]  
**Pasos para reproducir:**  
1. [acción y tecla/puntero]  
2. [acción]  
3. [resultado observado]

**Resultado actual:** [qué ocurrió, selector o región afectada, mensaje exacto]  
**Resultado esperado:** [qué necesita poder percibir o hacer la persona]  
**Criterio relacionado:** [ID, nombre, versión/nivel WCAG; candidato hasta verificar]  
**Impacto en la tarea:** [barrera concreta; no asumir experiencia de todas las personas]  
**Evidencia:** [captura/video/log/reporte; URL final y estado; proteger datos personales]  
**Alcance:** [estados/páginas comprobados y no comprobados]  
**Recomendación inicial:** [cambio a investigar; no prescribir color si fondo/contexto no se conocen]  
**Validación posterior:** [mismos pasos, resultado y regresiones a comprobar]

## Priorización

Priorizá con el equipo según bloqueo de tareas esenciales, alcance, frecuencia, usuarios afectados, alternativa disponible y riesgo de regresión. Registrá por separado el impacto técnico que axe asigna, el criterio WCAG relacionado y la prioridad del producto. No traduzcas automáticamente “critical/serious” de axe a severidad final sin contexto.

## Buenas prácticas de evidencia

- Usá pasos concretos; anotá si el problema depende de zoom, viewport, estado o interacción.
- Capturas complementan, pero no reemplazan texto, ratio, navegación observada o secuencia de teclas.
- Para contraste, registrá colores, ratio, tipo de contenido y fondo real; indica si el dato procede de axe o de medición manual.
- Para teclado/lector, anotá tecla/comando y anuncio observable; describe navegador y tecnología de asistencia.
- Evitá datos sensibles, identificadores reales, información bancaria y secretos en reportes públicos.
- Si no se reproduce, la regla no aplica o el resultado es incompleto, documentá la incertidumbre en vez de cerrar como confirmado.

## Después de corregir

Repite la reproducción con el mismo entorno y estado; confirma el arreglo y explora estados relacionados. Una corrección visual puede afectar hover, foco, tema oscuro o contenido superpuesto. Reejecutar axe aporta evidencia adicional, pero no valida por sí solo experiencia de usuario ni conformidad integral.

## Referencias

- W3C, plantilla de evaluación: https://www.w3.org/WAI/test-evaluate/report-template/
- WCAG-EM: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/
- WAI, evaluación combinando experiencia: https://www.w3.org/WAI/test-evaluate/combined-expertise/