# .agents

Estructura neutral para asistentes de IA.

## Contenido

- `skills/`: instrucciones especializadas cargables por tarea.
- `agents/`: perfiles de agentes o revisores.
- `commands/`: prompts operativos reutilizables.
- `hooks/`: checklists para antes/despues de tareas, commits y PRs.

## Uso

Cada asistente debe empezar por `AGENTS.md` y despues cargar solo el contexto necesario desde esta carpeta.
