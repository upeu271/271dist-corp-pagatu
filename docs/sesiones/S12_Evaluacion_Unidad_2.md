# S12 - Evaluación de la Unidad II

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad II de **Desarrollo de Aplicaciones Distribuidas**. El sílabo (sesión 12) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad II (sesiones S6-S11).
2. Presentar y sustentar el Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad II es:

> Fortalece el sistema distribuido incorporando atributos de calidad, integración frontend y evidencias técnicas de operación real.

El producto completo vive en [`u2-producto.md`](../proyecto-sello/u2-producto.md). Su estructura es exigible a todos; el contenido de `pagatu` es el ejemplo y cada equipo lo reemplaza por el de su dominio.

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S6 | Llamada síncrona entre servicios propios por nombre lógico, protegida con Circuit Breaker y respuesta alternativa de negocio. | Componentes: comunicación resiliente |
| S7 | Realm del proyecto con roles y usuarios, matriz de acceso en el Gateway e identidad tomada del `sub`. | Componentes: seguridad |
| S8 | Evento de negocio propio publicado tras confirmar y consumido por otro servicio, con *lag* demostrado. | Componentes: mensajería |
| S9 | Proceso propio con máquina de estados, compensación e idempotencia. | Componentes: consistencia |
| S10 | Salud separada, métricas descubiertas, registros en Loki, tablero versionado y una falla diagnosticada. | Componentes: observabilidad |
| S11 | Cliente web integrado por el Gateway con sesión, roles y un estado asíncrono que se actualiza solo. | Componentes: cliente frontend |
| S12 | Sistema robusto completo, presentado y sustentado. | Producto completo y esta guía |

## 3. Evaluación teórico-práctica (S6-S11)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S6 | Comunicación síncrona resiliente | OpenFeign por nombre lógico, DTO mínimo, propagación de traza, estados del Circuit Breaker, *proxy* y respuesta alternativa. |
| S7 | Seguridad distribuida y control de acceso | JWT, `iss` y `sub`, servidor de recursos, matriz de roles en el Gateway, `401` frente a `403`, propiedad de los datos. |
| S8 | Mensajería asíncrona | Topic, partición, clave, grupo, offset, publicar tras confirmar, contrato del evento, *lag* y desacople. |
| S9 | Consistencia distribuida | Entrega al menos una vez, consumidor idempotente, Saga coreografiada, compensación y máquina de estados. |
| S10 | Observabilidad y diagnóstico | Liveness y readiness, descubrimiento de métricas por Eureka, LogQL, correlación por traza y por dato de negocio. |
| S11 | Integración con cliente frontend | Origen y CORS en el Gateway, petición previa, PKCE, interceptores, *guards* y consistencia eventual en la interfaz. |

Preguntas de referencia (cada una sale de algo que hiciste en la práctica guiada; el docente puede formular equivalentes):

1. En S6, con el catálogo caído, la orden se creó en `CARRITO` en vez de responder `500`. ¿Qué pieza lo decidió y por qué no funcionaba si el método protegido estaba en `OrdenService`?
2. En S6 consultaste `/actuator/circuitbreakers` y viste `OPEN`. ¿Qué pasaba con las llamadas al catálogo mientras estaba en ese estado?
3. En S7, `cliente1` recibió `403` al crear una categoría y el administrador `201`. ¿Qué leyó el Gateway del token para decidir, y por qué hizo falta un conversor?
4. En S7, `cliente2` recibió `404` al pedir la orden de `cliente1`. ¿Por qué `404` y no `403`?
5. En S8 detuviste `pagatu-pago-ms` y las órdenes se siguieron creando. ¿Dónde esperaron los eventos y qué mostró Kafka UI?
6. En S9 publicaste a mano un `orden.creada` repetido. ¿Qué revisa `pagatu-pago-ms` antes de cobrar y qué la protege si dos instancias procesan el mismo mensaje?
7. En S9, un `pago.fallido` tardío llegó para una orden ya `PAGADA`. ¿Por qué no la canceló?
8. En S10, al detener la base de datos de pagos, liveness siguió `UP` y readiness pasó a `DOWN`. ¿Qué debería hacer un orquestador con cada señal?
9. En S10 detuviste pagos y el panel de errores 5xx no cambió. ¿Por qué, y qué panel sí reveló la falla?
10. En S11, la petición previa desde el puerto 9999 recibió `403`. ¿Quién aplica esa regla y por qué no protege la API de una llamada desde la consola?

## 4. Sustentación

**Tabla 3. Distribución de tiempo por integrante**

| Momento | Tiempo | Propósito |
|---|---:|---|
| Presentación técnica | 8 min | Explicar los atributos de calidad del producto y las decisiones de diseño. |
| Demo técnica | 5 min | Ejecutar en vivo desde el cliente web, con un caso de éxito, un fallo controlado y una compensación. |
| Preguntas individuales | 5 min | Verificar dominio y aporte propio (Tabla 2). |

**Tabla 4. Entregables obligatorios**

| Entregable | Evidencia mínima | Criterio de aceptación |
|---|---|---|
| Producto de unidad | `u2-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Seguridad | Realm versionado y matriz de acceso del proyecto | Cada celda demostrable con un token real. |
| Eventos y consistencia | Contrato de eventos, máquina de estados y tabla de compensaciones | Coinciden con el código. |
| Observabilidad | Tablero versionado y una falla documentada | Diagnóstico reproducible en vivo. |
| Repositorio y documentación | Topics académicos y documentación de la Unidad II publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Secuencia sugerida de la demo:

1. Iniciar sesión en el cliente web y completar el flujo principal del dominio hasta su estado final.
2. Mostrar el estado intermedio asíncrono y cómo se actualiza solo.
3. Forzar un fallo del paso que se compensa y mostrar el estado compensado.
4. Detener un servicio consultado de forma síncrona y mostrar la respuesta controlada.
5. Mostrar en el tablero la falla anterior y seguir una petición por su traza en los registros.
6. Entrar con otro rol y mostrar una acción permitida y una rechazada por el servidor.
7. Explicar una decisión propia distinta del ejemplo `pagatu`.

Criterios mínimos de aceptación:

- El sistema arranca en desarrollo con servidor de identidad, broker de mensajes, pila de observabilidad y los servicios del dominio.
- Al menos una llamada síncrona entre servicios propios tiene respuesta controlada ante fallos.
- Al menos un proceso de negocio cruza servicios por eventos, con compensación e idempotencia demostradas.
- Las rutas están protegidas por rol en el Gateway y los datos aislados por usuario.
- El cliente web consume el sistema solo por el Gateway.
- La documentación de la Unidad II está publicada y cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo, más la sustentación y sus subaspectos) vive en [`u2-producto.md`](../proyecto-sello/u2-producto.md); no se duplica aquí.
