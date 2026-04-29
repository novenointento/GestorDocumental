# Proteccion de datos

## Clasificacion inicial

Tipos de datos previstos:

- Documento original.
- Texto extraido.
- Metadatos tecnicos.
- Metadatos inferidos.
- Resumenes.
- Temas y etiquetas.
- Embeddings futuros.

## Reglas

- El documento original permanece en almacenamiento autorizado.
- Los derivados deben mantener referencia al origen sin duplicar contenido completo salvo necesidad justificada.
- Los embeddings pueden revelar informacion del documento y deben tratarse como datos sensibles.
- Los logs no deben incluir contenido documental completo.

## RGPD

Si se procesan datos personales:

- Definir base legal.
- Permitir borrado de derivados.
- Auditar accesos y reprocesamientos.
- Minimizar datos persistidos.
