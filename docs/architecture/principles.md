# Principios de arquitectura

## Simplicidad primero

Usar abstracciones solo cuando reduzcan acoplamiento real o permitan reemplazar una dependencia prevista.

## Dominio protegido

Las reglas centrales no deben depender de:

- FastAPI.
- React.
- MySQL.
- Ollama.
- Librerias concretas de parsing.
- Sistema de ficheros local.

## Adaptadores reemplazables

Todo servicio externo o infraestructura se integra detras de puertos:

- Repositorios.
- Lectores de documentos.
- Extractores de texto.
- Analizadores IA.
- Vector stores.

## Observabilidad desde el inicio

Los procesos de analisis documental deben ser auditables:

- Documento origen.
- Version del extractor.
- Fecha de analisis.
- Modelo usado.
- Resultado generado.
- Errores y reintentos.

## Seguridad por defecto

No se procesan documentos fuera de rutas permitidas. No se exponen rutas absolutas en APIs publicas. No se registran contenidos completos salvo que haya una decision explicita.
