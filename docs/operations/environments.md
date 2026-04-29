# Entornos

## Local

Uso previsto:

- Desarrollo individual.
- Documentos de prueba anonimizados.
- Ollama local si se valida.
- MySQL local mediante Docker Compose en fase posterior.

## Dev

Uso previsto:

- Integracion temprana.
- Datos sinteticos o anonimizados.
- Validacion de flujos completos.

## Reglas

- No usar documentos reales sin autorizacion.
- No mezclar credenciales entre entornos.
- Mantener `.env.example` como contrato documentado, no como secreto.
- Cualquier nuevo entorno debe documentarse aqui.
