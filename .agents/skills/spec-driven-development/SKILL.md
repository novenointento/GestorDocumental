---
name: spec-driven-development
description: Usar cuando una tarea implique crear, modificar o implementar funcionalidad en GestorDocumental mediante specs, requisitos, diseno tecnico, tareas y criterios de aceptacion.
---

# Spec Driven Development

## Objetivo

Convertir ideas en trabajo trazable antes de implementar.

## Flujo

1. Crear una carpeta `specs/NNN-nombre-corto/`.
2. Copiar la estructura de `specs/_template/`.
3. Completar `spec.md` con problema, objetivos, alcance y requisitos.
4. Completar `design.md` con arquitectura, contratos, seguridad y alternativas.
5. Completar `tasks.md` con pasos pequenos.
6. Completar `acceptance.md` con escenarios verificables.
7. Solo despues implementar.

## Reglas

- Una spec debe poder revisarse sin leer codigo.
- Los criterios de aceptacion deben ser comprobables.
- Toda dependencia nueva debe justificarse.
- Todo cambio de arquitectura debe enlazar un ADR.
- La seguridad se revisa antes del PR, no al final del proyecto.

## Nombres

Usar formato:

```text
specs/001-indexar-documentos-locales/
specs/002-extraer-metadatos-pdf/
specs/003-generar-resumenes-ollama/
```

## Referencias

- `references/spec-quality-checklist.md`: checklist de calidad de specs.
- `references/task-breakdown.md`: guia para dividir tareas.
