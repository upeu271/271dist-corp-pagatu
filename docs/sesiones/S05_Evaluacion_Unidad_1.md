# S5 - Evaluación de la Unidad I

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad I de **Desarrollo de Aplicaciones Distribuidas**. El sílabo (sesión 5) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad I (sesiones S1-S4).
2. Presentar y sustentar el Sistema distribuido base funcional, configurable y preparado para múltiples instancias.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad I es:

> Implementa la base técnica del sistema distribuido: un servicio REST funcional, configuración centralizada, descubrimiento dinámico, acceso por Gateway y ejecución concurrente de instancias.

El producto completo vive en [`u1-producto.md`](../proyecto-sello/u1-producto.md). Su estructura es exigible a todos; el contenido de `pagatu` es el ejemplo y cada equipo lo reemplaza por el de su dominio, declarado en su [Brief técnico](../proyecto-sello/brief.md) de S2.

### Lo que acumulaste sesión por sesión

El producto no se construye en S5: se ensambla con lo que cada sesión anterior te pidió sobre tu proyecto.

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1 | Servicio propio con responsabilidad única, CRUD, migraciones, errores uniformes, traza y dos instancias. | Componentes: servicio REST persistente |
| S2 | Configuración `dev` y `prod` del servicio propio en `config-repo`, servida por el servidor de configuración. Brief técnico del equipo. | Componentes: configuración externa por ambiente |
| S3 | Servicio propio registrado con dos instancias, consultadas por nombre y retiradas al detenerlas. | Componentes: registro y descubrimiento |
| S4 | Rutas del servicio propio en el Gateway y reparto de su tráfico demostrado con trazas. | Componentes: Gateway y balanceo |
| S5 | Sistema base completo, presentado y sustentado. | Producto completo y esta guía |

Lo que sustentas es **tu propio sistema**, sobre tu dominio. `u1-producto.md` muestra cómo se ve terminado con el ejemplo del docente.

## 3. Evaluación teórico-práctica (S1-S4)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S1 | Construcción de un servicio base | Responsabilidad única, capas, contrato REST con `400`, `404` y `409`, migraciones con Flyway, traza con `X-Trace-ID` y dos instancias sin estado propio. |
| S2 | Configuración centralizada y ambientes | Servidor y repositorio de configuración, convención `{aplicación}-{perfil}.yml`, diferencias entre `dev` y `prod`, cambio de un valor sin recompilar. |
| S3 | Registro, descubrimiento y ejecución concurrente | Autorregistro, latidos, `instance-id` por ambiente, autopreservación, consulta por nombre lógico y retiro de instancias. |
| S4 | Punto único de acceso y distribución de tráfico | Rutas con `Path` y `lb://`, descubrimiento en el servidor, *round-robin*, reparto demostrado con trazas y continuidad con una instancia detenida. |

Preguntas de referencia (cada una sale de algo que hiciste en la práctica guiada; el docente puede formular equivalentes):

1. En S1 eliminaste la categoría 1 y la API respondió `409`. ¿Qué regla de la base de datos lo provocó y qué parte de tu código convirtió ese error en un `409`?
2. En S1 viste una sola consulta con `join` al listar productos. ¿Qué habría pasado sin `JOIN FETCH` y cómo lo notarías en la terminal?
3. En S2 consultaste `/catalogo/dev` y la respuesta llegó vacía. ¿Por qué, y qué le pasaría a un servicio que arranca con ese nombre?
4. En S2 cambiaste el nivel de registro en `config-repo` y la instancia lo tomó al reiniciarse. ¿Por qué no tuviste que recompilar?
5. En S3 la segunda instancia no arrancó sin `--server.port=8081`. ¿De dónde tomaba el puerto y por qué en producción todas las réplicas pueden usar `8080`?
6. En S3 apagaste la autopreservación solo en `dev`. ¿Qué habrías visto en el panel al detener una instancia si la dejabas encendida?
7. En S4 enviaste cuatro peticiones con trazas `lb-1` a `lb-4`. ¿Cómo supiste qué instancia atendió cada una y por qué la respuesta HTTP no te lo decía?
8. En S4 detuviste la instancia 8081 y las peticiones siguieron respondiendo. ¿Qué componente dejó de enviarle tráfico y en qué momento?

## 4. Sustentación

**Tabla 3. Distribución de tiempo por integrante**

| Momento | Tiempo | Propósito |
|---|---:|---|
| Presentación técnica | 8 min | Explicar el sistema, las decisiones y su evolución desde S1. |
| Demo técnica | 5 min | Ejecutar en vivo, con un caso de éxito, uno de error y una instancia detenida. |
| Preguntas individuales | 5 min | Verificar dominio y aporte propio (Tabla 2). |

**Tabla 4. Entregables obligatorios**

| Entregable | Evidencia mínima | Criterio de aceptación |
|---|---|---|
| Producto de unidad | `u1-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Configuración por ambiente | Archivos `-dev.yml` y `-prod.yml` de cada servicio, sin credenciales reales versionadas | Diferencias verificables entre ambientes. |
| Registro y balanceo | Panel con instancias `UP` y trazas de peticiones repartidas por el Gateway | Verificable en vivo, no solo documentado. |
| Repositorio y documentación | Topics académicos y documentación publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Secuencia sugerida de la demo:

1. Levantar el sistema en orden: servidor de configuración, registro, servicios y Gateway.
2. Ejecutar por el Gateway una operación con éxito y una con error (`400` o `404`) del recurso principal.
3. Mostrar el mismo servicio con valores distintos en `dev` y `prod`.
4. Mostrar el panel del registro con dos instancias del servicio propio.
5. Enviar peticiones con trazas propias y mostrar en qué instancia cayó cada una.
6. Detener una instancia y mostrar que el Gateway sigue respondiendo.
7. Explicar una decisión propia distinta del ejemplo `pagatu`.

Criterios mínimos de aceptación:

- El sistema arranca en desarrollo con servidor de configuración, registro, Gateway y al menos dos servicios propios del dominio.
- Cada servicio declara en su `README.md` una sola responsabilidad y lo que no hace, y usa el nombre del proyecto en el package.
- Al menos un servicio corre con dos instancias registradas y balanceadas por el Gateway.
- El recurso principal responde por el Gateway con un caso de éxito y uno de error.
- La configuración de cada servicio vive en `config-repo`, con diferencias reales entre `dev` y `prod`.
- El repositorio tiene los topics académicos y la documentación de la Unidad I publicada.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo, más la sustentación y sus subaspectos) vive en [`u1-producto.md`](../proyecto-sello/u1-producto.md); no se duplica aquí.
