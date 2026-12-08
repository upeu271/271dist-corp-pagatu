# S10 - Observabilidad y diagnóstico de sistemas distribuidos

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

En un sistema distribuido, una sola compra deja rastros en varios procesos, varias terminales y varios archivos. Cuando algo falla, revisar cada uno a mano es lento y casi siempre se llega tarde. Hace falta ver el sistema completo desde afuera: qué componentes están vivos, cuánto trabajo reciben, cuántos errores producen y qué dijo cada uno sobre una misma petición. En esta sesión reúnes la salud, las métricas y los registros de todos los servicios en un solo tablero y lo usas para diagnosticar una falla.

### 1.2 Índice

1. Observabilidad: salud, métricas y registros.
2. Salud de vida y de disponibilidad.
3. Métricas recolectadas por descubrimiento.
4. Registros centralizados y correlación.
5. Paneles de diagnóstico.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Incorporar y utilizar** la salud, las métricas, los registros y los paneles de un sistema distribuido para diagnosticar fallas.

### 1.4 Producto de sesión

`obs/compose-dev.yml` con `Prometheus` (descubre los servicios por Eureka), `Loki`, `Promtail` y `Grafana` con sus fuentes de datos provisionadas; `pagatu-catalogo-ms`, `pagatu-orden-ms`, `pagatu-pago-ms` y `pagatu-gateway` exponiendo `/actuator/prometheus`; salud separada en `liveness` y `readiness`; y el tablero `pagatu - diagnóstico` versionado en el repositorio, usado para diagnosticar una falla simulada.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el identificador de traza de S1, su propagación en S4 y S6, y el recorrido de una orden por eventos (S8, S9). | Guías S1, S6 y S8, y esta guía. |
| Clase presencial | El docente levanta la pila de observabilidad y arma el primer panel; cada estudiante completa el tablero, provoca una falla y la diagnostica usando solo el tablero. | Pasos 3.1 a 3.8 de esta guía. |
| Evaluación formativa | Revisión del tablero con datos reales y del diagnóstico de la falla. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: los clientes avisaron antes que el monitoreo

En la tienda en línea (caso hipotético), el servicio de pagos lleva dos horas detenido. Ningún panel lo muestra: el único monitoreo revisa si la página principal carga, y carga. Los pedidos se registran, pero ninguno se cobra. El equipo se entera por los reclamos en redes sociales y pasa otra hora abriendo archivos de registro en cuatro servidores distintos para entender qué pasó con un pedido concreto.

**Activación de conocimientos previos**

En S8 detuviste `pagatu-pago-ms` y lo notaste por el *lag* en Kafka UI. ¿Qué habrías visto si no estuvieras mirando esa pantalla en ese momento?

**Comprensión**

¿Qué tendría que mostrar un solo tablero para saber en segundos qué servicio dejó de funcionar y qué le pasó a un pedido concreto?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: salud, métricas, registros y tablero de todo el sistema.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Observabilidad del sistema en desarrollo**

```mermaid
flowchart TB
    EU["pagatu-eureka"]
    SVC["catalogo, orden, pago, gateway<br/>/actuator/prometheus<br/>logs/*.log"]
    PR["Prometheus<br/>19090"]
    PT["Promtail"]
    LO["Loki<br/>13100"]
    GR["Grafana<br/>13000"]
    PR -->|"1. ¿qué instancias hay?"| EU
    PR -->|"2. lee métricas cada 15 s"| SVC
    PT -->|"lee los archivos de registro"| SVC
    PT -->|envía líneas| LO
    GR -->|consulta| PR
    GR -->|consulta| LO
```

Lectura del diagrama: Prometheus pregunta a Eureka qué instancias existen y lee sus métricas; ninguna instancia se configura a mano. Promtail lee los archivos de registro y los envía a Loki. Grafana muestra las dos fuentes en un mismo tablero.

### 2.2 Observabilidad: salud, métricas y registros

Un sistema es **observable** cuando su estado interno se puede deducir desde afuera, a partir de lo que emite. Se apoya en señales complementarias:

**Tabla 2. Señales de observabilidad**

| Señal | Pregunta que responde | En `pagatu` |
|---|---|---|
| Salud | ¿El componente está vivo y puede atender? | `/actuator/health`, `liveness` y `readiness`. |
| Métricas | ¿Cuánto trabajo recibe y cuántos errores produce, en el tiempo? | Micrometer y Prometheus. |
| Registros | ¿Qué hizo exactamente con una petición concreta? | `logback`, Promtail y Loki. |
| Trazas | ¿Por qué servicios pasó una petición y cuánto tardó en cada uno? | Aproximadas con `X-Trace-ID` en los registros. |

*Nota.* Adaptado de *Catálogo de patrones*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

Las métricas dicen **que** algo está mal; los registros dicen **por qué**.

### 2.3 Salud de vida y de disponibilidad

`/actuator/health` responde `UP` o `DOWN`, sin decir qué hacer. Separarlo en dos grupos permite reaccionar bien:

**Tabla 3. Liveness y readiness**

| | `liveness` | `readiness` |
|---|---|---|
| Pregunta | ¿El proceso sigue vivo o hay que reiniciarlo? | ¿Puede atender tráfico ahora? |
| Qué revisa | El estado interno de la aplicación. | Además, sus dependencias, como la base de datos. |
| Si falla | Se reinicia el proceso. | Se le deja de enviar tráfico, sin reiniciarlo. |

Si la base de datos de pagos se cae, reiniciar el servicio no arregla nada: el proceso está vivo y lo correcto es sacarlo del tráfico hasta que su base vuelva.

### 2.4 Métricas recolectadas por descubrimiento

**Micrometer** registra métricas dentro de cada servicio y las expone en `/actuator/prometheus`. **Prometheus** las recolecta cada cierto tiempo (*scrape*) y las guarda como series de tiempo. Con `eureka_sd_configs`, Prometheus pregunta a Eureka qué instancias existen: una instancia nueva empieza a medirse sola y una detenida deja de aparecer.

**Tabla 4. Métricas útiles para diagnosticar**

| Métrica | Qué mide |
|---|---|
| `up` | Si la última lectura de Prometheus a esa instancia tuvo éxito. La genera Prometheus, no el servicio. |
| `http_server_requests_seconds_count` | Peticiones HTTP recibidas, por `uri` y `status`. |
| `http_server_requests_seconds_sum` | Tiempo total de esas peticiones; dividido entre el conteo da la latencia promedio. |
| `resilience4j_circuitbreaker_state` | Estado del circuito `catalogo` de S6. |

### 2.5 Registros centralizados y correlación

Cada servicio escribe su archivo `logs/<servicio>.log` con el patrón de S1, que incluye el `traceId`. **Promtail** lee esos archivos y los envía a **Loki**, que los guarda etiquetados por `application`. Con **LogQL** se busca en todos los servicios a la vez.

La correlación funciona por HTTP: el Gateway reenvía `X-Trace-ID` (S4) y Feign lo propaga de órdenes a catálogo (S6). En los eventos de Kafka la petición HTTP ya terminó y el consumidor corre en otro hilo, así que ahí se correlaciona por el dato de negocio: el `ordenId` que cada servicio escribe en sus registros.

### 2.6 Paneles de diagnóstico

Un **tablero de diagnóstico** combina pocas vistas que, juntas, cuentan la historia completa:

**Tabla 5. Paneles del tablero**

| Panel | Fuente | Consulta | Responde |
|---|---|---|---|
| Instancias vivas | Prometheus | `up{job="pagatu-microservicios"}` | ¿Qué está arriba ahora? |
| Peticiones por servicio | Prometheus | `sum by (application) (rate(http_server_requests_seconds_count[1m]))` | ¿Cuánto trabajo recibe cada uno? |
| Errores 5xx por servicio | Prometheus | `sum by (application) (rate(http_server_requests_seconds_count{status=~"5.."}[1m]))` | ¿Quién está fallando? |
| Registros | Loki | `{application=~"pagatu-.*"}` | ¿Qué dijo cada servicio? |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de la observabilidad del sistema y diagnóstico de una falla (Producto de la sesión en 1.4).

**Propósito de la actividad:** poder responder qué está fallando y por qué sin abrir una terminal por servicio.

**Orientaciones metodológicas:** cada panel se arma con una consulta probada antes en la pantalla de exploración. La falla del final se diagnostica solo con el tablero. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Separar la salud en liveness y readiness.
- **3.3** Exponer métricas para Prometheus.
- **3.4** Levantar la pila de observabilidad.
- **3.5** Comprobar el descubrimiento de métricas.
- **3.6** Seguir una petición en los registros.
- **3.7** Armar el tablero y versionarlo.
- **3.8** Diagnosticar una falla con el tablero.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S9, no desde su propio avance individual.

```powershell
git clone --branch s09 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta Keycloak, Kafka, `pagatu-config`, `pagatu-eureka`, los tres servicios y el Gateway, y crea una orden como en S9.

**Producto del paso:** la orden llega a `PAGADA`.

### 3.2 Separar la salud en liveness y readiness

En `config-repo`, en `pagatu-catalogo-ms-dev.yml`, `pagatu-orden-ms-dev.yml` y `pagatu-pago-ms-dev.yml`, reemplaza el bloque `management` por:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState, db
```

En `pagatu-orden-ms-dev.yml` conserva `circuitbreakers` en `include`. En `pagatu-gateway-dev.yml` solo agrega `prometheus` a `include`.

Reinicia los servicios y prueba la base de datos de pagos detenida:

```powershell
Invoke-RestMethod -Uri "http://localhost:8086/actuator/health/readiness"
docker stop pagatu-postgres-pago-dev
curl.exe -s http://localhost:8086/actuator/health/liveness
curl.exe -s http://localhost:8086/actuator/health/readiness
docker start pagatu-postgres-pago-dev
```

**Producto del paso:** con la base detenida, `liveness` sigue `UP` y `readiness` pasa a `DOWN` (respuesta `503`); al levantarla, `readiness` vuelve a `UP`.

### 3.3 Exponer métricas para Prometheus

En el `pom.xml` de `pagatu-catalogo-ms`, `pagatu-orden-ms`, `pagatu-pago-ms` y `pagatu-gateway`, agrega:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>
```

Reinicia los cuatro y comprueba uno:

```powershell
(Invoke-WebRequest -Uri "http://localhost:8082/actuator/prometheus").Content -split "`n" | Select-String "http_server_requests_seconds_count" | Select-Object -First 3
```

**Producto del paso:** cada servicio responde en `/actuator/prometheus` con líneas de texto como `http_server_requests_seconds_count{...uri="/api/v1/ordenes"...}`.

### 3.4 Levantar la pila de observabilidad

**`obs/prometheus/prometheus-dev.yml`**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "pagatu-microservicios"
    eureka_sd_configs:
      - server: "http://host.docker.internal:18761/eureka"
    metrics_path: "/actuator/prometheus"
    relabel_configs:
      - source_labels: [__meta_eureka_app_name]
        target_label: application
      - source_labels: [__address__]
        regex: "localhost:(.+)"
        target_label: __address__
        replacement: "host.docker.internal:$1"
```

Prometheus corre en un contenedor, y los servicios se registran en Eureka como `localhost`. La última regla reescribe esa dirección a `host.docker.internal`, que desde el contenedor apunta a tu equipo.

**`obs/promtail/promtail-config-dev.yml`**

```yaml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://pagatu-loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: pagatu-catalogo-ms
    static_configs:
      - targets: [localhost]
        labels:
          application: pagatu-catalogo-ms
          __path__: /var/log/pagatu-catalogo-ms/*.log
  - job_name: pagatu-orden-ms
    static_configs:
      - targets: [localhost]
        labels:
          application: pagatu-orden-ms
          __path__: /var/log/pagatu-orden-ms/*.log
  - job_name: pagatu-pago-ms
    static_configs:
      - targets: [localhost]
        labels:
          application: pagatu-pago-ms
          __path__: /var/log/pagatu-pago-ms/*.log
```

**`obs/grafana/provisioning/datasources/datasources-dev.yml`**

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://pagatu-prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://pagatu-loki:3100
```

**`obs/compose-dev.yml`**

```yaml
name: pagatu-obs-dev

services:
  pagatu-prometheus:
    image: prom/prometheus:v3.14.0
    container_name: pagatu-prometheus-dev
    restart: unless-stopped
    ports:
      - "19090:9090"
    volumes:
      - ./prometheus/prometheus-dev.yml:/etc/prometheus/prometheus.yml:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"

  pagatu-loki:
    image: grafana/loki:3.7.6
    container_name: pagatu-loki-dev
    restart: unless-stopped
    ports:
      - "13100:3100"

  pagatu-promtail:
    image: grafana/promtail:3.6.8
    container_name: pagatu-promtail-dev
    restart: unless-stopped
    volumes:
      - ./promtail/promtail-config-dev.yml:/etc/promtail/config.yml:ro
      - ../services/pagatu-catalogo-ms/logs:/var/log/pagatu-catalogo-ms:ro
      - ../services/pagatu-orden-ms/logs:/var/log/pagatu-orden-ms:ro
      - ../services/pagatu-pago-ms/logs:/var/log/pagatu-pago-ms:ro
    command: -config.file=/etc/promtail/config.yml
    depends_on:
      - pagatu-loki

  pagatu-grafana:
    image: grafana/grafana:11.4.0
    container_name: pagatu-grafana-dev
    restart: unless-stopped
    ports:
      - "13000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on:
      - pagatu-prometheus
      - pagatu-loki
```

Promtail lee los archivos de registro montando las carpetas `logs` de cada servicio. Las fuentes de datos de Grafana se crean solas desde la carpeta `provisioning`.

```powershell
cd obs
docker compose -f compose-dev.yml up -d
```

**Producto del paso:** Prometheus en `19090`, Loki en `13100` y Grafana en `13000` (`admin`/`admin`) con las fuentes `Prometheus` y `Loki` ya creadas.

### 3.5 Comprobar el descubrimiento de métricas

Abre `http://localhost:19090/targets`.

**Producto del paso:** el job `pagatu-microservicios` lista una fila por instancia registrada en Eureka (catálogo, orden, pago y Gateway) con estado `UP`, sin haber escrito ninguna dirección.

Levanta una segunda instancia del catálogo en el puerto 8081 y recarga la página: aparece sola en menos de un minuto.

**Error frecuente:** las instancias aparecen con estado `DOWN` y `connection refused`. Falta la regla que reescribe `localhost`, o falta `extra_hosts` en el servicio de Prometheus.

**Error frecuente:** el Gateway aparece `DOWN` con `401`. Su `SecurityConfig` no permite `/actuator/**`: revisa que esa regla esté antes de `.anyRequest()`.

### 3.6 Seguir una petición en los registros

```powershell
$gw = "http://localhost:18080/api/v1"
$h1 = @{ Authorization = "Bearer $(Get-Token 'cliente1' 'cliente123')"; "X-Trace-ID" = "diag-s10" }
$orden = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":1}]}' -Headers $h1
$orden.id
```

En Grafana, **Explore** → fuente **Loki** → pestaña **Code**:

```text
{application=~"pagatu-.*"} |= "diag-s10"
```

Luego busca el recorrido asíncrono de la misma orden (cambia `12` por su `id`; `(?i)` ignora mayúsculas y minúsculas):

```text
{application=~"pagatu-.*"} |~ "(?i)orden 12"
```

**Producto del paso:** la traza `diag-s10` aparece en las líneas de órdenes y de catálogo de la misma petición; la búsqueda por la orden muestra, en orden de tiempo, el pago registrado y la orden marcada como `PAGADA`, en dos servicios distintos.

**Error frecuente:** Loki no muestra nada de un servicio. Promtail no ve su archivo: la carpeta `logs` no existe todavía (el servicio no arrancó desde que se agregó `logback-spring.xml`) o falta su volumen en `compose-dev.yml`.

### 3.7 Armar el tablero y versionarlo

En Grafana: **Dashboards** → **New dashboard** → **Add visualization**. Crea los cuatro paneles de la Tabla 5, uno por uno; el de registros usa la fuente **Loki** y la visualización **Logs**. Guarda el tablero como `pagatu - diagnóstico`.

Para que el tablero no dependa de una instalación concreta de Grafana, expórtalo: **Share** → **Export** → **Save to file**, y guárdalo en `obs/grafana/dashboards/pagatu-diagnostico.json`.

**Producto del paso:** tablero con los cuatro paneles mostrando datos reales y su JSON en el repositorio.

### 3.8 Diagnosticar una falla con el tablero

Detén `pagatu-pago-ms` (`Ctrl+C`) y crea tres órdenes. Usando solo el tablero:

**Tabla 6. Qué muestra cada panel durante la falla**

| Panel | Mientras pagos está detenido | Después de levantarlo |
|---|---|---|
| Instancias vivas | `pagatu-pago-ms` deja de aparecer o marca `0`. | Vuelve a `1`. |
| Peticiones por servicio | La orden sigue recibiendo peticiones; pagos no tiene línea. | Pagos vuelve a aparecer. |
| Errores 5xx | Sin cambios: nadie llama a pagos por HTTP, el fallo es asíncrono. | Sin cambios. |
| Registros | Las órdenes se registran; no hay líneas de pagos. | Pagos procesa las tres órdenes pendientes. |

Ahora detén `pagatu-catalogo-ms` y crea dos órdenes más: el panel de errores sigue sin cambios, porque el Circuit Breaker responde con la orden en `CARRITO` en vez de un `5xx`, y los registros de órdenes muestran el aviso de la respuesta alternativa.

**Producto del paso:** capturas del tablero durante y después de cada falla, y una explicación escrita de qué panel la reveló.

**Evidencia de aprendizaje:** liveness y readiness diferenciados con la base detenida, instancias descubiertas solas por Prometheus, una petición seguida por su traza y una orden seguida por su id en Loki, tablero versionado y dos fallas diagnosticadas con él.

Sube el avance:

```powershell
git add .
git commit -m "S10: observabilidad con Prometheus, Loki y Grafana"
git tag s10
git push origin main --tags
```

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Lleva la observabilidad a **los servicios propios de tu equipo** y registra un diagnóstico real.

1. Agrega los servicios propios a la salud separada, a las métricas y a Promtail.
2. Agrega al tablero un panel propio que responda una pregunta de tu negocio (por ejemplo, peticiones por `uri` de tu recurso principal).
3. Provoca una falla distinta a las de clase (una base de datos detenida, un servicio lento, un error de validación masivo) y diagnostícala solo con el tablero.
4. Documenta la falla: síntoma, panel que la mostró, causa encontrada en los registros y cómo se resolvió.

### 4.2 Propósito

Demostrar que puedes detectar y explicar una falla del sistema propio desde afuera, sin revisar servicio por servicio.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S10_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué falla de tu sistema no mostraría ningún panel de tu tablero, y qué agregarías para verla?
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
- Los servicios propios exponen salud separada y métricas, y Prometheus los descubre por Eureka.
- Los registros de los servicios propios se consultan en Loki.
- El tablero incluye un panel propio de negocio y está versionado en el repositorio.
- La falla propia está documentada con síntoma, panel, causa y solución.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre liveness y readiness, y qué debería hacerse cuando falla cada una?
2. ¿Cómo sabe Prometheus qué instancias medir?
3. ¿Por qué el panel de errores no cambió cuando se detuvo pagos?
4. ¿Cómo seguiste una misma compra en los registros de varios servicios?
5. ¿Qué responde un panel de métricas que no responde uno de registros, y al revés?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Salud y métricas de los servicios* | 25 | Salud separada y métricas descubiertas por Eureka en los servicios propios. | Uno de los dos completo. | Solo el health por defecto. | Sin evidencia. | |
| 2. Registros centralizados y correlación* | 25 | Registros en Loki y una petición o proceso seguido entre servicios. | Registros en Loki sin correlación. | Registros solo en archivos locales. | Sin evidencia. | |
| 3. Paneles y diagnóstico de fallas* | 25 | Tablero versionado con panel propio y falla documentada de punta a punta. | Tablero con falla documentada parcialmente. | Tablero sin diagnóstico. | Sin tablero. | |
| 4. Comprensión de la observabilidad* | 25 | Explica señales, descubrimiento, correlación y límites con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** Prometheus descubre y mide cada instancia, Loki reúne los registros de todos los servicios y Grafana los muestra juntos para responder qué falla y por qué.

**Dinámica participativa:** el docente provoca una falla sin decir cuál y el grupo la identifica mirando solo el tablero.

**Metacognición:** ¿qué señal te ayudó más a encontrar la causa: la métrica o el registro?

**Proyección:** el sistema ya es seguro, resiliente, consistente y observable, pero solo se usa desde la consola. En la siguiente sesión una aplicación web lo consumirá a través del Gateway, con inicio de sesión real.

## Bibliografía

- Grafana Labs. (s. f.). *Loki documentation: LogQL*. https://grafana.com/docs/loki/latest/query/
- Micrometer. (s. f.). *Micrometer documentation*. https://docs.micrometer.io/micrometer/reference/
- Prometheus. (s. f.). *Configuration: eureka_sd_config*. https://prometheus.io/docs/prometheus/latest/configuration/configuration/#eureka_sd_config
- Spring. (s. f.). *Spring Boot reference: Actuator endpoints and health groups*. https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
