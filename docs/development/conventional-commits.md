# Conventional Commits

## Formato

```text
tipo(scope opcional): descripcion breve
```

## Tipos

- `feat`: nueva funcionalidad.
- `fix`: correccion de bug.
- `docs`: documentacion.
- `test`: pruebas.
- `refactor`: cambio interno sin alterar comportamiento.
- `chore`: mantenimiento.
- `ci`: automatizacion.
- `build`: empaquetado o dependencias.
- `perf`: rendimiento.

## Ejemplos

```text
docs: crear guia de arquitectura
feat(api): anadir endpoint de documentos
fix(parser): corregir fechas en xlsx
test(analysis): cubrir generacion de resumen
ci: validar archivos obligatorios
```

## Reglas

- La descripcion va en imperativo o infinitivo corto.
- No terminar con punto.
- Incluir cuerpo si el cambio requiere contexto.
- Referenciar spec o issue cuando exista.
