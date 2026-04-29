---
name: document-intelligence
description: Usar para tareas relacionadas con lectura, extraccion, analisis, resumen, metadatos, temas, embeddings o relaciones entre documentos en GestorDocumental.
---

# Inteligencia documental

## Alcance

Aplicar a PDF, DOCX, TXT y Excel. OCR e imagenes quedan fuera hasta una spec futura.

## Principios

- Separar documento original, texto extraido y resultados derivados.
- Registrar procedencia de cada dato extraido.
- Tratar resultados de IA como sugerencias auditables.
- No enviar contenido a servicios externos sin decision documentada.
- Preparar el diseno para reanalisis cuando cambie el extractor o modelo.

## Salidas esperadas futuras

- Titulo sugerido.
- Resumen.
- Metadatos tecnicos.
- Temas.
- Etiquetas.
- Entidades si se aprueba.
- Relaciones semanticas en fase vectorial.

## Reglas de seguridad

- Validar extension y tipo real.
- Limitar tamano de archivo.
- Evitar path traversal.
- No registrar contenido completo en logs.
- Mantener documentos reales fuera de Git.

## Referencias

- `references/document-lifecycle.md`: ciclo de vida del documento.
- `references/metadata-model.md`: modelo conceptual inicial.
