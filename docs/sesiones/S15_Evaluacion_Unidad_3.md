# S15 - Evaluación de la Unidad III

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad III de **Desarrollo de Aplicaciones Distribuidas** y, con ella, el producto del curso. El sílabo (sesión 15) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad III (sesiones S13-S14).
2. Presentar y sustentar el Sistema distribuido de microservicios end-to-end, validado, documentado y estabilizado.

No repite lo evaluado en S5 ni en S12: evalúa el sistema completo de las dos unidades anteriores, validado y estabilizado. [S16](S16_Continuacion_Evaluacion.md) es la continuación de esta misma evaluación para lo que quede pendiente.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad III es:

> Consolida el producto final del curso, valida flujos completos, estabiliza la arquitectura y sustenta técnicamente las decisiones implementadas.

El producto completo vive en [`u3-producto.md`](../proyecto-sello/u3-producto.md). El producto de la Unidad III **es** el producto final del curso, no una entrega adicional.

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1-S5 | Sistema base: servicios, configuración, registro, Gateway e instancias. | Producto U1 |
| S6-S12 | Sistema robusto: resiliencia, seguridad, eventos, consistencia, observabilidad y cliente web. | Producto U2 |
| S13 | Matriz de casos automatizada, hallazgos corregidos y bitácora. | Componentes: pruebas end-to-end y evidencias |
| S14 | README verificado, manual de ejecución, guion de demostración y decisiones de arquitectura. | Componentes: documentación y defensa |
| S15 | Producto final presentado y sustentado. | Producto completo y esta guía |

## 3. Evaluación teórico-práctica (S13-S14)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S13 | Validación end-to-end del producto | Diferencia con las pruebas por pieza, diseño de la matriz de casos, autorización de ruta frente a objeto, defensa en profundidad, bitácora y no regresión. |
| S14 | Revisión técnica y estabilización | Prueba sobre un clon limpio, afirmaciones que envejecen, manual de ejecución con problemas conocidos, guion con plan alternativo y decisiones de arquitectura con su costo. |

Preguntas de referencia (cada una sale de algo que hiciste en la práctica guiada; el docente puede formular equivalentes):

1. En S13, el caso E2E-08 falló aunque E2E-07 pasaba. ¿Qué diferencia había entre los dos caminos y qué cambiaste para que ambos pasen?
2. En S13 volviste a ejecutar los diez casos después de corregir uno. ¿Qué habrías arriesgado ejecutando solo el que fallaba?
3. En S13, ¿por qué `Wait-Estado` espera hasta 10 segundos antes de dar un resultado en E2E-04 y E2E-05?
4. En S14 seguiste el README en un clon limpio sin corregir nada sobre la marcha. ¿Qué encontraste que en tu carpeta de trabajo nunca habrías visto?
5. En S14, ¿qué problema conocido de tu manual salió de una falla real, y cómo la reconoce quien la vive?
6. En S14 preparaste planes alternativos para la demostración. ¿Cuál usarías si Kafka no arranca en el momento de la defensa?
7. Defiende una decisión de tu tabla de arquitectura: ¿qué ganaste con ella y qué te cuesta?

## 4. Sustentación

**Tabla 3. Distribución de tiempo por integrante**

| Momento | Tiempo | Propósito |
|---|---:|---|
| Presentación técnica | 8 min | Explicar el producto, sus decisiones con su costo y su evolución desde S1. |
| Demo técnica | 5 min | Seguir el guion de S14 en vivo, con éxito, error, compensación y fallo controlado. |
| Preguntas individuales | 5 min | Verificar dominio y aporte propio (Tabla 2). |

**Tabla 4. Entregables obligatorios**

| Entregable | Evidencia mínima | Criterio de aceptación |
|---|---|---|
| Producto de unidad | `u3-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Pruebas end-to-end | Script de la matriz y bitácora de hallazgos | La matriz pasa en vivo. |
| Documentación | README, manual de ejecución y decisiones de arquitectura | Otra persona reproduce el sistema sin ayuda. |
| Repositorio y documentación publicada | Topics académicos, etiquetas por sesión y sitio publicado | Verificado sobre el remoto. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Criterios mínimos de aceptación:

- El sistema completo arranca desde el repositorio siguiendo solo su manual de ejecución.
- La matriz de casos se ejecuta en vivo y pasa.
- El flujo principal se demuestra desde el cliente web con un caso de éxito y uno de error.
- Cada integrante identifica en la documentación los servicios de los que es responsable, con su responsabilidad única y lo que no hacen.
- Lo común al equipo (arquitectura, validación, estabilización y demo) se presenta una sola vez; cada integrante responde individualmente sobre ello.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo, con la defensa grupal y el aporte individual incluidos, más los subaspectos de la sustentación) vive en [`u3-producto.md`](../proyecto-sello/u3-producto.md); no se duplica aquí.
