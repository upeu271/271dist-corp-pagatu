# S8 - Mensajería asíncrona entre servicios

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Hay tareas que no necesitan respuesta inmediata: quien las inicia solo necesita saber que alguien se encargará de ellas. Si se resuelven con llamadas que esperan, cada servicio queda atado a la disponibilidad y a la velocidad de los demás. En esta sesión un servicio anuncia un hecho de negocio y sigue con su trabajo; otro servicio reacciona a ese hecho cuando puede, sin que ninguno de los dos conozca la dirección del otro.

### 1.2 Índice

1. Comunicación síncrona y asíncrona.
2. Broker, topic, productor y consumidor.
3. Evento de negocio y su contrato.
4. Desacople entre servicios.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y verificar** la comunicación por eventos entre servicios desacoplados, con publicación y consumo comprobables.

### 1.4 Producto de sesión

`Apache Kafka` en Docker con `Kafka UI`; topics `orden-eventos` y `pago-eventos`; `pagatu-orden-ms` publica `orden.creada` después de guardar la orden; `pagatu-pago-ms` (nuevo) lo consume, registra el pago y publica `pago.validado`; `pagatu-orden-ms` lo consume y marca la orden como `PAGADA`. Pagos consultables por `ADMIN` en `/api/v1/pagos` a través del Gateway.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el flujo de creación de una orden (S6) y cómo se obtiene un token por usuario (S7). | Guías S6 y S7, y esta guía. |
| Clase presencial | El docente levanta Kafka y publica el primer evento; cada estudiante construye el consumidor en `pagatu-pago-ms`, cierra el ciclo de vuelta en `pagatu-orden-ms` y prueba el desacople deteniendo el consumidor. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión del recorrido completo de una orden hasta `PAGADA` y de los eventos en Kafka UI. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el cliente que esperaba al banco

En la tienda en línea (caso hipotético), el servicio de pedidos llama al servicio de pagos y espera su respuesta antes de confirmar la compra. Un viernes en la noche, el proveedor de pagos tarda 40 segundos por transacción. Los clientes ven la pantalla de carga, muchos vuelven a presionar "Comprar" y se generan pedidos duplicados. Cuando el servicio de pagos se reinicia para una actualización, nadie puede comprar durante esos minutos, aunque el catálogo y los pedidos funcionan perfectamente.

**Activación de conocimientos previos**

En S6 la orden esperaba la respuesta del catálogo. ¿Qué parte de ese diseño se repetiría si la orden llamara también a pagos?

**Comprensión**

¿Qué tendría que pasar para que una compra quede registrada aunque el servicio de pagos esté detenido en ese momento?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: orden y pago comunicados por eventos.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Orden y pago comunicados por eventos**

```mermaid
flowchart TB
    CL["Cliente con token"] -->|"POST /api/v1/ordenes"| GW["pagatu-gateway"]
    GW --> OR["pagatu-orden-ms"]
    OR -->|"1. publica orden.creada"| T1[["Kafka: orden-eventos"]]
    T1 -->|"2. consume"| PA["pagatu-pago-ms"]
    PA -->|"3. publica pago.validado"| T2[["Kafka: pago-eventos"]]
    T2 -->|"4. consume: orden PAGADA"| OR
    OR --> DBO[("PostgreSQL de órdenes")]
    PA --> DBP[("PostgreSQL de pagos<br/>15435")]
    UI["Kafka UI<br/>18085"] -.-> T1
    UI -.-> T2
```

Lectura del diagrama: la orden responde al cliente en cuanto la guarda y publica el evento. Pagos lo consume cuando puede, registra el pago y publica su propio evento, que la orden consume para pasar a `PAGADA`. Ningún servicio llama al otro: los dos solo conocen los topics.

### 2.2 Comunicación síncrona y asíncrona

**Tabla 2. Comunicación síncrona y asíncrona**

| | Síncrona (S6) | Asíncrona (hoy) |
|---|---|---|
| Quien envía | Espera la respuesta. | Publica y sigue. |
| Si el otro está caído | La operación falla o usa una respuesta alternativa. | El mensaje espera en el broker hasta que el otro vuelva. |
| Conocimiento mutuo | Quien llama conoce el nombre y la API del otro. | Cada uno solo conoce el topic y el formato del evento. |
| Conviene para | Datos que se necesitan ya, como un precio. | Reacciones a hechos que pueden ocurrir después, como un cobro. |

El costo de lo asíncrono es que el resultado no es inmediato: justo después de crear la orden, todavía no está pagada. El sistema llega a un estado consistente un momento después (**consistencia eventual**).

### 2.3 Broker, topic, productor y consumidor

Un **broker de mensajes** recibe, guarda y entrega mensajes entre aplicaciones. **Apache Kafka** guarda los mensajes en un registro ordenado que no se borra al leerse.

**Tabla 3. Conceptos de Kafka**

| Concepto | Qué es | En `pagatu` |
|---|---|---|
| Topic | Canal con nombre donde se publican mensajes de un tema. | `orden-eventos`, `pago-eventos`. |
| Partición | División de un topic; el orden se garantiza dentro de cada una. | 3 por topic. |
| Clave | Valor que decide la partición; misma clave, misma partición. | El id de la orden. |
| Offset | Posición de un mensaje dentro de su partición. | Visible en Kafka UI. |
| Productor | Aplicación que publica. | Orden publica en `orden-eventos`; pago en `pago-eventos`. |
| Consumidor y grupo | Aplicación que lee; un grupo reparte las particiones entre sus instancias y recuerda hasta dónde leyó. | Grupos `pagatu-pago-ms` y `pagatu-orden-ms`. |

Usar el id de la orden como clave hace que todos los eventos de una misma orden caigan en la misma partición y se lean en orden.

**Figura 3. Publicación y suscripción**

```mermaid
flowchart TB
    P["Productor"] -->|publica| T[["Topic"]]
    T --> C1["Consumidor del grupo A"]
    T --> C2["Consumidor del grupo B"]
```

*Nota.* Adaptado de *Publish-Subscribe*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

### 2.4 Evento de negocio y su contrato

Un **evento** comunica algo que ya ocurrió en el negocio, en pasado: `orden.creada`, `pago.validado`. No es una orden para el otro servicio, sino un hecho al que cada interesado reacciona a su manera.

El **contrato del evento** es el formato que productor y consumidor acuerdan. Cada servicio tiene su propia clase para el evento, con los mismos campos; no comparten código, solo el contrato.

**Tabla 4. Contrato de los eventos**

| Evento | Topic | Campos | Productor | Consumidor |
|---|---|---|---|---|
| `orden.creada` | `orden-eventos` | `tipoEvento`, `ordenId`, `idCliente`, `total`, `metodoPago`, `origen`, `timestamp` | `pagatu-orden-ms` | `pagatu-pago-ms` |
| `pago.validado` | `pago-eventos` | `tipoEvento`, `ordenId`, `monto`, `estado`, `origen`, `timestamp` | `pagatu-pago-ms` | `pagatu-orden-ms` |

El evento lleva todo lo que el consumidor necesita, como el `total` y el `idCliente`, para que no tenga que llamar de vuelta al productor.

### 2.5 Desacople entre servicios

Dos servicios están **desacoplados** cuando uno puede cambiar, detenerse o escalar sin que el otro lo note. Con eventos se logran tres desacoples:

- **De dirección:** la orden no sabe dónde está pagos, ni cuántas instancias tiene.
- **De tiempo:** si pagos está detenido, los eventos esperan en Kafka y se procesan al volver.
- **De cantidad:** mañana otro servicio (por ejemplo, de notificaciones) puede consumir `orden.creada` sin tocar el código de la orden.

La orden publica el evento **después de confirmar** su transacción en la base de datos. Si lo publicara antes y la transacción fallara, pagos cobraría una orden que no existe.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del flujo de eventos entre `pagatu-orden-ms` y el nuevo `pagatu-pago-ms` (Producto de la sesión en 1.4).

**Propósito de la actividad:** separar la creación de la orden de su cobro, para que ninguno de los dos detenga al otro.

**Orientaciones metodológicas:** primero se prueba Kafka solo, por consola; después se conectan los servicios. Kafka UI queda abierto toda la sesión para ver cada evento. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Levantar Kafka y probarlo por consola.
- **3.3** Crear `pagatu-pago-ms`.
- **3.4** Configurar Kafka en `pagatu-pago-ms`.
- **3.5** Consumir `orden.creada` y publicar `pago.validado`.
- **3.6** Publicar `orden.creada` desde `pagatu-orden-ms`.
- **3.7** Consumir `pago.validado` y probar de punta a punta.
- **3.8** Probar el desacople.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S7, no desde su propio avance individual.

```powershell
git clone --branch s07 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta Keycloak, `pagatu-config`, `pagatu-eureka`, `pagatu-catalogo-ms`, `pagatu-orden-ms` y `pagatu-gateway`, y carga las funciones `Get-Token` y `Show-Token` de S7.

```powershell
$tokenCliente1 = Get-Token "cliente1" "cliente123"
$gw = "http://localhost:18080/api/v1"
$h1 = @{ Authorization = "Bearer $tokenCliente1" }
$body = '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":2}]}'
Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body $body -Headers $h1 | Select-Object id, estado, total
```

**Producto del paso:** la orden se crea en `PENDIENTE_PAGO` y ahí se queda: nadie la cobra todavía.

### 3.2 Levantar Kafka y probarlo por consola

**`kafka/compose-dev.yml`**

```yaml
name: pagatu-kafka-dev

services:
  kafka:
    image: apache/kafka:4.3.1
    container_name: pagatu-kafka-dev
    restart: unless-stopped
    ports:
      - "19092:19092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: INTERNAL://0.0.0.0:9092,EXTERNAL://0.0.0.0:19092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka:9092,EXTERNAL://localhost:19092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"
    networks:
      pagatu-kafka-dev-net:
        aliases:
          - kafka

  kafka-ui:
    image: ghcr.io/kafbat/kafka-ui:v1.5.0
    container_name: pagatu-kafka-ui-dev
    restart: unless-stopped
    ports:
      - "18085:8080"
    depends_on:
      - kafka
    environment:
      KAFKA_CLUSTERS_0_NAME: pagatu-dev
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    networks:
      - pagatu-kafka-dev-net

networks:
  pagatu-kafka-dev-net:
    name: pagatu-kafka-dev-net
```

Kafka corre sin ZooKeeper (modo KRaft). Tiene dos direcciones: `kafka:9092` para quien está dentro de la red Docker, como Kafka UI, y `localhost:19092` para los servicios que corren en tu equipo. Los topics no se crean solos: los declara el código.

```powershell
docker compose -f kafka/compose-dev.yml up -d
docker exec -it pagatu-kafka-dev /opt/kafka/bin/kafka-topics.sh --create --topic prueba --partitions 1 --replication-factor 1 --bootstrap-server kafka:9092
```

Terminal **consumidor**:

```powershell
docker exec -it pagatu-kafka-dev /opt/kafka/bin/kafka-console-consumer.sh --topic prueba --from-beginning --bootstrap-server kafka:9092
```

Terminal **productor**: escribe dos líneas y luego sal con `Ctrl+C`.

```powershell
docker exec -it pagatu-kafka-dev /opt/kafka/bin/kafka-console-producer.sh --topic prueba --bootstrap-server kafka:9092
```

Detén el consumidor con `Ctrl+C` y vuelve a ejecutarlo: los mensajes siguen ahí, porque Kafka no los borra al leerlos.

**Producto del paso:** los mensajes escritos en el productor aparecen en el consumidor, y en `http://localhost:18085` el topic `prueba` muestra cada mensaje con su partición y su offset.

### 3.3 Crear `pagatu-pago-ms`

Responsabilidad del servicio:

```text
pagatu-pago-ms registra los pagos de las órdenes y avisa cuando un pago queda validado.
No crea órdenes ni conoce productos.
```

En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**, dentro de `services/`.

**Tabla 5. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Artifact Id | `pagatu-pago-ms` |
| Package name | `pe.edu.upeu.pagatu.pago` |
| Dependencias | Las de `pagatu-orden-ms` sin OpenFeign, más Spring for Apache Kafka y OAuth2 Resource Server |

Agrega `MapStruct` como en S1.

**`compose-dev.yml`** (en `services/pagatu-pago-ms`): el mismo de órdenes cambiando `orden` por `pago` en los nombres y el puerto por `"15435:5432"`. El contenedor queda como `pagatu-postgres-pago-dev`.

Copia de `pagatu-orden-ms` las piezas comunes cambiando `orden` por `pago` en el package y en el archivo de registro: `exception/`, `filter/CorrelationIdFilter.java`, `config/SecurityConfig.java`, `logback-spring.xml` y `application.yml` (con `name: pagatu-pago-ms`).

**`src/main/resources/db/migration/V1__create_pagos.sql`**

```sql
CREATE TABLE IF NOT EXISTS pagos (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    orden_id BIGINT NOT NULL,
    id_cliente VARCHAR(36),
    monto NUMERIC(12,2) NOT NULL,
    metodo_pago VARCHAR(20) NOT NULL,
    estado VARCHAR(20) NOT NULL,
    fecha_pago TIMESTAMP NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_pagos_orden UNIQUE (orden_id)
);
```

`orden_id` no es llave foránea: la orden vive en otra base de datos. La restricción `UNIQUE` asegura un solo pago por orden; S9 la aprovechará.

**`entity/EstadoPago.java`**

```java
package pe.edu.upeu.pagatu.pago.entity;

public enum EstadoPago {
    VALIDADO
}
```

**`entity/Pago.java`**

```java
package pe.edu.upeu.pagatu.pago.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import lombok.*;

@Entity
@Table(name = "pagos")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Pago {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "orden_id", nullable = false, unique = true)
    private Long ordenId;

    @Column(name = "id_cliente", length = 36)
    private String idCliente;

    @Column(name = "monto", nullable = false, precision = 12, scale = 2)
    private BigDecimal monto;

    @Column(name = "metodo_pago", nullable = false, length = 20)
    private String metodoPago;

    @Enumerated(EnumType.STRING)
    @Column(name = "estado", nullable = false, length = 20)
    private EstadoPago estado;

    @Column(name = "fecha_pago", nullable = false)
    private LocalDateTime fechaPago;
}
```

**`repository/PagoRepository.java`**

```java
package pe.edu.upeu.pagatu.pago.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.pagatu.pago.entity.Pago;

public interface PagoRepository extends JpaRepository<Pago, Long> {
}
```

**`dto/PagoResponse.java`**

```java
package pe.edu.upeu.pagatu.pago.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import lombok.*;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class PagoResponse {

    private Long id;
    private Long ordenId;
    private String idCliente;
    private BigDecimal monto;
    private String metodoPago;
    private String estado;
    private LocalDateTime fechaPago;
}
```

**`mapper/PagoMapper.java`**

```java
package pe.edu.upeu.pagatu.pago.mapper;

import org.mapstruct.Mapper;
import pe.edu.upeu.pagatu.pago.dto.PagoResponse;
import pe.edu.upeu.pagatu.pago.entity.Pago;

@Mapper(componentModel = "spring")
public interface PagoMapper {

    PagoResponse toResponse(Pago pago);
}
```

**Producto del paso:** proyecto `services/pagatu-pago-ms` con su base de datos en `15435`, su tabla y su entidad.

### 3.4 Configurar Kafka en `pagatu-pago-ms`

**`config-repo/pagatu-pago-ms-dev.yml`**

```yaml
server:
  port: 8086

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:18180/realms/pagatu
  datasource:
    url: jdbc:postgresql://localhost:15435/pagatu_pago_db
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
  kafka:
    bootstrap-servers: localhost:19092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      properties:
        spring.json.add.type.headers: false
    consumer:
      group-id: pagatu-pago-ms
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.value.default.type: pe.edu.upeu.pagatu.pago.event.OrdenCreadaEvento
        spring.json.trusted.packages: pe.edu.upeu.pagatu.pago.event
        spring.json.use.type.headers: false

app:
  kafka:
    topic:
      ordenes: orden-eventos
      pagos: pago-eventos

logging:
  level:
    pe.edu.upeu.pagatu.pago: DEBUG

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

**Tabla 6. Qué decide la configuración de Kafka**

| Propiedad | Qué decide |
|---|---|
| `bootstrap-servers` | Dirección de Kafka para un servicio que corre fuera de Docker. |
| `value-serializer` | El evento sale como JSON. |
| `spring.json.add.type.headers: false` | No envía el nombre de la clase Java: cada servicio tiene su propia clase con el mismo contrato. |
| `group-id` | Nombre del grupo que recuerda hasta dónde leyó este servicio. |
| `auto-offset-reset: earliest` | La primera vez que el grupo se conecta, lee desde el inicio del topic. |
| `ErrorHandlingDeserializer` | Un mensaje mal formado se registra como error sin detener al consumidor. |
| `spring.json.value.default.type` | La clase en la que se convierte el JSON recibido. |

Crea también `pagatu-pago-ms-prod.yml` con el mismo patrón que el de órdenes, más `spring.kafka.bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS}`.

**`config/KafkaTopicsConfig.java`**

```java
package pe.edu.upeu.pagatu.pago.config;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaTopicsConfig {

    @Bean
    public NewTopic ordenEventos(@Value("${app.kafka.topic.ordenes}") String nombre) {
        return TopicBuilder.name(nombre).partitions(3).replicas(1).build();
    }

    @Bean
    public NewTopic pagoEventos(@Value("${app.kafka.topic.pagos}") String nombre) {
        return TopicBuilder.name(nombre).partitions(3).replicas(1).build();
    }
}
```

Al arrancar, Spring crea los topics si no existen. Si ya existen, no cambia sus particiones.

**Producto del paso:** configuración de Kafka en `config-repo` y topics declarados en el código.

### 3.5 Consumir `orden.creada` y publicar `pago.validado`

**`event/OrdenCreadaEvento.java`**

```java
package pe.edu.upeu.pagatu.pago.event;

import java.math.BigDecimal;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrdenCreadaEvento {

    private String tipoEvento;
    private Long ordenId;
    private String idCliente;
    private BigDecimal total;
    private String metodoPago;
    private String origen;
    private Long timestamp;
}
```

**`event/PagoEvento.java`**

```java
package pe.edu.upeu.pagatu.pago.event;

import java.math.BigDecimal;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class PagoEvento {

    private String tipoEvento;
    private Long ordenId;
    private BigDecimal monto;
    private String estado;
    private String origen;
    private Long timestamp;
}
```

**`messaging/PagoEventosProducer.java`**

```java
package pe.edu.upeu.pagatu.pago.messaging;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionSynchronization;
import org.springframework.transaction.support.TransactionSynchronizationManager;
import pe.edu.upeu.pagatu.pago.event.PagoEvento;

@Slf4j
@Component
@RequiredArgsConstructor
public class PagoEventosProducer {

    private final KafkaTemplate<String, PagoEvento> kafkaTemplate;

    @Value("${app.kafka.topic.pagos}")
    private String topicPagos;

    public void publicarTrasCommit(PagoEvento evento) {
        if (TransactionSynchronizationManager.isSynchronizationActive()) {
            TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    enviar(evento);
                }
            });
        } else {
            enviar(evento);
        }
    }

    private void enviar(PagoEvento evento) {
        kafkaTemplate.send(topicPagos, String.valueOf(evento.getOrdenId()), evento)
                .whenComplete((resultado, ex) -> {
                    if (ex != null) {
                        log.error("Error al publicar {} de la orden {}: {}",
                                evento.getTipoEvento(), evento.getOrdenId(), ex.getMessage());
                        return;
                    }
                    log.info("Publicado {} de la orden {} en particion {} offset {}",
                            evento.getTipoEvento(), evento.getOrdenId(),
                            resultado.getRecordMetadata().partition(), resultado.getRecordMetadata().offset());
                });
    }
}
```

`publicarTrasCommit` espera a que la transacción de la base de datos se confirme antes de enviar. La clave del mensaje es el id de la orden.

**`service/PagoService.java`**

```java
package pe.edu.upeu.pagatu.pago.service;

import java.time.Instant;
import java.time.LocalDateTime;
import java.util.List;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.pagatu.pago.dto.PagoResponse;
import pe.edu.upeu.pagatu.pago.entity.EstadoPago;
import pe.edu.upeu.pagatu.pago.entity.Pago;
import pe.edu.upeu.pagatu.pago.event.OrdenCreadaEvento;
import pe.edu.upeu.pagatu.pago.event.PagoEvento;
import pe.edu.upeu.pagatu.pago.mapper.PagoMapper;
import pe.edu.upeu.pagatu.pago.messaging.PagoEventosProducer;
import pe.edu.upeu.pagatu.pago.repository.PagoRepository;

@Slf4j
@Service
@RequiredArgsConstructor
public class PagoService {

    private final PagoRepository pagoRepository;
    private final PagoMapper pagoMapper;
    private final PagoEventosProducer producer;

    @Transactional
    public void procesar(OrdenCreadaEvento orden) {
        Pago pago = pagoRepository.save(Pago.builder()
                .ordenId(orden.getOrdenId())
                .idCliente(orden.getIdCliente())
                .monto(orden.getTotal())
                .metodoPago(orden.getMetodoPago())
                .estado(EstadoPago.VALIDADO)
                .fechaPago(LocalDateTime.now())
                .build());

        producer.publicarTrasCommit(PagoEvento.builder()
                .tipoEvento("pago.validado")
                .ordenId(pago.getOrdenId())
                .monto(pago.getMonto())
                .estado(pago.getEstado().name())
                .origen("pagatu-pago-ms")
                .timestamp(Instant.now().toEpochMilli())
                .build());

        log.info("Pago registrado para la orden {}", pago.getOrdenId());
    }

    @Transactional(readOnly = true)
    public List<PagoResponse> listar() {
        return pagoRepository.findAll().stream()
                .map(pagoMapper::toResponse)
                .toList();
    }
}
```

**`messaging/OrdenEventosConsumer.java`**

```java
package pe.edu.upeu.pagatu.pago.messaging;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;
import pe.edu.upeu.pagatu.pago.event.OrdenCreadaEvento;
import pe.edu.upeu.pagatu.pago.service.PagoService;

@Slf4j
@Component
@RequiredArgsConstructor
public class OrdenEventosConsumer {

    private final PagoService pagoService;

    @KafkaListener(topics = "${app.kafka.topic.ordenes}")
    public void alRecibirOrden(OrdenCreadaEvento evento) {
        if (!"orden.creada".equals(evento.getTipoEvento())) {
            log.warn("Evento ignorado: {}", evento.getTipoEvento());
            return;
        }
        log.info("Recibido {} de la orden {}", evento.getTipoEvento(), evento.getOrdenId());
        pagoService.procesar(evento);
    }
}
```

**`controller/PagoController.java`**

```java
package pe.edu.upeu.pagatu.pago.controller;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import pe.edu.upeu.pagatu.pago.dto.PagoResponse;
import pe.edu.upeu.pagatu.pago.service.PagoService;

@RestController
@RequestMapping("/api/v1/pagos")
@RequiredArgsConstructor
public class PagoController {

    private final PagoService pagoService;

    @GetMapping
    public List<PagoResponse> listar() {
        return pagoService.listar();
    }
}
```

**Gateway** (`config-repo/pagatu-gateway-dev.yml` y `-prod.yml`, agrega la ruta):

```yaml
            - id: pagatu-pago-pagos
              uri: lb://pagatu-pago-ms
              predicates:
                - Path=/api/v1/pagos/**
```

En `SecurityConfig` del Gateway, antes de `.anyRequest()`:

```java
                        .requestMatchers("/api/v1/pagos/**").hasRole("ADMIN")
```

Levanta `pagatu-pago-ms` y reinicia el Gateway.

**Producto del paso:** `PAGATU-PAGO-MS` en Eureka y, en Kafka UI, los topics `orden-eventos` y `pago-eventos` con 3 particiones cada uno y el grupo `pagatu-pago-ms` conectado.

**Error frecuente:** el consumidor registra `Failed to deserialize` o `class not in the trusted packages`. El paquete de `spring.json.trusted.packages` o la clase de `default.type` no coinciden con el package de tu evento.

### 3.6 Publicar `orden.creada` desde `pagatu-orden-ms`

**`pom.xml`** (agrega):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-kafka</artifactId>
</dependency>
```

**`config-repo/pagatu-orden-ms-dev.yml`** (agrega bajo `spring:` y al final):

```yaml
  kafka:
    bootstrap-servers: localhost:19092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      properties:
        spring.json.add.type.headers: false
    consumer:
      group-id: pagatu-orden-ms
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.value.default.type: pe.edu.upeu.pagatu.orden.event.PagoEvento
        spring.json.trusted.packages: pe.edu.upeu.pagatu.orden.event
        spring.json.use.type.headers: false
```

```yaml
app:
  kafka:
    topic:
      ordenes: orden-eventos
      pagos: pago-eventos
```

En `pagatu-orden-ms` crea, con el mismo contenido que en pagos y cambiando `pago` por `orden` en el package:

- `event/OrdenCreadaEvento.java` y `event/PagoEvento.java`.
- `config/KafkaTopicsConfig.java`.
- `messaging/OrdenEventosProducer.java`: igual que `PagoEventosProducer`, con `KafkaTemplate<String, OrdenCreadaEvento>`, el topic `${app.kafka.topic.ordenes}` y el parámetro `OrdenCreadaEvento evento`.

**`service/OrdenService.java`** (cambia)

Agrega el campo `private final OrdenEventosProducer producer;` (con su `import`, y los de `OrdenCreadaEvento` y `java.time.Instant`). En `crear`, reemplaza la última línea `return ordenMapper.toResponse(ordenRepository.save(orden));` por:

```java
        Orden guardada = ordenRepository.save(orden);
        if (guardada.getEstado() == EstadoOrden.PENDIENTE_PAGO) {
            producer.publicarTrasCommit(OrdenCreadaEvento.builder()
                    .tipoEvento("orden.creada")
                    .ordenId(guardada.getId())
                    .idCliente(guardada.getIdCliente())
                    .total(guardada.getTotal())
                    .metodoPago(guardada.getMetodoPago())
                    .origen("pagatu-orden-ms")
                    .timestamp(Instant.now().toEpochMilli())
                    .build());
        }
        return ordenMapper.toResponse(guardada);
```

Solo se publica si la orden tiene sus precios confirmados: una orden en `CARRITO` no tiene un total que cobrar.

**Producto del paso:** al crear una orden, Kafka UI muestra en `orden-eventos` un mensaje con clave igual al id de la orden y el JSON del contrato; en `pago-eventos` aparece el `pago.validado` que publicó pagos.

### 3.7 Consumir `pago.validado` y probar de punta a punta

**`service/OrdenService.java`** (agrega):

```java
    @Transactional
    public void marcarPagada(Long ordenId) {
        Orden orden = ordenRepository.findById(ordenId).orElse(null);
        if (orden == null || orden.getEstado() != EstadoOrden.PENDIENTE_PAGO) {
            log.warn("Orden {} ignorada: no existe o no esta pendiente de pago", ordenId);
            return;
        }
        orden.setEstado(EstadoOrden.PAGADA);
        log.info("Orden {} marcada como PAGADA", ordenId);
    }
```

Agrega `@Slf4j` (de `lombok.extern.slf4j`) sobre la clase. Dentro de una transacción, basta cambiar el estado: JPA guarda el cambio al confirmar.

**`messaging/PagoEventosConsumer.java`**

```java
package pe.edu.upeu.pagatu.orden.messaging;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;
import pe.edu.upeu.pagatu.orden.event.PagoEvento;
import pe.edu.upeu.pagatu.orden.service.OrdenService;

@Slf4j
@Component
@RequiredArgsConstructor
public class PagoEventosConsumer {

    private final OrdenService ordenService;

    @KafkaListener(topics = "${app.kafka.topic.pagos}")
    public void alRecibirPago(PagoEvento evento) {
        if (!"pago.validado".equals(evento.getTipoEvento())) {
            log.warn("Evento ignorado: {}", evento.getTipoEvento());
            return;
        }
        log.info("Recibido {} de la orden {}", evento.getTipoEvento(), evento.getOrdenId());
        ordenService.marcarPagada(evento.getOrdenId());
    }
}
```

Reinicia `pagatu-orden-ms` y prueba:

```powershell
$orden = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body $body -Headers $h1
$orden.estado
Start-Sleep -Seconds 2
(Invoke-RestMethod -Uri "$gw/ordenes/$($orden.id)" -Headers $h1).estado
$tokenAdmin = Get-Token "admin1" "admin123"
Invoke-RestMethod -Uri "$gw/pagos" -Headers @{ Authorization = "Bearer $tokenAdmin" } | Format-Table ordenId, monto, estado
```

**Producto del paso:** la respuesta de crear dice `PENDIENTE_PAGO`; dos segundos después la misma orden está en `PAGADA`, y el administrador ve su pago `VALIDADO` con el mismo monto. Las terminales de ambos servicios registran el evento publicado y el recibido.

### 3.8 Probar el desacople

Detén `pagatu-pago-ms` y crea dos órdenes.

1. Las órdenes se crean con `201` y quedan en `PENDIENTE_PAGO`: la orden no depende de que pagos esté vivo.
2. En Kafka UI, el grupo `pagatu-pago-ms` muestra un *lag* (mensajes pendientes) de 2 en `orden-eventos`.
3. Levanta `pagatu-pago-ms`: procesa los dos eventos pendientes, el *lag* vuelve a 0 y las dos órdenes pasan a `PAGADA`.

**Producto del paso:** capturas del *lag* con pagos detenido y de las órdenes pagadas al volver.

**Reto para quien termina antes** (no está resuelto en la guía): levanta una segunda instancia de `pagatu-pago-ms` en el puerto 8087 y crea varias órdenes. Revisa en Kafka UI cómo se reparten las tres particiones entre las dos instancias del grupo.

### 3.9 Documentar y subir el avance

Crea `kafka/README.md` (cómo levantar Kafka y Kafka UI) y `services/pagatu-pago-ms/README.md`. En el `README.md` de la raíz agrega la Tabla 4 como contrato de los eventos.

```powershell
git add .
git commit -m "S8: eventos entre orden y pago con Kafka"
git tag s08
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `kafka/`, `pagatu-pago-ms`, el flujo de eventos y la etiqueta `s08`.

**Evidencia de aprendizaje:** Kafka probado por consola, orden que pasa sola de `PENDIENTE_PAGO` a `PAGADA`, eventos con su clave y su contrato en Kafka UI, pago visible solo para `ADMIN`, *lag* acumulado y recuperado con pagos detenido, y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Integra **un evento de negocio adicional** en el proyecto de tu equipo.

1. Elige un hecho de tu dominio que otro servicio deba conocer sin que el primero lo espere, y escribe su contrato (nombre en pasado, topic, campos, productor y consumidor).
2. Publícalo después de confirmar la transacción, con una clave que mantenga el orden de una misma entidad.
3. Consúmelo en otro servicio y haz que reaccione con un cambio verificable en su base de datos.
4. Demuestra la publicación y el consumo en Kafka UI, y el *lag* con el consumidor detenido.

### 4.2 Propósito

Demostrar que puedes comunicar dos servicios propios por eventos, sin que uno dependa de la disponibilidad del otro.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S08_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué tu evento es asíncrono y no una llamada que espera respuesta? ¿Qué ve el usuario mientras el consumidor todavía no lo procesa?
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
- El contrato del evento propio está documentado: nombre en pasado, topic, campos, productor y consumidor.
- El evento se publica después de confirmar la transacción y con una clave definida.
- El consumidor produce un cambio verificable en su propia base de datos.
- Hay evidencia en Kafka UI del mensaje y del *lag* con el consumidor detenido y recuperado.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre una llamada síncrona y un evento en tu sistema?
2. ¿Por qué el evento se publica después de confirmar la transacción?
3. ¿Para qué sirve la clave del mensaje?
4. ¿Qué pasa con los eventos si el consumidor está detenido?
5. ¿Por qué cada servicio tiene su propia clase del evento?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Publicación de eventos de negocio* | 25 | Evento propio publicado tras confirmar, con clave y contrato documentado. | Evento publicado sin clave o sin contrato. | Mensaje de texto sin contrato de negocio. | No publica eventos. | |
| 2. Consumo y reacción del servicio* | 25 | El consumidor cambia su propio estado de forma verificable. | Consume y registra sin cambio de estado. | Consume con errores de deserialización. | No consume. | |
| 3. Desacople demostrado* | 25 | *Lag* acumulado con el consumidor detenido y recuperado al volver. | Solo una de las dos situaciones. | Desacople afirmado sin evidencia. | Sin evidencia. | |
| 4. Comprensión de la mensajería asíncrona* | 25 | Explica topic, partición, clave, grupo y consistencia eventual con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** la orden anuncia que fue creada y sigue; pagos reacciona cuando puede y anuncia que validó el pago; la orden pasa a `PAGADA` sin que ningún servicio llame al otro.

**Dinámica participativa:** el docente detiene un consumidor y el grupo predice qué mostrará Kafka UI y en qué estado quedarán las órdenes.

**Metacognición:** ¿qué te costó más aceptar: que el resultado no sea inmediato o que los servicios no se conozcan entre sí?

**Proyección:** hoy todo pago se valida. En la siguiente sesión un pago podrá rechazarse, y el sistema tendrá que deshacer lo que ya hizo sin una transacción que abarque a todos los servicios.

## Bibliografía

- Apache Software Foundation. (s. f.). *Apache Kafka documentation*. https://kafka.apache.org/documentation/
- SACAViX. (2026). *Catálogo de patrones*. SACAViX System Design. https://systemdesign.sacavix.com/patterns
- Spring. (s. f.). *Spring for Apache Kafka reference*. https://docs.spring.io/spring-kafka/reference/
