# ADR-002. Confirmar la actividad y el estado juntos

- **Estado:** propuesta.
- **Fecha:** 2026-12-17.
- **Responsable:** MathiasVinces.
- **Iteración:** [ADD 1](../add/iteracion-1.md).
- **Módulos:** UnidadReparacion y WorkshopRepository.
- **Drivers y reglas:** [QA-03 y CU-04](../trazabilidad.md).

## 1. Contexto

Una actividad de cierre y su estado describen el mismo hecho. La implementación actual los protege con una transacción local. Se supone que ambos seguirán en el mismo archivo SQLite. Al extraer el servicio se debe decidir quién conserva esa garantía. Si cada escritura se confirma por su cuenta, un fallo intermedio deja una actividad sin su cambio de estado.

## 2. Alternativas consideradas

| Opción | Funcionamiento | Beneficio | Costo o riesgo |
|---|---|---|---|
| A. Unidad de trabajo | ejecutar delimita la lectura, las reglas, las escrituras y el detalle. | QA-03 cubre también fallos al obtener la respuesta antes de confirmar. | El escritor ocupa la transacción mientras evalúa las reglas. |
| B. Método compuesto | El repositorio recibe la actividad y el estado calculado y guarda ambos en una transacción corta. | Conserva la atomicidad de escritura y reduce la duración del bloqueo. | La lectura previa puede quedar obsoleta. Exige comprobar la versión o el estado y la asignación antes de guardar. |

## 3. Decisión

Se propone A. El adaptador reutilizará transaction de WorkshopRepository sobre una sola conexión. La base ejecutará BEGIN IMMEDIATE antes de leer y COMMIT al terminar. Ante una excepción se ejecutará ROLLBACK. La opción B también es viable, pero añade una comprobación de concurrencia que el taller local aún no necesita.

## 4. Consecuencias

La orden que se valida es la que se modifica. Una transacción larga puede retrasar a otros usuarios. El responsable de persistencia debe mantener el trabajo síncrono, excluir llamadas externas y conservar la comprobación que rechaza promesas. Una pérdida de respuesta posterior a la confirmación queda fuera de esta garantía.

## 5. Verificación y revisión

Ejecutar npm test y revisar QA-03. Provocar diez fallos antes de insertar, diez después de insertar y diez después de actualizar la orden. Exigir 30 respuestas 500 sin detalles de SQLite y 30 lecturas idénticas al original. Al retirar cada disparador, exigir 200, COMPLETED y una actividad. Reabrir la decisión si aparecen errores de bloqueo bajo carga habitual o si las escrituras pasan a bases distintas.

## 6. Trazabilidad y referencias

Sección [6 de ADD 1](../add/iteracion-1.md#6-verificación-y-refinamiento). Consultar [base de datos](../../src/persistence/database.ts), [repositorio](../../src/persistence/workshop-repository.ts) y [QA-03](../../tests/quality.test.ts). El servicio consumidor se especifica en [ADR-001](ADR-001-servicio-reparacion.md). Fuente del proyecto (MathiasVinces, 2026).

MathiasVinces. (2026). *MecaGest* (revisión 98a6716) [Código fuente]. GitHub. https://github.com/MathiasVinces/MecaGest/tree/98a671630ba858ca4cb88a117a4dfd3ac45bbb17
