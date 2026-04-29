# Arquitectura

## Decision propuesta

Usar una arquitectura modular con puertos y adaptadores, inspirada en arquitectura hexagonal y Clean Architecture, sin sobredimensionar el proyecto.

## Razones

- El analisis documental tendra dependencias cambiantes: parsers, OCR futuro, Ollama, modelos externos o base vectorial.
- La base de datos transaccional inicial y la base vectorial futura deben poder evolucionar por separado.
- FastAPI y React no deben dictar el modelo de dominio.
- Permite pruebas por casos de uso sin levantar toda la infraestructura.

## Backend

Capas recomendadas:

- `domain`: entidades, value objects y reglas puras.
- `application`: casos de uso, contratos de puertos y DTOs internos.
- `adapters`: MySQL, filesystem, parsers, Ollama, vector store futuro.
- `api`: rutas FastAPI, validacion HTTP y serializacion.
- `config`: configuracion por entorno.

Regla: `domain` no importa frameworks ni infraestructura.

## Frontend

Organizacion recomendada:

- `features`: modulos por caso de uso.
- `shared`: componentes y utilidades comunes.
- `api`: clientes tipados y contratos.
- `routes`: composicion de vistas.

Evitar una separacion artificial por tipo de archivo cuando una feature tenga su propio estado, UI y llamadas API.

## Persistencia

- MySQL guardara metadatos, resultados de analisis, trazas de procesamiento y estado.
- La base vectorial futura guardara embeddings y referencias a documentos/resultados, no sera fuente de verdad transaccional.

## Documentos locales

El filesystem es un adaptador. La aplicacion no debe acoplar el dominio a rutas concretas.

## IA local

Ollama se tratara como adaptador reemplazable. Ninguna regla de negocio debe depender directamente del cliente de Ollama.
