# ADR-001. Separar el registro de reparaciones

- **Estado:** propuesta.
- **Fecha:** 2026-12-17.
- **Responsable:** MathiasVinces.
- **Iteración:** [ADD 1](../add/iteracion-1.md).
- **Módulos:** RegistroReparacion y OrderService.
- **Drivers y reglas:** [QA-03, QA-02, R-03 y CU-04](../trazabilidad.md).

## 1. Contexto

OrderService reúne varios casos de uso. Al modificar el cierre de una orden resulta fácil pasar por alto que change controla la transacción. Se supone que la API seguirá atendiendo al mismo taller. Sin una responsabilidad definida, otra ruta podría repetir las escrituras y omitir la comprobación del mecánico asignado.

## 2. Alternativas consideradas

| Opción | Funcionamiento | Beneficio | Costo o riesgo |
|---|---|---|---|
| A. Conservar OrderService | recordRepair sigue usando change. | Conserva la cobertura de QA-03 y evita migrar llamadas. | La revisión de permisos y escrituras exige seguir métodos compartidos por varios casos. |
| B. Extraer un servicio | La ruta delega en registrar y este usa una unidad de trabajo. | Un solo punto coordina permisos y guardado para CU-04. | Requiere conectar el servicio y evitar dos versiones de la regla de asignación. |

## 3. Decisión

Se propone B. La ruta existente delegará en RegistroReparacion.registrar. Las comprobaciones de asignación compartidas con el diagnóstico se extraerán a una función común. La opción A protege hoy la integridad, pero B permite probar el registro de manera aislada sin dar acceso al controlador a las dos escrituras.

## 4. Consecuencias

La revisión de QA-02 se concentra en la entrada del servicio. Aumentan los componentes que debe conectar bootstrap. Si la ruta antigua sigue activa, podrían coexistir dos criterios de permiso. El responsable de aplicación debe retirar la implementación anterior al cambiar la ruta y ejecutar la misma matriz de roles en cada revisión.

## 5. Verificación y revisión

Probar cuatro solicitudes válidas sobre órdenes independientes en reparación. El administrador y el mecánico asignado deben obtener 200 y una actividad cada uno. Recepción y otro mecánico deben obtener 403 sin cambios. Ejecutar además la prueba de arquitectura y revisar que la ruta solo invoque registrar. Revisar la extracción si aparecen dos rutas con reglas divergentes o si el nuevo servicio necesita conocer HTTP.

## 6. Trazabilidad y referencias

Sección [5 de ADD 1](../add/iteracion-1.md#5-diseño-propuesto-del-módulo). Revisar [OrderService](../../src/application/order-service.ts), [rutas](../../src/presentation/app.ts) y [prueba de capas](../../tests/architecture.test.ts). La unidad se define en [ADR-002](ADR-002-transaccion.md). Fuente del proyecto (MathiasVinces, 2026).

MathiasVinces. (2026). *MecaGest* (revisión 98a6716) [Código fuente]. GitHub. https://github.com/MathiasVinces/MecaGest/tree/98a671630ba858ca4cb88a117a4dfd3ac45bbb17
