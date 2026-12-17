# ADR-003. Centralizar las transiciones de reparación

- **Estado:** propuesta.
- **Fecha:** 2026-12-17.
- **Responsable:** MathiasVinces.
- **Iteración:** [ADD 1](../add/iteracion-1.md).
- **Módulos:** PoliticaReparacion y RegistroReparacion.
- **Drivers y reglas:** [CU-04, R-02 y QA-03](../trazabilidad.md).

## 1. Contexto

Una transacción puede guardar de forma íntegra una transición equivocada. Por ejemplo, registrar un avance en una orden cerrada reabriría el trabajo. Se asume que siguen vigentes los estados documentados del taller. Si se reparten las reglas entre la pantalla y el servidor, una llamada directa podría producir un resultado distinto al del formulario.

## 2. Alternativas consideradas

| Opción | Funcionamiento | Beneficio | Costo o riesgo |
|---|---|---|---|
| A. Condiciones en el servicio | El servicio comprueba el origen y asigna el destino al guardar. | Permite conservar la lógica breve de CU-04. | Probar cada combinación obliga a preparar el servicio y sus dependencias. |
| B. Función pura | siguiente recibe estado y resultado y devuelve el destino o un error. | Permite revisar todas las transiciones sin abrir SQLite. | Hay que mantener la función y el diagrama de estados sincronizados. |

## 3. Decisión

Se propone B. El servicio consultará siguiente dentro de la transacción, después de validar al actor y antes de insertar. Desde IN_REPAIR y BLOCKED, un avance lleva a IN_REPAIR, una incidencia lleva a BLOCKED y el cierre lleva a COMPLETED. Cualquier otro origen produce INVALID_STATE. Así se conserva el inicio explícito desde AUTHORIZED que exige el flujo de R-02.

## 4. Consecuencias

La política permite comprobar la validez del cambio por separado de la reversión de escrituras. Añade un punto que debe revisarse al crear estados. El responsable de aplicación debe contrastar cada modificación con el diagrama y actualizar las pruebas junto con la política para evitar que una regla nueva deje estados sin cubrir.

## 5. Verificación y revisión

Probar las seis combinaciones de los dos orígenes permitidos y los tres resultados. En los otros seis estados del modelo, rechazar los tres resultados en cada caso. Exigir 6 aciertos y 18 rechazos. Confirmar por API que un cierre repetido genera 409 y conserva la orden. Revisar si el taller exige una nueva autorización para resolver un bloqueo o permite reabrir órdenes.

## 6. Trazabilidad y referencias

Sección [5.1 de ADD 1](../add/iteracion-1.md#51-interfaz-y-colaboración). Contrastar [estados](../arquitectura.md), [tipos](../../src/domain/models.ts) y [pruebas de API](../../tests/api.test.ts). Aplicar la política dentro de la transacción de [ADR-002](ADR-002-transaccion.md). Fuente del proyecto (MathiasVinces, 2026).

MathiasVinces. (2026). *MecaGest* (revisión 98a6716) [Código fuente]. GitHub. https://github.com/MathiasVinces/MecaGest/tree/98a671630ba858ca4cb88a117a4dfd3ac45bbb17
