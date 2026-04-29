# GestorDocumental

GestorDocumental sera una aplicacion para consultar, analizar y enriquecer informacion de documentos almacenados inicialmente en un directorio local.

## Estado actual

Fase 1: estructura de trabajo para asistentes de IA, GitHub y Spec Driven Development.

En esta fase no hay codigo de aplicacion. El repositorio contiene las reglas, plantillas y guias que usaran las personas y asistentes para construir el producto con trazabilidad.

## Stack previsto

- Frontend: React.
- Backend: FastAPI.
- Base de datos: MySQL.
- IA local objetivo: Ollama, pendiente de validacion.
- Fase posterior: base vectorial para busqueda semantica y relaciones entre documentos.
- Entornos iniciales: local y dev.
- Contenedores: Docker y Docker Compose.

## Estructura

```text
.
├── .agents/        # Skills, comandos, hooks y perfiles para asistentes
├── .github/        # Plantillas, CODEOWNERS, dependabot y workflows
├── docs/           # Guias de arquitectura, seguridad, desarrollo, IA y operaciones
├── specs/          # Especificaciones por funcionalidad
├── frontend/       # Futura aplicacion React
├── backend/        # Futura API FastAPI
├── database/       # Futura gestion de base de datos
└── documents/      # Directorios locales de documentos de desarrollo
```

## Flujo de desarrollo

1. Crear una spec desde `specs/_template/`.
2. Completar requisitos, diseno, tareas y aceptacion.
3. Revisar arquitectura y seguridad.
4. Implementar en ramas pequenas.
5. Abrir PR con la plantilla del repositorio.
6. Hacer merge solo cuando la Definition of Done este cumplida.

## Documentacion principal

- [AGENTS.md](AGENTS.md): reglas base para asistentes.
- [Modelo operativo de asistentes](docs/ai/assistant-operating-model.md).
- [Arquitectura](docs/architecture/overview.md).
- [Buenas practicas](docs/development/best-practices.md).
- [Seguridad](docs/security/security-guidelines.md).
- [Spec Driven Development](.agents/skills/spec-driven-development/SKILL.md).
