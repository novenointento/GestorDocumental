# ADR 0001: Arquitectura modular con puertos y adaptadores

## Estado

Aceptada inicialmente.

## Contexto

El proyecto debe leer documentos locales, analizarlos, persistir resultados en MySQL y prepararse para IA local y busqueda vectorial.

Las dependencias de parsing, modelos y almacenamiento pueden cambiar en fases posteriores.

## Decision

Adoptar una arquitectura modular con puertos y adaptadores:

- Dominio aislado de frameworks.
- Casos de uso en capa de aplicacion.
- Adaptadores para filesystem, MySQL, Ollama y vector store futuro.
- API FastAPI como interfaz de entrada.
- React organizado por funcionalidades.

## Consecuencias

Positivas:

- Mejor testabilidad.
- Menor acoplamiento a proveedores.
- Evolucion mas segura hacia busqueda semantica.

Costes:

- Requiere disciplina de dependencias.
- Puede parecer mas estructurada que una app CRUD simple.

## Reglas

- Toda excepcion relevante debe documentarse en un ADR nuevo.
- Las specs deben indicar si crean o modifican puertos/adaptadores.
