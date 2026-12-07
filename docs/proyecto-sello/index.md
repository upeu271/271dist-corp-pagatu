# Guía del Proyecto Sello de Desarrollo de Aplicaciones Distribuidas

## 1. Propósito

El Proyecto Sello integra las sesiones del curso alrededor de un solo sistema de microservicios construido de manera progresiva. Cada sesión agrega una capacidad verificable al mismo sistema.

### Competencia o capacidad del proyecto

Al finalizar el proyecto, implementas, integras y sustentas un sistema distribuido basado en microservicios, y defiendes tu aporte individual con evidencias técnicas.

### Competencias relacionadas

| Código | Competencia | Relación con el proyecto |
|---|---|---|
| CE023, nivel 3 | Programación | Construcción de un sistema distribuido basado en servicios que cooperan entre sí. |
| CG | Carácter y Aprendizaje Autónomo | Sustentación, aporte individual y actitud profesional. |

## 2. El Proyecto

Cada equipo construye un **sistema distribuido de comercio electrónico** para un rubro propio (ropa, comida, entradas, servicios u otro), con el mismo flujo de fondo que `pagatu`: catálogo, orden y pago, o la integración con otro servicio externo real de complejidad equivalente.

**Reglas de alcance por integrante:**

- Cada integrante construye **dos microservicios**, y al menos uno es **transaccional** (operación con cabecera-detalle y una regla de negocio real).
- El equipo integra al menos **un servicio externo real**, no simulado.
- La seguridad es obligatoria y compartida: todos los microservicios validan el *token* en sus rutas protegidas.

No se considera Proyecto Sello:

- Microservicios aislados, sin un flujo de negocio que los una.
- APIs sin configuración centralizada, descubrimiento ni Gateway.
- Eventos que no corresponden a un proceso de negocio.
- Un frontend desconectado del sistema.
- Un producto que el estudiante no pueda defender técnicamente.

## 3. Evolución del Proyecto

| Unidad | Temas principales | Evolución del proyecto |
|---|---|---|
| Unidad 1 | Servicio base, configuración, descubrimiento, Gateway y balanceo. | Sistema distribuido base funcional, configurable y preparado para múltiples instancias. |
| Unidad 2 | Resiliencia, seguridad, mensajería, consistencia, observabilidad y frontend. | Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend. |
| Unidad 3 | Validación end-to-end, estabilización, documentación y defensa. | Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente. |

### Alineamiento por sesiones

| Sesiones | Contenido central | Avance del proyecto |
|---|---|---|
| S1-S4 | Servicio base, configuración, descubrimiento y Gateway. | Infraestructura base con acceso centralizado y varias instancias. |
| S5 | Evaluación U1. | Sistema base integrado y reproducible. |
| S6-S11 | Resiliencia, seguridad, eventos, consistencia, observabilidad y frontend. | Sistema robusto e integrado de extremo a extremo. |
| S12 | Evaluación U2. | Sistema robusto verificado ante fallos. |
| S13-S14 | Validación end-to-end y estabilización. | Producto probado y documentado. |
| S15-S16 | Defensa técnica y evaluación final. | Sustentación con aporte individual verificable. |

## 4. Cronograma

| Hito | Momento | Producto esperado |
|---|---|---|
| S1 | Nombre del proyecto | Nombre definido y usado en repositorio, package y servicios. |
| S2 | [Brief técnico](brief.md) | Alcance declarado. |
| S5 | [Producto U1](u1-producto.md) | Sistema distribuido base funcional, configurable y preparado para múltiples instancias. |
| S12 | [Producto U2](u2-producto.md) | Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend. |
| S15 | [Producto final](u3-producto.md) | Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente. |
| S16 | Cierre individual | Pendientes y versión final. |

## 5. Repositorio académico y topics

El repositorio del equipo nace del repositorio del curso con **Use this template** y se nombra `271dist-<campus>-<proyecto>`.

```text
campus-<campus>
semestre-2027-1
linea-software
tipo-ps
dist
seccion-g<N>
grupo-<numero>-<nombre-proyecto>
```

Estándar oficial: [topics para repositorios académicos](https://upeuoficial.github.io/planb/anexos/estandar-topics-repositorios/).

## 6. Producto y evaluación por unidad

**Tabla 1. Producto y evaluación por unidad**

| Unidad | Producto | Evaluación |
|---|---|---|
| Unidad 1 | [`u1-producto.md`](u1-producto.md) | [S5](../sesiones/S05_Evaluacion_Unidad_1.md) |
| Unidad 2 | [`u2-producto.md`](u2-producto.md) | [S12](../sesiones/S12_Evaluacion_Unidad_2.md) |
| Unidad 3 (Producto Final) | [`u3-producto.md`](u3-producto.md) | [S15](../sesiones/S15_Evaluacion_Unidad_3.md) |

## 7. Resultado Esperado

Al finalizar el curso demuestras que puedes construir y defender un sistema distribuido realista, reproducible y observable.
