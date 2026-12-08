# S9 - Consistencia distribuida en procesos de negocio

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando un proceso de negocio cruza varios servicios, cada uno confirma su parte en su propia base de datos y no existe una transacción que los abarque a todos. Si un paso falla después de que otros ya se confirmaron, no se puede "deshacer todo" con un rollback: hay que reaccionar con acciones de negocio que dejen el sistema coherente. Además, los mensajes pueden llegar repetidos, y procesarlos dos veces no puede cobrar dos veces. En esta sesión el proceso de compra tolera pagos rechazados y eventos duplicados.

### 1.2 Índice

1. Entrega al menos una vez e idempotencia.
2. Saga coreografiada y transacciones locales.
3. Compensación de pasos confirmados.
4. Estados y transiciones del proceso de negocio.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y verificar** un proceso distribuido con consistencia eventual, compensación e idempotencia.

### 1.4 Producto de sesión

`pagatu-pago-ms` como consumidor idempotente de `orden.creada` (un solo pago por orden aunque el evento llegue repetido) y con rechazo simulado de pagos que publica `pago.fallido`; `pagatu-orden-ms` que compensa la orden a `CANCELADA` de forma idempotente; y la máquina de estados de la orden documentada.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el recorrido de una orden hasta `PAGADA` (S8) y cómo se publica un evento por consola. | Guía S8 y esta guía. |
| Clase presencial | El docente provoca un evento duplicado y un pago rechazado; cada estudiante agrega la idempotencia y la compensación, y repite las fallas hasta que el sistema queda coherente. | Pasos 3.1 a 3.7 de esta guía (3.8 es opcional). |
| Evaluación formativa | Revisión de un duplicado ignorado, una orden compensada y la máquina de estados. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el cobro que llegó dos veces

En la tienda en línea (caso hipotético), el servicio de pagos se reinicia justo después de cobrar un pedido, antes de registrar que ya leyó el mensaje. Al volver, el broker le entrega el mismo mensaje y el cliente recibe dos cargos en su tarjeta. Esa misma semana, un pago rechazado por el banco deja el pedido "pendiente" para siempre: el producto sigue apartado y nadie avisa al cliente que su compra no se completó.

**Activación de conocimientos previos**

En S8 detuviste `pagatu-pago-ms` y, al volver, procesó los eventos pendientes. ¿Qué pasaría si se detuviera justo después de guardar un pago y antes de avisar que ya leyó ese evento?

**Comprensión**

Si el pago de una orden se rechaza cuando la orden ya está guardada, ¿qué debería hacer el sistema con esa orden, sabiendo que no puede borrar lo que otro servicio ya confirmó?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: proceso de compra con compensación e idempotencia.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Saga de compra con dos finales**

```mermaid
flowchart TB
    OR1["pagatu-orden-ms<br/>guarda orden PENDIENTE_PAGO"] -->|orden.creada| PA["pagatu-pago-ms<br/>¿ya existe pago de esta orden?"]
    PA -->|"sí: ignora el duplicado"| X["sin efecto"]
    PA -->|"no: pago aceptado"| V["pago VALIDADO"]
    PA -->|"no: pago rechazado"| F["pago FALLIDO"]
    V -->|pago.validado| OK["pagatu-orden-ms<br/>orden PAGADA"]
    F -->|pago.fallido| CO["pagatu-orden-ms<br/>compensa: orden CANCELADA"]
```

Lectura del diagrama: cada servicio confirma su propio paso y avisa con un evento. Pagos revisa primero si esa orden ya tiene un pago, para no cobrar dos veces. Si el pago se rechaza, la orden no se borra: pasa a `CANCELADA`, un estado final que deja constancia de lo que ocurrió.

### 2.2 Entrega al menos una vez e idempotencia

Kafka garantiza **entrega al menos una vez**: un mensaje publicado llega, pero puede llegar más de una vez. Ocurre cuando el consumidor procesa un mensaje y se detiene antes de confirmar su offset; al volver, lo lee otra vez. No es un error del broker: es la garantía normal de la mensajería distribuida.

Una operación es **idempotente** cuando aplicarla una o varias veces deja el mismo resultado. Un **consumidor idempotente** revisa, antes de actuar, si el efecto de negocio ya existe. La revisión se hace contra el resultado (¿ya hay un pago de esta orden?), no contra "¿ya vi este mensaje?".

**Tabla 2. Qué garantiza Kafka y qué garantiza el consumidor**

| | Kafka | Consumidor |
|---|---|---|
| El mensaje llega | Sí, al menos una vez. | |
| Orden dentro de una partición | Sí. | |
| Sin duplicados | No. | Lo resuelve la idempotencia. |
| Un duplicado no produce un efecto doble | | Sí, si revisa el efecto antes de actuar. |

En `pagatu-pago-ms` hay dos capas: la consulta `findByOrdenId` descarta el duplicado normal, y la restricción `UNIQUE (orden_id)` de S8 impide un segundo pago incluso si dos instancias procesan el mismo mensaje al mismo tiempo.

### 2.3 Saga coreografiada y transacciones locales

Una transacción que abarque varias bases de datos (*two-phase commit*) obliga a bloquear a todos los participantes hasta que un coordinador decida. Entre servicios independientes eso acopla justo lo que se quería separar.

Una **Saga** parte el proceso en **transacciones locales**, una por servicio, cada una confirmada por su cuenta. Si un paso falla, se ejecutan **compensaciones** para los pasos ya confirmados. El sistema queda **eventualmente consistente**: durante un momento hay estados intermedios, como una orden `PENDIENTE_PAGO`.

**Tabla 3. Dos formas de coordinar una Saga**

| | Coreografiada | Orquestada |
|---|---|---|
| Quién decide el siguiente paso | Cada servicio reacciona a los eventos de los demás. | Un orquestador envía comandos a cada servicio. |
| Ventaja | Sin un componente central del que todos dependan. | El flujo completo está en un solo lugar. |
| Costo | El flujo queda repartido entre servicios. | El orquestador se acopla a todos. |
| En `pagatu` | Sí, desde S8. | No. |

*Nota.* Adaptado de *Pattern: Saga*, por C. Richardson, s. f., microservices.io (https://microservices.io/patterns/data/saga.html).

**Tabla 4. Pasos de la Saga de compra**

| Paso | Servicio | Si falla | Compensación |
|---|---|---|---|
| 1. Registrar la orden | `pagatu-orden-ms` | Responde error y no publica nada. | No hace falta: nada se confirmó. |
| 2. Validar el pago | `pagatu-pago-ms` | Registra el pago `FALLIDO` y publica `pago.fallido`. | |
| 3. Cerrar la orden | `pagatu-orden-ms` | | Al recibir `pago.fallido`: `PENDIENTE_PAGO` → `CANCELADA`. |

### 2.4 Compensación de pasos confirmados

Una **compensación** es una acción de negocio que contrarresta el efecto de un paso ya confirmado. No es un rollback: el paso existió y queda registrado. Por eso la orden rechazada no se borra; pasa a `CANCELADA`, un estado que dice para siempre que se registró y su pago fue rechazado.

Las compensaciones también reciben eventos que pueden repetirse, así que también deben ser idempotentes: `compensar` solo actúa si la orden todavía está `PENDIENTE_PAGO`.

Para probar el camino de compensación sin un banco real, el pago se rechaza de forma determinista cuando `metodoPago` es `TARJETA_RECHAZADA`. Un rechazo al azar haría imposible repetir la prueba.

Queda una brecha que esta sesión no cierra: si un servicio se cae después de guardar y antes de publicar su evento, el evento se pierde. Cerrarla exige el patrón **Outbox** (guardar el evento en la misma transacción local y publicarlo desde ahí), fuera del alcance del curso.

### 2.5 Estados y transiciones del proceso de negocio

Una **máquina de estados** define en qué estados puede estar una entidad y qué hechos la mueven de uno a otro. Documentarla hace explícita la Saga, que en la coreografía queda repartida entre servicios.

**Figura 3. Estados de una orden**

```mermaid
stateDiagram-v2
    [*] --> CARRITO: precios sin confirmar
    [*] --> PENDIENTE_PAGO: precios confirmados
    PENDIENTE_PAGO --> PAGADA: pago.validado
    PENDIENTE_PAGO --> CANCELADA: pago.fallido
    PAGADA --> [*]
    CANCELADA --> [*]
```

Cualquier evento que llegue a una orden que no está en `PENDIENTE_PAGO` se ignora y se registra: así un duplicado de `pago.validado` no "vuelve a pagar" y un `pago.fallido` tardío no cancela una orden ya pagada.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** idempotencia y compensación guiadas en la Saga de compra (Producto de la sesión en 1.4).

**Propósito de la actividad:** que el proceso de compra termine siempre en un estado coherente, aunque los mensajes se repitan o un paso falle.

**Orientaciones metodológicas:** primero se provoca cada problema y se observa; luego se corrige y se repite la misma prueba. Kafka UI y las terminales de pagos y órdenes quedan a la vista. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Provocar un evento duplicado.
- **3.3** Hacer idempotente a `pagatu-pago-ms`.
- **3.4** Rechazar pagos de forma simulada.
- **3.5** Compensar la orden en `pagatu-orden-ms`.
- **3.6** Probar los dos finales y la idempotencia de la compensación.
- **3.7** Documentar el proceso y subir el avance.
- **3.8** Reservar y devolver stock (opcional).

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S8, no desde su propio avance individual.

```powershell
git clone --branch s08 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta Keycloak, Kafka, `pagatu-config`, `pagatu-eureka`, los tres servicios y el Gateway. Carga `Get-Token` de S7.

```powershell
$gw = "http://localhost:18080/api/v1"
$h1 = @{ Authorization = "Bearer $(Get-Token 'cliente1' 'cliente123')" }
$hA = @{ Authorization = "Bearer $(Get-Token 'admin1' 'admin123')" }
$orden = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":1}]}' -Headers $h1
Start-Sleep -Seconds 2
(Invoke-RestMethod -Uri "$gw/ordenes/$($orden.id)" -Headers $h1).estado
```

**Producto del paso:** la orden termina en `PAGADA`. Anota su `id`: lo usarás en 3.2.

### 3.2 Provocar un evento duplicado

Publica a mano, con la misma clave, un `orden.creada` de la orden de 3.1 (cambia `5` por su `id`):

```powershell
docker exec -it pagatu-kafka-dev /opt/kafka/bin/kafka-console-producer.sh --topic orden-eventos --bootstrap-server kafka:9092 --property parse.key=true --property key.separator=:
```

Escribe una sola línea y sal con `Ctrl+C`:

```text
5:{"tipoEvento":"orden.creada","ordenId":5,"total":6.50,"metodoPago":"YAPE","origen":"consola","timestamp":0}
```

**Producto del paso:** la terminal de `pagatu-pago-ms` muestra una excepción por la restricción `uk_pagos_orden`, repetida varias veces porque el consumidor reintenta el mensaje antes de descartarlo. La restricción `UNIQUE` evitó el doble cobro, pero el servicio trata un duplicado normal como un error.

### 3.3 Hacer idempotente a `pagatu-pago-ms`

**`repository/PagoRepository.java`** (agrega dentro de la interfaz, con `import java.util.Optional;`):

```java
    Optional<Pago> findByOrdenId(Long ordenId);
```

**`service/PagoService.java`** (agrega al inicio de `procesar`):

```java
        if (pagoRepository.findByOrdenId(orden.getOrdenId()).isPresent()) {
            log.warn("Orden {} ignorada: su pago ya fue procesado (evento duplicado)", orden.getOrdenId());
            return;
        }
```

Repite la línea de 3.2.

**Producto del paso:** la terminal de pagos registra `evento duplicado` una sola vez, sin excepción, y la lista de pagos del administrador sigue con un solo pago para esa orden.

### 3.4 Rechazar pagos de forma simulada

**`entity/EstadoPago.java`**

```java
package pe.edu.upeu.pagatu.pago.entity;

public enum EstadoPago {
    VALIDADO,
    FALLIDO
}
```

**`service/PagoService.java`** (reemplaza `procesar`):

```java
    @Transactional
    public void procesar(OrdenCreadaEvento orden) {
        if (pagoRepository.findByOrdenId(orden.getOrdenId()).isPresent()) {
            log.warn("Orden {} ignorada: su pago ya fue procesado (evento duplicado)", orden.getOrdenId());
            return;
        }

        boolean rechazado = "TARJETA_RECHAZADA".equalsIgnoreCase(orden.getMetodoPago());
        Pago pago = pagoRepository.save(Pago.builder()
                .ordenId(orden.getOrdenId())
                .idCliente(orden.getIdCliente())
                .monto(orden.getTotal())
                .metodoPago(orden.getMetodoPago())
                .estado(rechazado ? EstadoPago.FALLIDO : EstadoPago.VALIDADO)
                .fechaPago(LocalDateTime.now())
                .build());

        producer.publicarTrasCommit(PagoEvento.builder()
                .tipoEvento(rechazado ? "pago.fallido" : "pago.validado")
                .ordenId(pago.getOrdenId())
                .monto(pago.getMonto())
                .estado(pago.getEstado().name())
                .origen("pagatu-pago-ms")
                .timestamp(Instant.now().toEpochMilli())
                .build());

        log.info("Pago {} registrado para la orden {}", pago.getEstado(), pago.getOrdenId());
    }
```

El pago rechazado también se guarda: el intento existió y queda registrado. La restricción `UNIQUE` sigue protegiendo el caso de dos instancias que procesan el mismo mensaje a la vez; ahí la segunda falla, Kafka reintenta y la consulta inicial la descarta.

**Producto del paso:** `pagatu-pago-ms` publica `pago.validado` o `pago.fallido` según el método de pago.

### 3.5 Compensar la orden en `pagatu-orden-ms`

**`service/OrdenService.java`** (agrega):

```java
    @Transactional
    public void compensar(Long ordenId) {
        Orden orden = ordenRepository.findById(ordenId).orElse(null);
        if (orden == null || orden.getEstado() != EstadoOrden.PENDIENTE_PAGO) {
            log.warn("Orden {} ignorada: no existe o ya no esta pendiente de pago", ordenId);
            return;
        }
        orden.setEstado(EstadoOrden.CANCELADA);
        log.info("Orden {} compensada: CANCELADA por pago rechazado", ordenId);
    }
```

**`messaging/PagoEventosConsumer.java`** (reemplaza el método):

```java
    @KafkaListener(topics = "${app.kafka.topic.pagos}")
    public void alRecibirPago(PagoEvento evento) {
        log.info("Recibido {} de la orden {}", evento.getTipoEvento(), evento.getOrdenId());
        switch (evento.getTipoEvento()) {
            case "pago.validado" -> ordenService.marcarPagada(evento.getOrdenId());
            case "pago.fallido" -> ordenService.compensar(evento.getOrdenId());
            default -> log.warn("Evento ignorado: {}", evento.getTipoEvento());
        }
    }
```

**Producto del paso:** `pagatu-orden-ms` reacciona a los dos resultados del pago.

### 3.6 Probar los dos finales y la idempotencia de la compensación

Reinicia pagos y órdenes.

```powershell
$ok = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":1}]}' -Headers $h1
$ko = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body '{"metodoPago":"TARJETA_RECHAZADA","detalles":[{"idProducto":1,"cantidad":1}]}' -Headers $h1
Start-Sleep -Seconds 2
(Invoke-RestMethod -Uri "$gw/ordenes/$($ok.id)" -Headers $h1).estado
(Invoke-RestMethod -Uri "$gw/ordenes/$($ko.id)" -Headers $h1).estado
Invoke-RestMethod -Uri "$gw/pagos" -Headers $hA | Format-Table ordenId, metodoPago, estado
```

Ahora repite a mano el `pago.fallido` de la orden rechazada (cambia `7` por su `id`):

```powershell
docker exec -it pagatu-kafka-dev /opt/kafka/bin/kafka-console-producer.sh --topic pago-eventos --bootstrap-server kafka:9092 --property parse.key=true --property key.separator=:
```

```text
7:{"tipoEvento":"pago.fallido","ordenId":7,"estado":"FALLIDO","origen":"consola","timestamp":0}
```

Por último, envía un `pago.fallido` para la orden que ya está `PAGADA`.

**Producto del paso:** una orden `PAGADA` y otra `CANCELADA`, con sus pagos `VALIDADO` y `FALLIDO`; el `pago.fallido` repetido se registra como ignorado y la orden sigue `CANCELADA`; el `pago.fallido` tardío no cancela la orden pagada.

**Error frecuente:** la orden rechazada queda en `PENDIENTE_PAGO`. `pagatu-orden-ms` no se reinició después de cambiar el consumidor, o el `switch` compara con un texto distinto al que publica pagos.

### 3.7 Documentar el proceso y subir el avance

En el `README.md` de la raíz agrega la Figura 3 (estados de la orden), la Tabla 4 (pasos y compensaciones) y la brecha conocida del Outbox. Agrega `pago.fallido` al contrato de eventos.

```powershell
git add .
git commit -m "S9: idempotencia y compensacion en la saga de compra"
git tag s09
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con la Saga documentada y la etiqueta `s09`.

### 3.8 Reservar y devolver stock (opcional)

No es necesario para lograr la sesión. Hace que la compensación deshaga un efecto en **otro** servicio: la orden reserva stock en el catálogo al crearse y lo devuelve si el pago se rechaza.

1. En `pagatu-catalogo-ms`: migración `V3__add_stock_productos.sql` con `ALTER TABLE productos ADD COLUMN stock INTEGER NOT NULL DEFAULT 100;`, el campo `stock` en `Producto` y en `ProductoResponse`, y dos rutas internas: `PATCH /api/v1/productos/{id}/descontar-stock?cantidad=` (responde `409` si no alcanza) y `PATCH /api/v1/productos/{id}/restaurar-stock?cantidad=`.
2. En el Gateway, bloquea esas rutas para el exterior con `.requestMatchers("/api/v1/productos/*/descontar-stock", "/api/v1/productos/*/restaurar-stock").denyAll()` como primera regla: solo los servicios las llaman, por Eureka.
3. En `pagatu-orden-ms`: dos métodos más en `ProductoClient` y en `ProductoConsultaService` (con el mismo Circuit Breaker); `crear` confirma el precio solo si además logra descontar el stock, y `compensar` lo restaura por cada detalle antes de cancelar.
4. Prueba: el stock baja al crear una orden y vuelve a su valor al rechazarse el pago.

Si la restauración falla (catálogo caído), la orden queda `CANCELADA` y el stock desincronizado: es una compensación que también puede fallar, y en un sistema real necesitaría reintentos o una cola de errores.

**Evidencia de aprendizaje:** duplicado de `orden.creada` ignorado sin doble pago, orden `PAGADA` y orden `CANCELADA` por pago rechazado, compensación repetida sin efecto, máquina de estados documentada y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Aplica consistencia eventual, compensación e idempotencia a **un proceso de negocio de tu proyecto** que cruce al menos dos servicios.

1. Dibuja la máquina de estados de la entidad principal del proceso y la tabla de pasos con su compensación.
2. Haz idempotente al consumidor de cada evento, revisando el efecto de negocio antes de actuar.
3. Simula de forma determinista el fallo de un paso y compensa los pasos ya confirmados.
4. Demuestra el final exitoso, el compensado, un duplicado ignorado y una compensación repetida sin efecto.

### 4.2 Propósito

Demostrar que un proceso propio que cruza servicios termina siempre en un estado coherente, aunque falle un paso o se repitan los mensajes.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S09_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué estado intermedio de tu proceso puede ver un usuario, y qué hace el sistema para que no se quede ahí para siempre?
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
- La máquina de estados y la tabla de pasos con compensación del proceso propio están documentadas.
- Cada consumidor del proceso revisa el efecto de negocio antes de actuar.
- Hay evidencia del final exitoso y del compensado.
- Hay evidencia de un duplicado ignorado y de una compensación repetida sin efecto.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué Kafka puede entregar el mismo mensaje dos veces?
2. ¿Qué revisa tu consumidor para ser idempotente y por qué no basta con recordar mensajes vistos?
3. ¿Qué diferencia hay entre una compensación y un rollback?
4. ¿Por qué la compensación también debe ser idempotente?
5. ¿Qué brecha deja abierta tu proceso y qué patrón la cerraría?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Consistencia eventual del proceso* | 25 | Máquina de estados y pasos documentados, coherentes con el código. | Documentados con diferencias menores. | Solo uno de los dos. | Sin documentación del proceso. | |
| 2. Compensación* | 25 | Fallo simulado de forma determinista y compensación verificada. | Compensación sin fallo reproducible. | Compensación parcial. | No compensa. | |
| 3. Idempotencia* | 25 | Duplicado ignorado y compensación repetida sin efecto, demostrados. | Solo uno de los dos. | Idempotencia afirmada sin evidencia. | Sin idempotencia. | |
| 4. Comprensión de la consistencia distribuida* | 25 | Explica entrega al menos una vez, Saga, compensación y brechas con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** cada servicio confirma su paso y avisa; los duplicados se reconocen por su efecto y los pagos rechazados se compensan dejando la orden `CANCELADA`, sin transacciones que abarquen a todos.

**Dinámica participativa:** el docente propone eventos fuera de orden o repetidos y el grupo predice el estado final de la orden con la Figura 3.

**Metacognición:** ¿qué te costó más: aceptar los duplicados como normales o diseñar la compensación?

**Proyección:** el proceso ya cruza tres servicios y dos topics. En la siguiente sesión reunirás registros, salud y métricas de todo el sistema en un solo lugar para diagnosticarlo.

## Bibliografía

- Garcia-Molina, H., & Salem, K. (1987). Sagas. *ACM SIGMOD Record, 16*(3), 249-259. https://doi.org/10.1145/38714.38742
- Richardson, C. (s. f.). *Pattern: Saga*. microservices.io. https://microservices.io/patterns/data/saga.html
- Richardson, C. (s. f.). *Pattern: Idempotent Consumer*. microservices.io. https://microservices.io/patterns/communication-style/idempotent-consumer.html
- Spring. (s. f.). *Spring for Apache Kafka reference*. https://docs.spring.io/spring-kafka/reference/
