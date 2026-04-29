# Buenas practicas de desarrollo

## Generales

- Cambios pequenos y revisables.
- Nombres claros antes que comentarios largos.
- Validar entradas en los bordes del sistema.
- No mezclar refactors grandes con cambios funcionales.
- Mantener la documentacion cerca de la decision.

## Backend FastAPI futuro

- Separar rutas HTTP de casos de uso.
- Usar modelos de entrada/salida explicitos.
- No filtrar excepciones internas al cliente.
- Registrar eventos tecnicos sin contenido documental sensible.
- Cubrir casos de uso con pruebas unitarias.

## Frontend React futuro

- Componentes pequenos y orientados a tareas.
- Estado local por defecto; estado global solo si aporta claridad.
- Manejar estados de carga, error y vacio.
- Accesibilidad basica desde el inicio.
- Contratos API centralizados.

## Datos

- No guardar duplicados innecesarios del contenido original.
- Versionar resultados derivados cuando cambie el modelo o extractor.
- Registrar procedencia de cada metadato.

## IA

- Tratar las respuestas de modelos como datos no confiables.
- Guardar modelo, prompt/version y fecha de generacion.
- Permitir reanalisis.
- Separar resumen, temas, entidades y metadatos.
