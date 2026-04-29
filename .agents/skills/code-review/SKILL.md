---
name: code-review
description: Usar para revisar cambios de GestorDocumental, priorizando bugs, seguridad, arquitectura, pruebas, trazabilidad de specs y cumplimiento de la Definition of Done.
---

# Revision de codigo

## Prioridad

1. Bugs y regresiones.
2. Riesgos de seguridad o privacidad.
3. Incumplimiento de arquitectura.
4. Falta de pruebas relevantes.
5. Mantenibilidad.

## Metodo

- Leer la spec enlazada.
- Comparar implementacion con criterios de aceptacion.
- Revisar tratamiento de documentos y datos sensibles.
- Verificar que dependencias nuevas esten justificadas.
- Revisar errores, logs y limites.
- Pedir cambios concretos con archivo y linea cuando sea posible.

## Salida esperada

Ordenar hallazgos por severidad:

- Critico.
- Alto.
- Medio.
- Bajo.

Si no hay hallazgos, indicar riesgos residuales o pruebas no ejecutadas.

## Referencias

- `references/review-checklist.md`: checklist detallado.
