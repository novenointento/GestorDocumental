# Modelo operativo para asistentes de IA

## Objetivo

Permitir que distintos asistentes trabajen en el repositorio con reglas comunes, trazabilidad y seguridad.

## Orden de lectura recomendado

1. `AGENTS.md`.
2. `README.md`.
3. Spec activa en `specs/`.
4. Skill aplicable en `.agents/skills/`.
5. Documentos de arquitectura, seguridad o desarrollo segun la tarea.

## Reglas de actuacion

- Confirmar la fase del proyecto antes de implementar.
- No crear codigo de aplicacion en fase documental.
- Trabajar desde specs para cambios funcionales.
- Mantener cambios acotados.
- Explicar decisiones en documentos existentes o ADRs.
- No inventar dependencias ni servicios externos sin decision.

## Salidas esperadas

Para tareas de documentacion:

- Archivos creados o modificados.
- Motivo de los cambios.
- Riesgos pendientes.

Para tareas de implementacion futura:

- Spec enlazada.
- Cambios por capa.
- Pruebas ejecutadas.
- Impacto de seguridad.
- PR preparado.

## Compatibilidad multi-asistente

La carpeta `.agents/` evita depender de un proveedor concreto. Cada herramienta puede mapear:

- `skills/` a instrucciones especializadas.
- `commands/` a prompts reutilizables.
- `hooks/` a listas de comprobacion.
- `agents/` a perfiles de revision o ejecucion.
