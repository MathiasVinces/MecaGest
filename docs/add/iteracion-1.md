# MecaGest y la integridad del registro de reparaciones

## Datos del equipo

- **Proyecto:** MecaGest, gestión de servicios de taller.
- **Integrantes:** entrega individual de MathiasVinces (usuario del repositorio).
- **Repositorio y rama:** [MecaGest, main](https://github.com/MathiasVinces/MecaGest), revisión analizada [98a6716](https://github.com/MathiasVinces/MecaGest/tree/98a671630ba858ca4cb88a117a4dfd3ac45bbb17).
- **Fecha:** 17 de diciembre de 2026.
- **Iteración:** ADD 1, criterio 3 del RdA 2, semana 7.
- **Elemento:** registro de actividades de reparación en OrderService.

## 1. Propósito y alcance

Al cerrar una orden, el mecánico debe dejar constancia del trabajo. Si el sistema registra el cambio de una pieza y deja abierta la orden, otro mecánico podría repetir el trabajo.

El diseño dirigido por atributos (ADD) orienta la descomposición según los requisitos de calidad (Wojcik et al., 2006). Se propone separar el registro de reparaciones dentro del monolito. Se mantienen intactas las etapas previas al registro.

## 2. Driver arquitectónico

Se mantiene la prioridad P1 del atributo **QA-03, integridad**, según la [matriz de trazabilidad](../trazabilidad.md) (MathiasVinces, 2026). En CU-04, el riesgo es guardar por separado la actividad y el estado.

### 2.1 Escenario de calidad

| Parte | Escenario de QA-03 |
|---|---|
| Fuente del estímulo | El motor SQLite durante una solicitud del mecánico asignado. |
| Estímulo | Una sentencia falla antes o después de insertar la actividad, o después de actualizar el estado. |
| Artefacto | El registro de reparación y la orden que lo contiene. |
| Entorno | Taller local con una orden autorizada y en reparación. El proceso sigue activo durante el fallo. |
| Respuesta | Revertir la operación, informar del error y permitir un reintento cuando desaparezca la causa. |
| Medida de respuesta | En 30 de 30 fallos, el detalle posterior debe ser idéntico al anterior. En los tres reintentos debe quedar una sola actividad por orden y el estado COMPLETED. |

### 2.2 Reglas asociadas

CU-04 permite registrar avances, incidencias y cierres. R-02 exige autorización antes de iniciar la reparación. Por ello, una orden recién autorizada aún debe pasar por el inicio del trabajo. R-03 y QA-02 restringen el registro al administrador o al mecánico asignado. Cada rechazo debe conservar el detalle previo.

### 2.3 Razón de la prioridad

La consulta rápida del historial (QA-01, P2) pierde utilidad si los datos son incoherentes. QA-02 también tiene prioridad alta (P1* en la matriz), pero un usuario autorizado puede sufrir un fallo de escritura. Por eso se toma la integridad como criterio de aceptación y se mantienen los permisos como condición de entrada.

## 3. Elemento que se va a descomponer

Hoy [OrderService](../../src/application/order-service.ts) atiende desde el ingreso hasta la consulta del historial. Su método recordRepair valida los datos y delega en change la lectura de la orden, las escrituras y la recuperación del detalle dentro de una transacción. El sistema ya revierte los fallos ensayados.

El punto delicado es que recordRepair contiene la regla de transición y las dos llamadas de escritura, mientras change fija el límite de la transacción. Al extraer el caso de uso, un desarrollador podría copiar solo las escrituras. La propuesta hace explícita esa dependencia en la interfaz del nuevo módulo.

## 4. Concepto de diseño

Se propone un servicio de aplicación por caso de uso y una unidad de trabajo. La primera decisión concentra la coordinación en un método ([ADR-001](../adr/ADR-001-servicio-reparacion.md)). La segunda mantiene una sola confirmación para ambas escrituras ([ADR-002](../adr/ADR-002-transaccion.md)). Una función pura calcula el estado siguiente antes de escribir ([ADR-003](../adr/ADR-003-transiciones.md)).

Mantener el método actual evita nuevas interfaces y ya supera las pruebas. La separación cuesta un adaptador y pruebas adicionales. A cambio, permite comprobar por separado qué cambios son válidos y si se guardan completos.

## 5. Diseño propuesto del módulo

**Registro de reparaciones** debe incorporar una actividad a una orden y devolver su detalle actualizado tras confirmar la operación. La presentación desconoce el orden de las escrituras, la generación de identificadores y la tabla de transiciones. El adaptador oculta el SQL. La autenticación y la edición de autorizaciones quedan fuera.

| Elemento interno | Responsabilidad | Colaboración |
|---|---|---|
| RegistroReparacion | Validar la solicitud, comprobar permisos y coordinar el guardado. | Usa los esquemas existentes, la política y la unidad de trabajo. |
| PoliticaReparacion | Resolver el estado siguiente o rechazar la transición sin escribir. | Recibe el estado y el resultado como valores de dominio. |
| UnidadReparacion | Delimitar una operación síncrona y exponer solo las operaciones de la orden. | El adaptador delega en WorkshopRepository y su transacción. |

### 5.1 Interfaz y colaboración

Se conserva POST /api/orders/{id}/repairs. El método propuesto registrar(actor, id, datos) recibe el usuario autenticado por el servidor, un UUID de orden y dos campos. El campo activity admite de 1 a 2000 caracteres tras quitar espacios en los extremos. El campo outcome admite PROGRESS, BLOCKED o COMPLETED. El servidor asigna autor, fecha e identificador de la actividad.

1. Presentación obtiene el actor de la sesión y entrega la solicitud al servicio. El servicio valida el rol y la entrada con los [esquemas vigentes](../../src/application/validation.ts).
2. UnidadReparacion.ejecutar abre la transacción y entrega al servicio acceso a order, insertRepair, setStatus y detail. El servicio lee la orden y comprueba la asignación.
3. La política acepta IN_REPAIR o BLOCKED como origen. PROGRESS produce IN_REPAIR, BLOCKED conserva o inicia el bloqueo y COMPLETED cierra el trabajo.
4. El servicio inserta la actividad, actualiza la orden con la misma marca temporal y lee el detalle. La unidad confirma antes de devolver el resultado a presentación.
5. La API responde con HTTP 200 y el detalle. Si falla una escritura, la unidad revierte y la API devuelve 500 con INTERNAL_ERROR, sin exponer SQL.

El [contrato HTTP](../openapi.yaml) conserva los errores de sesión (401), permisos o asignación (403), orden inexistente (404), estado incompatible (409) y contenido inválido (422). Por ejemplo, intentar cerrar de nuevo una orden terminada debe producir 409 sin añadir actividad.

### 5.2 Dependencias permitidas

Cada flecha indica que el elemento de la izquierda utiliza al de la derecha.

- Presentación → RegistroReparacion → PoliticaReparacion → tipos de dominio.
- RegistroReparacion → contrato UnidadReparacion.
- Adaptador de la unidad → WorkshopRepository → SQLite.

El contrato se define en aplicación. El adaptador de persistencia lo satisface por estructura, sin importar aplicación. El archivo [bootstrap.ts](../../src/bootstrap.ts) conecta ambas piezas. La presentación no puede llamar al repositorio y la política no puede acceder a HTTP ni a SQLite.

## 6. Verificación y refinamiento

**Evidencia actual.** El 17 de diciembre de 2026 se ejecutó npm test en la revisión 98a6716 con Node.js 26.12.1. Pasaron 47 pruebas en ocho archivos. Las [pruebas de calidad](../../tests/quality.test.ts) inducen diez fallos en cada uno de los tres puntos del escenario. Tras cada error comparan el detalle completo mediante GET. Al retirar cada disparador, el reintento cierra la orden con una actividad.

**Verificación propuesta.** Repetir la suite tras la extracción con Node.js 24.x, versión declarada por el proyecto. Exigir los 30 resultados intactos y los tres reintentos correctos. Agregar las seis combinaciones válidas de estado y resultado, rechazos por rol y asignación, y una revisión de importaciones. Los 20 intentos de QA-02 existentes prueban autorizaciones, por lo que se deben verificar también los permisos específicos de reparación.

**Riesgo pendiente.** Un error SQL con el proceso activo difiere de perder la respuesta después de confirmar. En ese caso, repetir un avance podría duplicarlo. La siguiente iteración debería estudiar una clave por solicitud y probar que dos envíos del mismo avance generan una sola actividad. Quedan pendientes los cortes de energía y la validación de las reglas con el taller.

## 7. Resumen de la iteración

La primera iteración de MecaGest toma la integridad de los datos (QA-03) como prioridad porque el taller necesita que cada reparación coincida con el estado de su orden. El análisis de OrderService muestra que la aplicación ya protege las escrituras mediante una transacción, aunque la coordinación se reparte entre dos métodos. La propuesta extrae el registro de reparaciones en un servicio que valida al actor y consulta una política de transición. Una unidad de trabajo reúne la lectura de la orden, el registro de la actividad y el cambio de estado. Si el motor rechaza una escritura, el taller debe recuperar el mismo detalle que consultó antes del intento. Para comprobarlo se repetirán treinta interrupciones controladas y tres reintentos. El diseño conserva la API del taller y deja para la siguiente iteración el problema de los envíos repetidos cuando se pierde la respuesta.

## 8. Trazabilidad

| Driver | Decisión | Interfaz | Registro | Evidencia exigida |
|---|---|---|---|---|
| QA-03, QA-02, R-03 | Separar la coordinación | registrar | [ADR-001](../adr/ADR-001-servicio-reparacion.md) | Permisos y dependencias correctos |
| QA-03, CU-04 | Confirmar ambos cambios juntos | ejecutar | [ADR-002](../adr/ADR-002-transaccion.md) | 30 reversiones y 3 reintentos |
| CU-04, R-02, QA-03 | Calcular el estado antes de escribir | siguiente | [ADR-003](../adr/ADR-003-transiciones.md) | 6 transiciones y rechazos sin cambios |

## Referencias

MathiasVinces. (2026). *MecaGest* (revisión 98a6716) [Código fuente]. GitHub. https://github.com/MathiasVinces/MecaGest/tree/98a671630ba858ca4cb88a117a4dfd3ac45bbb17

Wojcik, R., Bachmann, F., Bass, L., Clements, P. C., Merson, P., Nord, R., & Wood, W. (2006). *Attribute-driven design (ADD), version 2.0* (CMU/SEI-2006-TR-023). Software Engineering Institute, Carnegie Mellon University. https://doi.org/10.1184/R1/6572066.v1
