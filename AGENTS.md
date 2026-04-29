# AGENTS.md

Guia principal para cualquier asistente de IA que trabaje en GestorDocumental.

## Proposito del proyecto

GestorDocumental es un monorepo para construir una aplicacion que permita:

- Mostrar en un frontal React informacion de documentos almacenados inicialmente en un directorio local.
- Leer y analizar documentos desde un backend FastAPI.
- Extraer titulos, resumenes, metadatos, temas y relaciones.
- Persistir informacion estructurada en MySQL.
- Preparar una fase posterior con busqueda semantica, embeddings y base vectorial.

## Regla de fase actual

En esta fase no se debe implementar codigo de aplicacion. El trabajo permitido es:

- Estructura del repositorio.
- Documentacion tecnica y de producto.
- Plantillas de GitHub.
- Flujos de Spec Driven Development.
- Skills, comandos, hooks y perfiles para asistentes.
- Guias de arquitectura, seguridad, calidad y colaboracion.

## Idioma

La documentacion del proyecto se escribe en espanol. El codigo futuro podra usar nombres en ingles cuando sea idiomatico para el stack, pero los documentos operativos deben permanecer en espanol.

## Stack objetivo

- Monorepo.
- Frontend: React.
- Backend: FastAPI.
- Base de datos inicial: MySQL.
- IA local objetivo: Ollama, pendiente de decision definitiva.
- Fase posterior: almacenamiento vectorial para relaciones entre documentos y busqueda semantica.
- Entornos iniciales: local y dev.
- Contenedores: Docker y Docker Compose.

## Arquitectura propuesta

Usar una arquitectura modular con puertos y adaptadores:

- El backend FastAPI expone casos de uso de aplicacion.
- El dominio no depende de frameworks, bases de datos, motores de IA ni almacenamiento local.
- Los adaptadores implementan lectura de documentos, persistencia, modelos IA y servicios externos.
- El frontend React se organiza por funcionalidades y contratos de API, no por capas genericas gigantes.
- MySQL es la fuente transaccional de metadatos y resultados.
- La base vectorial futura se trata como adaptador reemplazable.

Ver [docs/architecture/overview.md](docs/architecture/overview.md).

## Flujo obligatorio de trabajo

Todo desarrollo funcional debe empezar por una spec:

1. Crear carpeta en `specs/NNN-nombre-corto/`.
2. Completar `spec.md`, `design.md`, `tasks.md` y `acceptance.md`.
3. Revisar impacto en arquitectura y seguridad.
4. Implementar tareas pequenas y verificables.
5. Actualizar pruebas, documentacion y changelog cuando aplique.
6. Preparar PR con trazabilidad a la spec.

No se deben crear features directamente desde una idea suelta.

## Reglas para asistentes

- Leer este archivo antes de modificar el repositorio.
- Revisar `docs/ai/assistant-operating-model.md` antes de tareas amplias.
- Usar las skills de `.agents/skills/` cuando encajen con la tarea.
- No sobrescribir cambios humanos sin confirmacion.
- Mantener cambios pequenos, trazables y revisables.
- No introducir dependencias nuevas sin justificarlo en la spec o ADR.
- No crear codigo de aplicacion durante la fase de estructura inicial.
- No incluir secretos, rutas personales sensibles ni documentos reales en commits.

## Directorios importantes

- `.agents/`: instrucciones, skills, comandos, hooks y perfiles para asistentes.
- `.github/`: plantillas y automatizaciones de GitHub.
- `docs/`: arquitectura, seguridad, desarrollo, producto, operaciones e IA.
- `specs/`: especificaciones por funcionalidad.
- `frontend/`: futura aplicacion React.
- `backend/`: futura API FastAPI.
- `database/`: futura gestion de esquema y datos.
- `documents/local/`: directorio local de documentos de ejemplo o desarrollo, no versionar documentos reales.

## Convencion de commits

Usar Conventional Commits:

- `docs: crear estructura inicial de asistentes`
- `feat: anadir analisis de documentos pdf`
- `fix: corregir lectura de metadatos docx`
- `test: cubrir extraccion de texto`
- `chore: actualizar dependencias`

Ver [docs/development/conventional-commits.md](docs/development/conventional-commits.md).

## Criterio de calidad

Un cambio no esta listo si no cumple:

- Spec o tarea enlazada.
- Criterios de aceptacion claros.
- Riesgos de seguridad revisados.
- Impacto de arquitectura documentado si aplica.
- Pruebas o verificacion manual descritas.
- PR claro y revisable.
