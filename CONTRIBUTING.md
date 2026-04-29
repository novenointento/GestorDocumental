# Contribuir a GestorDocumental

## Antes de empezar

- Lee [AGENTS.md](AGENTS.md).
- Revisa si existe una spec en `specs/`.
- Si la tarea cambia comportamiento de producto, crea o actualiza una spec.
- Si la tarea cambia una decision estructural, crea o actualiza un ADR.

## Ramas

Usar nombres descriptivos:

- `docs/estructura-asistentes`
- `feat/analisis-pdf`
- `fix/metadatos-docx`
- `chore/configuracion-ci`

## Commits

Usar Conventional Commits. Ejemplos:

- `docs: definir modelo operativo de asistentes`
- `feat: anadir extractor de texto pdf`
- `fix: normalizar fechas de documentos`
- `test: cubrir analisis de xlsx`

## Pull requests

Cada PR debe incluir:

- Spec o issue relacionada.
- Resumen funcional.
- Cambios tecnicos relevantes.
- Pruebas o verificaciones realizadas.
- Riesgos y mitigaciones.
- Capturas si toca UI.

## Revisiones

La revision debe priorizar:

- Correctitud del comportamiento.
- Seguridad y privacidad documental.
- Simplicidad arquitectonica.
- Mantenibilidad.
- Cobertura de pruebas proporcionada al riesgo.
