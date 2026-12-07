# Desarrollo de Aplicaciones Distribuidas - Producto de Unidad 1

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de `pagatu` es el ejemplo, y cada equipo lo reemplaza por el de su dominio ([brief](brief.md)).

## Producto

**Sistema distribuido base funcional, configurable y preparado para múltiples instancias.**

Implementa la base técnica del sistema distribuido: un servicio REST funcional, configuración centralizada, descubrimiento dinámico, acceso por Gateway y ejecución concurrente de instancias.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| `pagatu-catalogo-ms` | Servicio REST persistente (categorías y productos), con dos instancias. | S1, S3 |
| `pagatu-config` | Configuración externa por ambiente. | S2 |
| `pagatu-eureka` | Registro y descubrimiento. | S3 |
| `pagatu-gateway` | Punto único de acceso y balanceo. | S4 |
| `pagatu-orden-ms` | Réplica autónoma del servicio base, integrada a configuración, registro y Gateway. | S1-S4 |

**Nombre y responsabilidad (exigible desde U1).** Todo el producto usa el nombre del proyecto (`pe.edu.upeu.<proyecto>.<servicio>`), y cada microservicio declara en su `README.md` una sola responsabilidad y lo que no hace. En el ejemplo:

- `pagatu-catalogo-ms` administra el catálogo; no registra pedidos ni pagos.
- `pagatu-orden-ms` registra y sigue los pedidos; no administra productos ni cobra.

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    C["Cliente de prueba"] --> G["pagatu-gateway"]
    G --> A["catalogo-ms (instancia 1)"]
    G --> B["catalogo-ms (instancia 2)"]
    G --> O["orden-ms"]
    G -. consulta .-> E["pagatu-eureka"]
    A -. configuración .-> F["pagatu-config"]
    A --> DB[("PostgreSQL")]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Servicio REST funcional y persistente | 12% | CE023-N3 | Servicio ejecutable, persistente y documentado, verificado en vivo. | Funcional, con documentación o persistencia parcial. | Parcialmente funcional o sin persistencia verificable. | No presenta un servicio REST funcional. | |
| 2. Configuración externa por ambiente | 12% | CE023-N3 | Externalizada, con diferencias verificables entre DEV y PROD. | Externalizada, con diferencias parciales. | Parcialmente externa o sin diferencias claras. | No externaliza configuración. | |
| 3. Registro y descubrimiento de servicios operativo | 16% | CE023-N3 | Instancias visibles y verificadas en el panel de registro. | Registro operativo con verificación parcial. | Registro sin verificación de instancias. | No evidencia registro. | |
| 4. Punto único de acceso mediante Gateway | 16% | CE023-N3 | Rutas hacia todos los servicios resueltas correctamente. | Al menos una ruta funcional. | Rutas incompletas o con errores. | No evidencia Gateway. | |
| 5. Distribución de tráfico entre instancias | 16% | CE023-N3 | Balanceo verificado entre dos o más instancias. | Balanceo verificado parcialmente. | Balanceo definido sin verificación. | No evidencia balanceo. | |
| 6. Evidencias de ejecución reproducible y documentación técnica básica | 8% | CE023-N3 | Otra persona reproduce todo con la documentación. | Evidencias suficientes con vacíos menores. | Evidencias parciales o poco reproducibles. | No presenta evidencias. | |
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

Los criterios 1 a 6 son cita literal de los criterios de evaluación del producto de la Unidad I del sílabo. El criterio 7 se agrega porque el sílabo exige presentar y sustentar el producto (sesión 5); evalúa la competencia general, no CE023.
