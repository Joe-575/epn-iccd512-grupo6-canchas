---
name: Reporte de Incidencia (Bug / QA)
about: Reportar un defecto detectado durante desarrollo, revisión o pruebas V&V
title: "fix(<modulo>): descripción breve del error"
labels: ["bug", "qa"]
assignees: []
---

## Información General (ISO/IEC/IEEE 12207 — Cláusulas 7.2.4 / 7.2.8)
- **Hito / Semana:** (ej. Semana 15 / Semana 16)
- **Módulo afectado:** (Auth / Catálogo / Reservas / Reportes / Frontend / BD)
- **Severidad:** [ ] Crítica | [ ] Alta | [ ] Media | [ ] Baja
- **Requisito o Caso de Prueba relacionado:** (ej. RF-04 / CA-03 / CP-05)

## Descripción del Problema
Explica de forma clara qué error está ocurriendo.

## Pasos para Reproducir
1. Ir a / enviar petición a `...`
2. Ingresar / enviar datos `...`
3. Ejecutar acción `...`
4. Observar el error

## Resultado Esperado
Qué debería ocurrir según el SRS y los criterios de aceptación.

## Resultado Actual
Qué ocurrió realmente (incluye código HTTP, mensaje de error o captura).

## Evidencia
Adjunta capturas de pantalla, logs o respuesta JSON de Postman/Thunder Client.

## Criterio de Cierre
- [ ] Error corregido en rama `fix/<incidencia>`
- [ ] Caso de prueba re-ejecutado y aprobado por QA
- [ ] Evidencia registrada si aplica en `tests/evidencias-vv/`
