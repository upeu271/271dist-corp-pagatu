# Desarrollo de Aplicaciones Distribuidas 2027-1

`pagatu` es un sistema distribuido de comercio electrónico que se construye sesión a sesión con microservicios, Spring Boot, Spring Cloud y Docker. Es el ejemplo del curso: cada equipo aplica las mismas capacidades a su propio proyecto.

**Repositorio:** [upeu271/271dist-corp-pagatu](https://github.com/upeu271/271dist-corp-pagatu)

## Producto del curso

Producto del curso = Producto U3:

```text
Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
```

Resultado esperado del curso: implementas, integras y sustentas un sistema distribuido basado en microservicios, con evidencias técnicas y defensa individual de tu aporte.

## Contenido

### U1: Sistema distribuido base orientado a producción

Producto U1: Sistema distribuido base funcional, configurable y preparado para múltiples instancias.

Resultado esperado U1: Construye un primer servicio REST funcional, externaliza configuración por ambientes, registra servicios dinámicamente, accede al sistema mediante un punto único de entrada y demuestra distribución de tráfico entre instancias.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S1](sesiones/S01_Construccion_Servicio_Base.md) | Construcción de un servicio base para un sistema distribuido | `pagatu-catalogo-ms` | CRUD REST persistente y observable |
| [S2](sesiones/S02_Configuracion_Centralizada_Ambientes.md) | Gestión centralizada de configuración y ambientes | `pagatu-config` | Configuración externa por ambiente |
| [S3](sesiones/S03_Registro_Descubrimiento_Concurrencia.md) | Registro, descubrimiento y ejecución concurrente de servicios | `pagatu-eureka` | Registro dinámico y múltiples instancias |
| [S4](sesiones/S04_Punto_Unico_Acceso_Balanceo.md) | Punto único de acceso y distribución de tráfico | `pagatu-gateway` | Rutas y balanceo de carga |
| [S5](sesiones/S05_Evaluacion_Unidad_1.md) | Evaluación de la Unidad I | Sistema base | Sustentación del producto U1 |

### U2: Sistema distribuido robusto

Producto U2: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.

Resultado esperado U2: Implementa comunicación síncrona resiliente, seguridad distribuida, mensajería asíncrona, consistencia eventual en procesos de negocio, observabilidad operacional e integración frontend mediante el punto único de acceso.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S6](sesiones/S06_Comunicacion_Sincrona_Resiliente.md) | Comunicación síncrona resiliente entre servicios | `pagatu-orden-ms` | Llamada entre servicios con respuesta ante fallos |
| [S7](sesiones/S07_Seguridad_Distribuida.md) | Seguridad distribuida y control de acceso | Keycloak y servicios | Autenticación, autorización y rutas protegidas |
| [S8](sesiones/S08_Mensajeria_Asincrona.md) | Mensajería asíncrona entre servicios | Kafka, `pagatu-orden-ms`, `pagatu-pago-ms` | Eventos de negocio |
| [S9](sesiones/S09_Consistencia_Distribuida.md) | Consistencia distribuida en procesos de negocio | Orden y pago | Compensación e idempotencia |
| [S10](sesiones/S10_Observabilidad_Diagnostico.md) | Observabilidad y diagnóstico de sistemas distribuidos | Prometheus, Loki, Grafana | Logs, métricas y paneles |
| [S11](sesiones/S11_Integracion_Cliente_Frontend.md) | Integración con cliente frontend | `pagatu-frontend` | Cliente Angular por el Gateway |
| [S12](sesiones/S12_Evaluacion_Unidad_2.md) | Evaluación de la Unidad II | Sistema robusto | Sustentación del producto U2 |

### U3: Validación y consolidación del producto del curso

Producto U3: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.

Resultado esperado U3: Integra los componentes de las unidades anteriores, valida flujos completos, estabiliza documentación y despliegue local, prepara evidencias técnicas y sustenta el producto final.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S13](sesiones/S13_Validacion_End_to_End.md) | Validación end-to-end del producto del curso | Todo el sistema | Pruebas integrales |
| [S14](sesiones/S14_Revision_Estabilizacion.md) | Revisión técnica y estabilización del producto | Todo el sistema | Documentación y despliegue estables |
| [S15](sesiones/S15_Evaluacion_Unidad_3.md) | Evaluación de la Unidad III | Producto final | Sustentación del producto del curso |
| [S16](sesiones/S16_Continuacion_Evaluacion.md) | Continuación de la evaluación de la Unidad III | Producto final | Pendientes y cierre |

## Arquitectura

```mermaid
flowchart TB
    U["Usuario"] --> F["pagatu-frontend (Angular)"]
    F --> G["pagatu-gateway"]
    F -->|inicio de sesión| K["Keycloak"]
    K --> KP[("PostgreSQL de Keycloak")]
    G --> C["pagatu-catalogo-ms"]
    G --> O["pagatu-orden-ms"]
    G --> P["pagatu-pago-ms"]
    O -->|REST resiliente| C
    O -. eventos .-> B["Kafka"]
    B -. eventos .-> P
    C --> CD[("PostgreSQL")]
    O --> OD[("PostgreSQL")]
    P --> PD[("PostgreSQL")]
```

La configuración centralizada (`pagatu-config`), el registro de servicios (`pagatu-eureka`) y la observabilidad acompañan a todos los componentes.

## Enlaces

- [Sílabo 2026-2](silabo_dist_2026_2.md)
- [Guía de Proyecto Sello](proyecto-sello/index.md)
