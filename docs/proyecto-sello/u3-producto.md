# Desarrollo de Aplicaciones Distribuidas - Producto de Unidad 3

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de `pagatu` es el ejemplo, y cada equipo lo reemplaza por el de su dominio ([brief](brief.md)).

## Producto

**Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.**

Consolida el producto final del curso, valida flujos completos, estabiliza la arquitectura y sustenta técnicamente las decisiones implementadas.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Pruebas end-to-end | Flujos completos con casos de éxito y de error. | S13 |
| Documentación | Manual de ejecución y arquitectura publicados. | S14 |
| Evidencias | Despliegue, seguridad, mensajería, consistencia y observabilidad. | S13-S14 |
| Defensa | Demostración grupal y aporte individual. | S15-S16 |

**Responsabilidades en la validación final.** La documentación de U3 incluye la lista de microservicios con su responsabilidad única, lo que cada uno no hace y el integrante responsable, y coincide con el código y el package del proyecto.

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Producto U1: base"] --> B["Producto U2: robusto"]
    B --> C["Pruebas end-to-end"]
    C --> D["Estabilización y documentación"]
    D --> E["Defensa técnica"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Producto probado integralmente | 25% | CE023-N3 | Flujo end-to-end completo, con éxito y error, sobre el sistema real. | Cobertura parcial de errores. | No cubre el flujo completo. | No presenta pruebas. | |
| 2. Documentación técnica completa y reproducible | 20% | CE023-N3 | Otra persona reproduce el sistema sin ayuda del equipo. | Pasos menores por aclarar. | Vacíos que dificultan reproducir. | No presenta documentación. | |
| 3. Evidencias de despliegue, seguridad, mensajería, consistencia y observabilidad | 25% | CE023-N3 | Las cinco capacidades verificadas en vivo y relacionadas. | La mayoría; alguna solo documentada. | Solo una o dos capacidades. | Sin evidencia verificable. | |
| 4. Defensa grupal coherente, aporte individual verificable y demostración de las competencias desarrolladas | 30% | CE023-N3 + CG | Defiende con solvencia y demuestra autoría y dominio técnico. | Defensa clara con detalles menores. | Dominio o aporte insuficientes. | No sustenta ni demuestra autoría. | |

Nota final = suma de (`Peso` / 100 × `Puntos de la calificación obtenida`) = ____ / 20.

**Tabla 3. Subaspectos de la sustentación**

| Subaspecto | Qué observa |
|---|---|
| 1. Aporte individual | Cada integrante demuestra lo que construyó. |
| 2. Comunicación y orden | Claridad, estructura, tiempo y lenguaje técnico. |
| 3. Presentación personal y actitud | Puntualidad, vestimenta adecuada, actitud profesional, honestidad y coherencia con los valores institucionales. |
| 4. Repositorio y estándares | Topics académicos, organización y commits ([guía](index.md)). |
| 5. MkDocs o equivalente | Documentación publicada, navegable y alineada. |
| 6. Pitch o demo ejecutiva | Introducción breve del producto y su avance. |

## 3. Trazabilidad

Los cuatro criterios son cita literal de los criterios de evaluación del producto de la Unidad III del sílabo. La defensa y el aporte individual ya forman parte del criterio 4, por eso no se agrega un criterio de sustentación aparte.
