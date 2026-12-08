# S6 - Comunicación síncrona resiliente entre servicios

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando un servicio necesita datos que son de otro, se los pide por red y espera la respuesta. Esa espera lo vuelve dependiente: si el otro servicio se cae o responde lento, el error se contagia y una falla pequeña termina deteniendo procesos que no tenían nada que ver. En esta sesión un servicio consulta a otro por su nombre y, cuando esa consulta falla, responde de forma controlada en vez de caerse con él.

### 1.2 Índice

1. Comunicación síncrona entre servicios.
2. Cliente declarativo y descubrimiento en el cliente.
3. Circuit Breaker y respuesta alternativa.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y verificar** la comunicación entre dos servicios con una respuesta controlada ante la falla del servicio consultado.

### 1.4 Producto de sesión

`pagatu-orden-ms` con su propia base de datos, configuración externa, registro en Eureka y ruta `/api/v1/ordenes` en el Gateway; consulta el nombre y el precio de cada producto a `pagatu-catalogo-ms` con OpenFeign, propaga `X-Trace-ID` entre ambos servicios y protege la llamada con un Circuit Breaker de Resilience4j cuyos estados `CLOSED`, `OPEN` y `HALF_OPEN` se verifican en `/actuator/circuitbreakers`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el patrón del servicio base (S1) y cómo se integra un servicio a configuración, registro y Gateway (S2-S4). | Guías S1 a S4 y esta guía. |
| Clase presencial | El docente construye en vivo la llamada entre servicios y su protección; cada estudiante replica el servicio de órdenes, provoca la caída del catálogo y recorre los tres estados del circuito. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de una orden con precios del catálogo, de una orden creada con el catálogo caído y del circuito abierto. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el catálogo lento que detuvo las ventas

En la tienda en línea (caso hipotético), el servicio de pedidos consulta al catálogo el precio de cada producto antes de registrar una venta. Una tarde, el catálogo empieza a tardar 30 segundos por una consulta pesada de un reporte. Cada pedido se queda esperando, los hilos del servicio de pedidos se agotan y deja de atender incluso a quien solo quería ver el estado de una compra anterior. El catálogo se recuperó en diez minutos; el servicio de pedidos necesitó un reinicio.

**Activación de conocimientos previos**

En S4 detuviste una instancia del catálogo y el Gateway siguió respondiendo. ¿Qué habría pasado si se detenían las dos?

**Comprensión**

¿Qué debería hacer el servicio de pedidos mientras el catálogo no responde, para seguir atendiendo sin inventar precios?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: servicio de órdenes que consulta el catálogo y resiste su caída.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Orden que consulta el catálogo**

```mermaid
flowchart TB
    CL["Cliente"] -->|"POST /api/v1/ordenes"| GW["pagatu-gateway<br/>18080"]
    GW --> OR["pagatu-orden-ms<br/>8082"]
    OR -->|"¿dónde está pagatu-catalogo-ms?"| EU["pagatu-eureka"]
    OR -->|"Circuit Breaker catalogo<br/>GET /api/v1/productos/{id}"| CAT["pagatu-catalogo-ms<br/>8080"]
    OR --> DBO[("PostgreSQL de órdenes<br/>15434")]
    CAT --> DBC[("PostgreSQL de catálogo<br/>15432")]
```

Lectura del diagrama: la orden entra por el Gateway. `pagatu-orden-ms` busca al catálogo en Eureka y le pide cada producto pasando por el Circuit Breaker. Cada servicio solo toca su propia base de datos: la orden guarda una copia del nombre y del precio, nunca lee la tabla de productos.

### 2.2 Comunicación síncrona entre servicios

En la **comunicación síncrona**, quien llama espera la respuesta antes de continuar. Es la forma natural de pedir un dato que se necesita ya, como el precio de un producto. Su costo es el **acoplamiento temporal**: si el servicio consultado no responde, quien llama tampoco puede terminar.

Un servicio que necesita datos de otro los pide por su API, nunca leyendo su base de datos. Por eso `orden_detalles.id_producto` no tiene llave foránea hacia `productos`: esa tabla está en otra base de datos.

La orden **copia** el nombre y el precio en el momento de la venta. Es un documento histórico: si mañana cambia el precio en el catálogo, la orden de hoy no debe cambiar.

### 2.3 Cliente declarativo y descubrimiento en el cliente

Un **cliente declarativo** describe la llamada con una interfaz anotada y deja que el framework arme la petición HTTP. **OpenFeign** lo implementa en Spring: `@FeignClient(name = "pagatu-catalogo-ms")` con un método `@GetMapping` se convierte en un cliente HTTP completo.

`name` no es una dirección: es el nombre lógico registrado en Eureka. Feign pregunta a Eureka por las instancias y reparte las llamadas entre ellas. Es el **descubrimiento en el cliente** de S3, ahora usado entre servicios.

El cliente no comparte la entidad del otro servicio: recibe un DTO con lo mínimo que necesita (`ProductoDto`: id, nombre, precio y si está activo).

### 2.4 Circuit Breaker y respuesta alternativa

Un **Circuit Breaker** envuelve una llamada que puede fallar y cuenta sus resultados. Si los fallos recientes superan un umbral, **abre el circuito**: deja de intentar la llamada real y ejecuta de inmediato una **respuesta alternativa** (*fallback*). Así, quien llama falla rápido y de forma controlada, y el servicio caído no recibe más carga mientras se recupera.

**Figura 3. Estados del Circuit Breaker**

```mermaid
flowchart TB
    C["CLOSED<br/>las llamadas pasan"] -->|"fallos superan el umbral"| O["OPEN<br/>respuesta alternativa inmediata"]
    O -->|"pasa el tiempo de espera"| H["HALF_OPEN<br/>pocas llamadas de prueba"]
    H -->|"las pruebas funcionan"| C
    H -->|"las pruebas fallan"| O
```

*Nota.* Adaptado de *CircuitBreaker*, por M. Fowler, 2014 (https://martinfowler.com/bliki/CircuitBreaker.html).

En el proyecto, la librería es **Resilience4j** y el circuito se llama `catalogo`. Cuenta las últimas 5 llamadas (ventana por conteo); si la mitad o más falla, se abre durante 10 segundos.

**Tabla 2. Patrones de resiliencia relacionados**

| Patrón | Qué decide | Relación con Circuit Breaker |
|---|---|---|
| Timeout | Cuánto esperar una llamada puntual. | Sin Circuit Breaker, cada llamada espera su propio timeout contra un servicio que ya se sabe caído. |
| Retry | Reintentar una llamada fallida. | Se combina con él; reintentar sin límite contra un servicio caído empeora la carga. |
| Bulkhead | Aislar recursos por dependencia. | Evita que una dependencia lenta agote los hilos de todo el servicio. |

*Nota.* Adaptado de *Catálogo de patrones*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

La respuesta alternativa es una decisión de negocio, no un truco técnico. En `pagatu`, si el precio no se puede confirmar, la orden se guarda en estado `CARRITO`, sin precio ni total, en vez de rechazar al cliente o inventar un precio. Cuando todos los precios se confirman, pasa a `PENDIENTE_PAGO`.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-orden-ms`, su consulta al catálogo con OpenFeign y su protección con Circuit Breaker (Producto de la sesión en 1.4).

**Propósito de la actividad:** tener el segundo servicio del sistema, que depende de otro y sigue funcionando cuando ese otro falla.

**Orientaciones metodológicas:** `pagatu-orden-ms` sigue el mismo patrón que el catálogo; la sesión se concentra en lo nuevo: la llamada entre servicios y su protección. Tú mismo provocas la caída del catálogo para verificar cada estado. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear `pagatu-orden-ms` y su base de datos.
- **3.3** Integrarlo a configuración, registro y Gateway.
- **3.4** Crear las tablas y las entidades.
- **3.5** Registrar órdenes sin consultar el catálogo.
- **3.6** Consultar el catálogo con OpenFeign.
- **3.7** Ver la falla sin protección.
- **3.8** Proteger la llamada con Circuit Breaker.
- **3.9** Recorrer los estados del circuito.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S4, no desde su propio avance individual.

```powershell
git clone --branch s04 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta en este orden: `pagatu-config`, `pagatu-eureka`, la base de datos y una instancia de `pagatu-catalogo-ms`, y `pagatu-gateway`.

```powershell
Invoke-RestMethod -Uri "http://localhost:18080/api/v1/productos/1"
```

**Producto del paso:** el producto 1 responde por el Gateway.

### 3.2 Crear `pagatu-orden-ms` y su base de datos

Responsabilidad del servicio:

```text
pagatu-orden-ms registra las órdenes de compra y sigue su estado.
No administra productos ni precios, y no cobra.
```

En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**, dentro de `services/`.

**Tabla 3. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | La misma versión 4.x de `pagatu-catalogo-ms` |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `pagatu-orden-ms` |
| Package name | `pe.edu.upeu.pagatu.orden` |
| Packaging | Jar |
| Dependencias | Spring Web, Validation, Lombok, Spring Boot DevTools, SpringDoc OpenAPI WebMvc UI, Spring Boot Actuator, Spring Data JPA, PostgreSQL Driver, Flyway Migration, Config Client, Eureka Discovery Client, OpenFeign |

Agrega `MapStruct` al `pom.xml` igual que en S1 (dependencia y `mapstruct-processor` en los dos `annotationProcessorPaths`).

**`services/pagatu-orden-ms/compose-dev.yml`**

```yaml
name: pagatu-orden-dev

services:
  postgres-orden-dev:
    image: postgres:16-alpine
    container_name: pagatu-postgres-orden-dev
    restart: unless-stopped
    environment:
      POSTGRES_DB: pagatu_orden_db
      POSTGRES_USER: pagatu
      POSTGRES_PASSWORD: pagatu
    ports:
      - "15434:5432"
    volumes:
      - pagatu_orden_dev_data:/var/lib/postgresql/data

volumes:
  pagatu_orden_dev_data:
```

```powershell
cd services/pagatu-orden-ms
docker compose -f compose-dev.yml up -d
```

Copia de `pagatu-catalogo-ms` las piezas comunes y ajústalas:

**Tabla 4. Piezas comunes que se copian del catálogo**

| Archivo | Cambio |
|---|---|
| `exception/ResourceNotFoundException.java` | Package `pe.edu.upeu.pagatu.orden.exception`. |
| `exception/GlobalExceptionHandler.java` | Package `pe.edu.upeu.pagatu.orden.exception`. |
| `filter/CorrelationIdFilter.java` | Package `pe.edu.upeu.pagatu.orden.filter`. |
| `src/main/resources/logback-spring.xml` | `logs/orden.log` y `logs/orden-%d{yyyy-MM-dd}.log`. |

**Producto del paso:** proyecto `services/pagatu-orden-ms` con las piezas comunes y la base de datos en el puerto `15434`.

### 3.3 Integrarlo a configuración, registro y Gateway

**`src/main/resources/application.yml`** (reemplaza a `application.properties`; elimina ese archivo):

```yaml
spring:
  application:
    name: pagatu-orden-ms
  profiles:
    active: dev
  config:
    import: "optional:configserver:${CONFIG_SERVER_URL:http://localhost:18888}"
```

**`infra/pagatu-config/config-repo/pagatu-orden-ms-dev.yml`**

```yaml
server:
  port: 8082

spring:
  datasource:
    url: jdbc:postgresql://localhost:15434/pagatu_orden_db
    username: pagatu
    password: pagatu
    driver-class-name: org.postgresql.Driver
  flyway:
    enabled: true
    locations: classpath:db/migration
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
    properties:
      hibernate:
        format_sql: true

springdoc:
  swagger-ui:
    path: /swagger-ui.html

logging:
  level:
    pe.edu.upeu.pagatu.orden: DEBUG

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always

eureka:
  instance:
    hostname: localhost
    instance-id: ${spring.application.name}:${server.port}
  client:
    service-url:
      defaultZone: http://localhost:18761/eureka
```

**`infra/pagatu-config/config-repo/pagatu-orden-ms-prod.yml`**

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
    username: ${DB_USER}
    password: ${DB_PASS}
    driver-class-name: org.postgresql.Driver
  flyway:
    enabled: true
    locations: classpath:db/migration
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

springdoc:
  swagger-ui:
    enabled: false
  api-docs:
    enabled: false

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: never

eureka:
  instance:
    instance-id: ${spring.application.name}:${random.value}
  client:
    service-url:
      defaultZone: http://pagatu-eureka:8761/eureka
```

**`config-repo/pagatu-gateway-dev.yml` y `pagatu-gateway-prod.yml`** (agrega en `routes`, junto a las del catálogo):

```yaml
            - id: pagatu-orden-ordenes
              uri: lb://pagatu-orden-ms
              predicates:
                - Path=/api/v1/ordenes/**
```

Reinicia `pagatu-gateway` para que lea la ruta nueva.

**Producto del paso:** `config-repo` con la configuración de órdenes y la ruta nueva en el Gateway.

### 3.4 Crear las tablas y las entidades

**`src/main/resources/db/migration/V1__create_orden_tables.sql`**

```sql
CREATE TABLE IF NOT EXISTS ordenes (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    id_cliente VARCHAR(36),
    fecha_creacion TIMESTAMP NOT NULL DEFAULT now(),
    estado VARCHAR(20) NOT NULL DEFAULT 'CARRITO',
    metodo_pago VARCHAR(20) NOT NULL,
    total NUMERIC(10,2),
    PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS orden_detalles (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    id_orden BIGINT NOT NULL REFERENCES ordenes(id),
    id_producto BIGINT NOT NULL,
    nombre_producto VARCHAR(150),
    cantidad INTEGER NOT NULL,
    precio_unitario NUMERIC(10,2),
    PRIMARY KEY (id)
);
```

`id_orden` sí es llave foránea porque ambas tablas son de este servicio. `id_producto` no lo es: el producto vive en otra base de datos. `nombre_producto`, `precio_unitario` y `total` aceptan nulos porque una orden puede guardarse sin precios confirmados. `id_cliente` es texto: en S7 guardará el identificador del usuario que entrega Keycloak.

**`entity/EstadoOrden.java`**

```java
package pe.edu.upeu.pagatu.orden.entity;

public enum EstadoOrden {
    CARRITO,
    PENDIENTE_PAGO,
    PAGADA,
    CANCELADA
}
```

**`entity/Orden.java`**

```java
package pe.edu.upeu.pagatu.orden.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import lombok.*;

@Entity
@Table(name = "ordenes")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Orden {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "id_cliente", length = 36)
    private String idCliente;

    @Column(name = "fecha_creacion", nullable = false)
    @Builder.Default
    private LocalDateTime fechaCreacion = LocalDateTime.now();

    @Enumerated(EnumType.STRING)
    @Column(name = "estado", nullable = false, length = 20)
    @Builder.Default
    private EstadoOrden estado = EstadoOrden.CARRITO;

    @Column(name = "metodo_pago", nullable = false, length = 20)
    private String metodoPago;

    @Column(name = "total", precision = 10, scale = 2)
    private BigDecimal total;

    @OneToMany(mappedBy = "orden", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<OrdenDetalle> detalles = new ArrayList<>();
}
```

**`entity/OrdenDetalle.java`**

```java
package pe.edu.upeu.pagatu.orden.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import lombok.*;

@Entity
@Table(name = "orden_detalles")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrdenDetalle {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "id_orden", nullable = false)
    private Orden orden;

    @Column(name = "id_producto", nullable = false)
    private Long idProducto;

    @Column(name = "nombre_producto", length = 150)
    private String nombreProducto;

    @Column(name = "cantidad", nullable = false)
    private Integer cantidad;

    @Column(name = "precio_unitario", precision = 10, scale = 2)
    private BigDecimal precioUnitario;
}
```

`@Enumerated(EnumType.STRING)` guarda el nombre del estado (`CARRITO`), no su posición. Con la posición, reordenar el `enum` cambiaría el significado de las filas ya guardadas.

**Producto del paso:** migración y entidades de órdenes listas.

### 3.5 Registrar órdenes sin consultar el catálogo

**Necesidad:** tener el CRUD de órdenes funcionando antes de depender de otro servicio.

**`dto/DetalleOrdenRequest.java`**

```java
package pe.edu.upeu.pagatu.orden.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class DetalleOrdenRequest {

    @NotNull
    private Long idProducto;

    @NotNull
    @Positive
    private Integer cantidad;
}
```

**`dto/OrdenRequest.java`**

```java
package pe.edu.upeu.pagatu.orden.dto;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import java.util.List;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class OrdenRequest {

    private String idCliente;

    @NotBlank
    private String metodoPago;

    @NotEmpty
    @Valid
    private List<DetalleOrdenRequest> detalles;
}
```

`idCliente` llega en la petición solo hasta S7, cuando se tomará del token del usuario.

**`dto/DetalleOrdenResponse.java`**

```java
package pe.edu.upeu.pagatu.orden.dto;

import java.math.BigDecimal;
import lombok.*;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class DetalleOrdenResponse {

    private Long idProducto;
    private String nombreProducto;
    private Integer cantidad;
    private BigDecimal precioUnitario;
    private BigDecimal subtotal;
}
```

**`dto/OrdenResponse.java`**

```java
package pe.edu.upeu.pagatu.orden.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;
import lombok.*;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrdenResponse {

    private Long id;
    private String idCliente;
    private LocalDateTime fechaCreacion;
    private String estado;
    private String metodoPago;
    private BigDecimal total;
    private List<DetalleOrdenResponse> detalles;
}
```

**`mapper/OrdenMapper.java`**

El subtotal no se guarda: se calcula al responder. MapStruct convierte el `enum` del estado a texto por su nombre.

```java
package pe.edu.upeu.pagatu.orden.mapper;

import org.mapstruct.Mapper;
import org.mapstruct.Mapping;
import pe.edu.upeu.pagatu.orden.dto.DetalleOrdenResponse;
import pe.edu.upeu.pagatu.orden.dto.OrdenResponse;
import pe.edu.upeu.pagatu.orden.entity.Orden;
import pe.edu.upeu.pagatu.orden.entity.OrdenDetalle;

@Mapper(componentModel = "spring")
public interface OrdenMapper {

    OrdenResponse toResponse(Orden orden);

    @Mapping(target = "subtotal", expression = "java(subtotal(detalle))")
    DetalleOrdenResponse toResponse(OrdenDetalle detalle);

    default java.math.BigDecimal subtotal(OrdenDetalle detalle) {
        if (detalle.getPrecioUnitario() == null) {
            return null;
        }
        return detalle.getPrecioUnitario().multiply(java.math.BigDecimal.valueOf(detalle.getCantidad()));
    }
}
```

**`repository/OrdenRepository.java`**

```java
package pe.edu.upeu.pagatu.orden.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.pagatu.orden.entity.Orden;

public interface OrdenRepository extends JpaRepository<Orden, Long> {
}
```

**`service/OrdenService.java`**

```java
package pe.edu.upeu.pagatu.orden.service;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.pagatu.orden.dto.DetalleOrdenRequest;
import pe.edu.upeu.pagatu.orden.dto.OrdenRequest;
import pe.edu.upeu.pagatu.orden.dto.OrdenResponse;
import pe.edu.upeu.pagatu.orden.entity.Orden;
import pe.edu.upeu.pagatu.orden.entity.OrdenDetalle;
import pe.edu.upeu.pagatu.orden.exception.ResourceNotFoundException;
import pe.edu.upeu.pagatu.orden.mapper.OrdenMapper;
import pe.edu.upeu.pagatu.orden.repository.OrdenRepository;

@Service
@RequiredArgsConstructor
public class OrdenService {

    private final OrdenRepository ordenRepository;
    private final OrdenMapper ordenMapper;

    @Transactional
    public OrdenResponse crear(OrdenRequest request) {
        Orden orden = Orden.builder()
                .idCliente(request.getIdCliente())
                .metodoPago(request.getMetodoPago())
                .build();

        for (DetalleOrdenRequest item : request.getDetalles()) {
            orden.getDetalles().add(OrdenDetalle.builder()
                    .orden(orden)
                    .idProducto(item.getIdProducto())
                    .cantidad(item.getCantidad())
                    .build());
        }

        return ordenMapper.toResponse(ordenRepository.save(orden));
    }

    @Transactional(readOnly = true)
    public List<OrdenResponse> listar() {
        return ordenRepository.findAll().stream()
                .map(ordenMapper::toResponse)
                .toList();
    }

    @Transactional(readOnly = true)
    public OrdenResponse obtener(Long id) {
        return ordenRepository.findById(id)
                .map(ordenMapper::toResponse)
                .orElseThrow(() -> new ResourceNotFoundException("Orden no encontrada: " + id));
    }
}
```

**`controller/OrdenController.java`**

```java
package pe.edu.upeu.pagatu.orden.controller;

import jakarta.validation.Valid;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import pe.edu.upeu.pagatu.orden.dto.OrdenRequest;
import pe.edu.upeu.pagatu.orden.dto.OrdenResponse;
import pe.edu.upeu.pagatu.orden.service.OrdenService;

@RestController
@RequestMapping("/api/v1/ordenes")
@RequiredArgsConstructor
public class OrdenController {

    private final OrdenService ordenService;

    @GetMapping
    public List<OrdenResponse> listar() {
        return ordenService.listar();
    }

    @GetMapping("/{id}")
    public OrdenResponse obtener(@PathVariable Long id) {
        return ordenService.obtener(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrdenResponse crear(@Valid @RequestBody OrdenRequest request) {
        return ordenService.crear(request);
    }
}
```

Ejecuta el servicio y prueba por el Gateway:

```powershell
.\mvnw.cmd spring-boot:run
```

```powershell
$base = "http://localhost:18080/api/v1/ordenes"
$body = '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":2}]}'
Invoke-RestMethod -Method Post -Uri $base -ContentType "application/json" -Body $body | ConvertTo-Json -Depth 4
curl.exe -i "$base/999"
```

**Producto del paso:** `PAGATU-ORDEN-MS` aparece en Eureka; la orden se crea con `201`, estado `CARRITO` y `nombreProducto`, `precioUnitario` y `total` en `null`; la orden 999 responde `404`. Es lo esperado: todavía no consulta el catálogo.

### 3.6 Consultar el catálogo con OpenFeign

**Necesidad:** completar cada línea con el nombre y el precio reales que tiene el catálogo.

**`PagatuOrdenMsApplication.java`** (agrega `@EnableFeignClients`):

```java
package pe.edu.upeu.pagatu.orden;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients
public class PagatuOrdenMsApplication {

    public static void main(String[] args) {
        SpringApplication.run(PagatuOrdenMsApplication.class, args);
    }
}
```

**`dto/ProductoDto.java`** (lo mínimo que la orden necesita del catálogo):

```java
package pe.edu.upeu.pagatu.orden.dto;

import java.math.BigDecimal;
import lombok.*;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class ProductoDto {

    private Long id;
    private String nombre;
    private BigDecimal precio;
    private Boolean activo;
}
```

**`client/ProductoClient.java`**

```java
package pe.edu.upeu.pagatu.orden.client;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import pe.edu.upeu.pagatu.orden.dto.ProductoDto;

@FeignClient(name = "pagatu-catalogo-ms")
public interface ProductoClient {

    @GetMapping("/api/v1/productos/{id}")
    ProductoDto obtener(@PathVariable("id") Long id);
}
```

**`config/FeignTraceConfig.java`** (la llamada al catálogo lleva el mismo `X-Trace-ID` de la petición original):

```java
package pe.edu.upeu.pagatu.orden.config;

import feign.RequestInterceptor;
import org.slf4j.MDC;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import pe.edu.upeu.pagatu.orden.filter.CorrelationIdFilter;

@Configuration
public class FeignTraceConfig {

    @Bean
    public RequestInterceptor traceIdInterceptor() {
        return template -> {
            String traceId = MDC.get(CorrelationIdFilter.MDC_KEY);
            if (traceId != null) {
                template.header(CorrelationIdFilter.TRACE_ID_HEADER, traceId);
            }
        };
    }
}
```

**`service/OrdenService.java`** (cambia)

Arriba, con los otros `import`:

```java
import java.math.BigDecimal;
import pe.edu.upeu.pagatu.orden.client.ProductoClient;
import pe.edu.upeu.pagatu.orden.dto.ProductoDto;
import pe.edu.upeu.pagatu.orden.entity.EstadoOrden;
```

Agrega el campo `private final ProductoClient productoClient;` y reemplaza `crear`:

```java
    @Transactional
    public OrdenResponse crear(OrdenRequest request) {
        Orden orden = Orden.builder()
                .idCliente(request.getIdCliente())
                .metodoPago(request.getMetodoPago())
                .build();
        BigDecimal total = BigDecimal.ZERO;

        for (DetalleOrdenRequest item : request.getDetalles()) {
            ProductoDto producto = productoClient.obtener(item.getIdProducto());
            orden.getDetalles().add(OrdenDetalle.builder()
                    .orden(orden)
                    .idProducto(item.getIdProducto())
                    .nombreProducto(producto.getNombre())
                    .cantidad(item.getCantidad())
                    .precioUnitario(producto.getPrecio())
                    .build());
            total = total.add(producto.getPrecio().multiply(BigDecimal.valueOf(item.getCantidad())));
        }

        orden.setTotal(total);
        orden.setEstado(EstadoOrden.PENDIENTE_PAGO);
        return ordenMapper.toResponse(ordenRepository.save(orden));
    }
```

**Prueba:**

```powershell
Invoke-RestMethod -Method Post -Uri $base -ContentType "application/json" -Body $body -Headers @{ "X-Trace-ID" = "orden-s06" } | ConvertTo-Json -Depth 4
```

Busca `[orden-s06]` en las terminales de `pagatu-orden-ms` y de `pagatu-catalogo-ms`.

**Producto del paso:** la orden responde con estado `PENDIENTE_PAGO`, el nombre y el precio del producto 1 y el total calculado; la misma traza aparece en los dos servicios.

**Error frecuente:** `No qualifying bean of type 'ProductoClient'`. Falta `@EnableFeignClients` en la clase principal.

### 3.7 Ver la falla sin protección

Detén `pagatu-catalogo-ms` (`Ctrl+C`) y repite la petición de 3.6.

**Producto del paso:** la API responde `500` y la terminal de órdenes muestra una excepción de Feign o del balanceador. La caída del catálogo se contagió a las órdenes. Vuelve a levantar el catálogo.

### 3.8 Proteger la llamada con Circuit Breaker

**`pom.xml`** (agrega). Usa el artefacto para Spring Boot 4:

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot4</artifactId>
    <version>2.4.0</version>
</dependency>
```

**`config-repo/pagatu-orden-ms-dev.yml`** (agrega al final, y agrega `circuitbreakers` a la lista de `include`):

```yaml
resilience4j:
  circuitbreaker:
    instances:
      catalogo:
        sliding-window-size: 5
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
```

```yaml
        include: health,info,metrics,circuitbreakers
```

**Tabla 5. Qué decide cada parámetro**

| Parámetro | Qué decide |
|---|---|
| `sliding-window-size` | Cuántas llamadas recientes se cuentan. |
| `minimum-number-of-calls` | Cuántas llamadas hacen falta antes de calcular la tasa de fallos. |
| `failure-rate-threshold` | Porcentaje de fallos que abre el circuito. |
| `wait-duration-in-open-state` | Cuánto tiempo se queda abierto antes de probar. |
| `permitted-number-of-calls-in-half-open-state` | Cuántas llamadas de prueba se permiten al reintentar. |

**`service/ProductoConsultaService.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.orden.service;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import pe.edu.upeu.pagatu.orden.client.ProductoClient;
import pe.edu.upeu.pagatu.orden.dto.ProductoDto;

@Slf4j
@Service
@RequiredArgsConstructor
public class ProductoConsultaService {

    private final ProductoClient productoClient;

    @CircuitBreaker(name = "catalogo", fallbackMethod = "productoNoDisponible")
    public ProductoDto consultar(Long idProducto) {
        return productoClient.obtener(idProducto);
    }

    public ProductoDto productoNoDisponible(Long idProducto, Throwable ex) {
        log.warn("Catalogo no disponible para el producto {}: {}", idProducto, ex.getMessage());
        return null;
    }
}
```

La respuesta alternativa recibe los mismos parámetros que el método protegido más la excepción. El nombre `catalogo` debe coincidir con el de `config-repo`; si no coincide, Resilience4j usa sus valores por defecto sin avisar.

**`service/OrdenService.java`** (cambia)

Reemplaza el campo `ProductoClient` por `private final ProductoConsultaService productoConsultaService;`, quita su `import` y reemplaza `crear`:

```java
    @Transactional
    public OrdenResponse crear(OrdenRequest request) {
        Orden orden = Orden.builder()
                .idCliente(request.getIdCliente())
                .metodoPago(request.getMetodoPago())
                .build();
        BigDecimal total = BigDecimal.ZERO;
        boolean preciosConfirmados = true;

        for (DetalleOrdenRequest item : request.getDetalles()) {
            ProductoDto producto = productoConsultaService.consultar(item.getIdProducto());
            OrdenDetalle detalle = OrdenDetalle.builder()
                    .orden(orden)
                    .idProducto(item.getIdProducto())
                    .cantidad(item.getCantidad())
                    .build();

            if (producto == null) {
                preciosConfirmados = false;
            } else {
                detalle.setNombreProducto(producto.getNombre());
                detalle.setPrecioUnitario(producto.getPrecio());
                total = total.add(producto.getPrecio().multiply(BigDecimal.valueOf(item.getCantidad())));
            }
            orden.getDetalles().add(detalle);
        }

        orden.setTotal(preciosConfirmados ? total : null);
        orden.setEstado(preciosConfirmados ? EstadoOrden.PENDIENTE_PAGO : EstadoOrden.CARRITO);
        return ordenMapper.toResponse(ordenRepository.save(orden));
    }
```

Si falta un precio, el total queda en `null` en vez de mostrar una suma parcial que parecería definitiva.

**Producto del paso:** la llamada al catálogo pasa por el circuito `catalogo` y la orden decide su estado según los precios que logró confirmar.

**Error frecuente:** con el catálogo caído sigue apareciendo `500`, como si el Circuit Breaker no existiera. El método protegido está dentro de `OrdenService` y se llama con `this`. La anotación funciona con un *proxy* que solo intercepta llamadas que llegan desde otro bean; por eso el método vive en `ProductoConsultaService`.

### 3.9 Recorrer los estados del circuito

Reinicia `pagatu-orden-ms` y consulta el circuito:

```powershell
Invoke-RestMethod -Uri "http://localhost:8082/actuator/circuitbreakers" | ConvertTo-Json -Depth 4
```

1. **CLOSED.** Con el catálogo arriba, crea una orden: estado `PENDIENTE_PAGO` y circuito `CLOSED`.
2. **Respuesta alternativa.** Detén el catálogo y crea una orden: responde `201` con estado `CARRITO`, `total` en `null` y la línea sin nombre ni precio.
3. **OPEN.** Repite la petición cinco veces y consulta el circuito: `OPEN`. Mientras está abierto, las órdenes responden de inmediato, sin intentar la llamada, y la terminal registra el aviso de la respuesta alternativa.
4. **HALF_OPEN.** Levanta el catálogo, espera a que aparezca en Eureka y a que pasen los 10 segundos. La siguiente orden pasa el circuito a `HALF_OPEN`.
5. **CLOSED otra vez.** Crea dos órdenes más: con tres llamadas de prueba exitosas, el circuito vuelve a `CLOSED` y las órdenes salen en `PENDIENTE_PAGO`.

**Producto del paso:** capturas del circuito en `CLOSED`, `OPEN` y `HALF_OPEN`, y órdenes en `PENDIENTE_PAGO` y en `CARRITO`.

**Reto para quien termina antes** (no está resuelto en la guía): pide una orden con el producto 9999. El catálogo responde `404` y la orden queda en `CARRITO`, como si el catálogo estuviera caído. Propón cómo distinguir "el producto no existe" de "el catálogo no responde".

### 3.10 Documentar y subir el avance

Crea `services/pagatu-orden-ms/README.md` con: responsabilidad, cómo levantar la base de datos y el servicio, la tabla de endpoints, de qué servicio depende y qué pasa cuando ese servicio no responde.

```powershell
git add .
git commit -m "S6: pagatu-orden-ms con Feign y Circuit Breaker"
git tag s06
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `pagatu-orden-ms` y la etiqueta `s06`.

**Evidencia de aprendizaje:** `pagatu-orden-ms` registrado y accesible por el Gateway, orden con precios del catálogo y la misma traza en ambos servicios, orden en `CARRITO` con el catálogo caído, circuito verificado en sus tres estados y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Implementa **una llamada síncrona resiliente entre dos servicios de tu proyecto**.

1. Elige un dato que un servicio de tu dominio necesita de otro y defínelo como un DTO mínimo.
2. Consúltalo con un cliente declarativo por nombre lógico, propagando la traza.
3. Protege la llamada con un Circuit Breaker con nombre y parámetros propios en `config-repo`, y una respuesta alternativa con sentido de negocio.
4. Demuestra el flujo correcto, la respuesta alternativa con el servicio consultado detenido y los tres estados del circuito.

### 4.2 Propósito

Demostrar que puedes hacer depender un servicio de otro sin que la falla de uno detenga al otro.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S06_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué decidiste que haga tu servicio cuando el otro no responde, y por qué esa respuesta es correcta para tu negocio?
```

**Anexo: Feedback de la sesión** (última hoja del PDF)

1. ¿Cuál es el aprendizaje más importante que te llevas de la clase de hoy?
2. ¿Qué punto de la clase te resultó más confuso o te dejó con dudas?
3. ¿Tienes alguna pregunta que te gustaría que sea respondida la siguiente clase?
4. Sobre tu nivel de comprensión: ¡Entendido! / Más o menos / Necesito ayuda.
5. ¿Cómo puedo ayudarte a comprender mejor el tema?
6. ¿Cómo te autoevaluarías? Muy comprometido/a / Comprometido/a / Poco comprometido/a.
7. Mi satisfacción con la clase fue... (del 1 al 10).

### 4.4 Criterios mínimos de aceptación

- El archivo respeta el nombre solicitado.
- La llamada entre servicios propios usa el nombre lógico, no una dirección fija.
- El servicio consumidor no lee la base de datos del otro: usa un DTO mínimo.
- Hay evidencia del flujo correcto con la misma traza en ambos servicios.
- Hay evidencia de la respuesta alternativa con el servicio consultado detenido.
- Hay evidencia del circuito en `CLOSED`, `OPEN` y `HALF_OPEN`, con su configuración en `config-repo`.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué tu servicio consulta al otro por su API y no por su base de datos?
2. ¿Cómo encuentra el cliente declarativo una instancia del otro servicio?
3. ¿Qué diferencia hay entre un timeout y un Circuit Breaker?
4. ¿Por qué el método protegido no puede llamarse con `this` desde la misma clase?
5. ¿Qué pasa con las llamadas mientras el circuito está abierto?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Comunicación entre servicios por nombre lógico* | 25 | Cliente declarativo con DTO mínimo y traza propagada. | Llamada funcional sin traza propagada. | Llamada con dirección fija o datos de más. | No hay llamada entre servicios. | |
| 2. Respuesta controlada ante fallos* | 25 | Respuesta alternativa con sentido de negocio, verificada con el servicio detenido. | Respuesta alternativa genérica. | Captura el error sin decisión de negocio. | El fallo se propaga. | |
| 3. Estados del Circuit Breaker* | 25 | Los tres estados evidenciados con su configuración externa. | Dos estados evidenciados. | Circuito configurado sin evidencia de estados. | Sin Circuit Breaker. | |
| 4. Comprensión de la comunicación resiliente* | 25 | Explica acoplamiento, descubrimiento, estados y *proxy* con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

\* Agregado manual (el criterio no es cita literal del sílabo).

Nota final = suma de (`Peso` / 100 × `Puntos del nivel obtenido`) = ____ / 20.

Para usar la rúbrica con IA, solicita:

```text
Evalúa el PDF usando la rúbrica de la sesión (A=20, B=15, C=10, D=5).
Justifica cada nivel, verifica reloj y usuario visibles y coherencia con los commits.
Calcula la nota: suma de (Peso/100 × Puntos). Indica 2 fortalezas y 2 recomendaciones.
```

## 5. Cierre

Tiempo: 5 min.

**Resumen breve:** `pagatu-orden-ms` consulta al catálogo por su nombre, copia el precio de la venta y, si el catálogo no responde, guarda la orden en `CARRITO` en vez de caerse con él.

**Dinámica participativa:** el docente detiene y levanta el catálogo mientras el grupo predice el estado del circuito y el estado de la siguiente orden.

**Metacognición:** ¿qué parte te costó más: la llamada entre servicios, el *proxy* del Circuit Breaker o decidir la respuesta alternativa?

**Proyección:** hoy cualquiera puede crear órdenes a nombre de cualquier cliente. En la siguiente sesión el sistema sabrá quién hace cada petición y qué puede hacer.

## Bibliografía

- Fowler, M. (2014). *CircuitBreaker*. https://martinfowler.com/bliki/CircuitBreaker.html
- Resilience4j. (s. f.). *Resilience4j documentation*. https://resilience4j.readme.io/
- SACAViX. (2026). *Catálogo de patrones*. SACAViX System Design. https://systemdesign.sacavix.com/patterns
- Spring. (s. f.). *Spring Cloud OpenFeign reference documentation*. https://docs.spring.io/spring-cloud-openfeign/reference/
