# Desarrollo de Aplicaciones Distribuidas - Producto de Unidad 2

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de `pagatu` es el ejemplo, y cada equipo lo reemplaza por el de su dominio ([brief](brief.md)).

## Producto

**Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.**

Fortalece el sistema distribuido incorporando atributos de calidad, integración frontend y evidencias técnicas de operación real.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Comunicación resiliente | Llamada entre servicios con respuesta controlada ante fallos. | S6 |
| Keycloak | Autenticación, roles y rutas protegidas. | S7 |
| Kafka | Eventos entre orden y pago. | S8 |
| Consistencia | Compensación e idempotencia del proceso. | S9 |
| Observabilidad | Logs, health, métricas y paneles. | S10 |
| `pagatu-frontend` | Cliente integrado solo por el Gateway. | S11 |

**Responsabilidades al crecer el sistema.** Los servicios y componentes nuevos de U2 declaran su responsabilidad como en [U1](u1-producto.md). Que dos servicios se comuniquen (REST o eventos) no les permite compartir base de datos ni repetir funciones.

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    F["pagatu-frontend"] --> G["pagatu-gateway"]
    F -->|inicio de sesión| K["Keycloak"]
    K --> KP[("PostgreSQL de Keycloak")]
    G --> C["catalogo-ms"]
    G --> O["orden-ms"]
    O -->|REST resiliente| C
    O -. eventos .-> Q["Kafka"]
    Q -. eventos .-> P["pago-ms"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Comunicación entre servicios con respuesta controlada ante fallos | 12% | CE023-N3 | Tiempo límite, reintentos y respuesta alternativa verificados ante una caída provocada. | Mecanismo verificado parcialmente. | Mecanismo sin verificación ante fallo. | No controla fallos. | |
| 2. Seguridad distribuida y protección de rutas | 16% | CE023-N3 | Autenticación y autorización verificadas en todos los microservicios propios. | Verificada en la mayoría. | Solo en el Gateway o parcial. | No implementa seguridad. | |
| 3. Mensajería asíncrona entre servicios desacoplados | 16% | CE023-N3 | Evento publicado y consumido, con cada servicio verificado por separado. | Mensajería con acoplamiento parcial. | Sin verificar el desacople. | No implementa mensajería. | |
| 4. Consistencia eventual, compensación e idempotencia en procesos de negocio | 16% | CE023-N3 | Probado con fallo parcial y evento repetido, sin inconsistencia ni duplicado. | Solo compensación o solo idempotencia. | Sin caso de prueba real. | No evidencia consistencia. | |
| 5. Logs, health, métricas y paneles de diagnóstico | 12% | CE023-N3 | Panel operativo con métricas, logs y health relacionados entre servicios. | Panel con relación parcial. | Métricas o logs sin panel. | No presenta observabilidad. | |
| 6. Cliente frontend integrado mediante Gateway | 8% | CE023-N3 | Consume la API solo por el Gateway, con sesión y rutas según rol. | Alguna llamada fuera del Gateway o protección parcial. | Integración parcial. | No presenta cliente integrado. | |
| 7. Sustentación | 20% | CG | Sustenta con claridad su aporte individual y responde con precisión. | Sustenta con solvencia, con detalles menores de claridad u orden. | Sustenta con dificultad; precisión insuficiente. | No sustenta ni demuestra su aporte individual. | |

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

Los criterios 1 a 6 son cita literal de los criterios de evaluación del producto de la Unidad II del sílabo. El criterio 7 se agrega porque el sílabo exige presentar y sustentar el producto (sesión 12); evalúa la competencia general, no CE023.
