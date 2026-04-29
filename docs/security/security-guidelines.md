# Guia de seguridad

## Principios

- Minimo privilegio.
- Defensa en profundidad.
- Datos sensibles fuera del repositorio.
- Procesamiento auditable.
- Modelos IA tratados como sistemas no deterministas y no confiables.

## Documentos

- No versionar documentos reales.
- No registrar contenido completo de documentos por defecto.
- No exponer rutas absolutas locales por API.
- Limitar lectura a directorios permitidos.
- Validar extension y tipo real del fichero.

## Backend futuro

- Validar entradas con esquemas.
- Sanitizar nombres de archivo.
- Evitar path traversal.
- Separar errores internos de respuestas HTTP.
- Definir limites de tamano y tiempo de procesamiento.

## IA

- No enviar documentos a servicios externos sin aprobacion.
- Registrar proveedor/modelo usado.
- Tratar prompts y respuestas como datos de auditoria.
- No confiar en metadatos generados por IA para decisiones criticas sin validacion.

## Secretos

- Usar variables de entorno.
- Mantener `.env` fuera de Git.
- Rotar secretos si se exponen.
- No poner claves en issues, specs ni PRs.
