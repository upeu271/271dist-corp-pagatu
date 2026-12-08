# S4 - Punto único de acceso y distribución de tráfico

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un sistema con varios servicios, cada uno en varias copias, tiene decenas de direcciones. Si cada cliente debe conocerlas todas, cualquier cambio interno lo rompe: un servicio nuevo, una copia que se agrega o una que falla. En esta sesión el sistema tiene una sola puerta de entrada, que conoce las rutas hacia cada servicio y reparte las peticiones entre las copias vivas.

### 1.2 Índice

1. Punto único de acceso.
2. Rutas hacia los servicios.
3. Distribución de tráfico entre instancias.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Configurar y verificar** un punto único de acceso que enruta peticiones a los servicios y distribuye el tráfico entre sus instancias.

### 1.4 Producto de sesión

`pagatu-gateway` (Spring Cloud Gateway Server Web MVC) en `infra/pagatu-gateway`, registrado en `pagatu-eureka`, con rutas `lb://pagatu-catalogo-ms` para `/api/v1/categorias/**` y `/api/v1/productos/**` definidas en `config-repo`, y balanceo *round-robin* verificado entre dos instancias, incluso con una de ellas detenida.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el descubrimiento en el cliente y en el servidor (S3, 2.3) y tener claro el orden de arranque de `pagatu-config`, `pagatu-eureka` y el catálogo. | Guía S3 y esta guía. |
| Clase presencial | El docente construye en vivo el Gateway y la primera ruta; cada estudiante lo replica, agrega la segunda ruta y verifica el reparto entre instancias. | Pasos 3.1 a 3.7 de esta guía (3.8 es opcional). |
| Evaluación formativa | Revisión de las rutas por el Gateway y del reparto entre instancias, también con una detenida. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la aplicación móvil que había que publicar de nuevo

La tienda en línea (caso hipotético) tiene una aplicación móvil que llama directo a la dirección del servicio de catálogo. El equipo separa las ofertas en un servicio nuevo y cambia la dirección del catálogo durante una migración. La aplicación deja de cargar productos hasta que se publica una versión nueva en las tiendas de aplicaciones, y miles de clientes con la versión antigua siguen viendo la pantalla vacía durante días.

**Activación de conocimientos previos**

En S3 encontraste las instancias del catálogo preguntando a Eureka. ¿Quién hizo esa pregunta, y qué tendría que saber un cliente externo para hacer lo mismo?

**Comprensión**

¿Qué tendría que cambiar en la tienda para que mover o dividir un servicio interno no obligue a publicar de nuevo la aplicación móvil?

### 1.7 Ubicación en el curso

- Unidad: U1 - Sistema distribuido base orientado a producción.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido base funcional, configurable y preparado para múltiples instancias.
- Avance del producto en esta sesión: una sola dirección de entrada y tráfico repartido entre instancias.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Servicio base"] --> B["S2: Configuración centralizada"] --> C["S3: Descubrimiento e instancias"] --> D["S4: Gateway y balanceo"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Sistema base con punto único de acceso**

```mermaid
flowchart TB
    CL["Cliente externo"] -->|"solo conoce :18080"| GW["pagatu-gateway<br/>18080"]
    GW -->|"¿instancias de pagatu-catalogo-ms?"| EU["pagatu-eureka<br/>18761"]
    GW -->|turno 1| I1["pagatu-catalogo-ms<br/>8080"]
    GW -->|turno 2| I2["pagatu-catalogo-ms<br/>8081"]
    I1 --> DB[("PostgreSQL")]
    I2 --> DB
    CS["pagatu-config<br/>18888"] -.->|"configuración y rutas"| GW
```

Lectura del diagrama: el cliente conoce una sola dirección. El Gateway lee sus rutas de `pagatu-config`, consulta a `pagatu-eureka` qué instancias del catálogo están vivas y reparte las peticiones por turnos. Las instancias siguen compartiendo la misma base de datos.

### 2.2 Punto único de acceso

Un **API Gateway** es el componente que recibe todo el tráfico externo de un sistema distribuido y lo reenvía al servicio que corresponde. El cliente conoce una sola dirección y nunca la organización interna. Por estar en la entrada, también es el lugar para aplicar en un solo sitio lo que todos los servicios necesitan, como la autenticación que se agregará en S7.

El Gateway no reemplaza al registro: lo consume. Es el **descubrimiento en el servidor** de S3: en vez de que cada cliente pregunte a Eureka, pregunta un solo componente.

**Tabla 2. Lo que aporta y lo que cuesta el Gateway**

| Aporta | Cuesta |
|---|---|
| Los clientes no cambian cuando los servicios internos cambian. | Si el Gateway cae, todo el sistema queda sin entrada aunque los servicios sigan vivos. |
| Un solo lugar para reglas comunes: rutas, seguridad, límites. | Un salto de red más en cada petición. |

*Nota.* Adaptado de *API Gateway*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

En el proyecto, el Gateway es `pagatu-gateway`, construido con Spring Cloud Gateway Server Web MVC: el mismo modelo de servlets de los servicios, no la variante reactiva.

### 2.3 Rutas hacia los servicios

Una **ruta** conecta un patrón de entrada con un destino. En Spring Cloud Gateway se define con tres piezas:

- **`id`**: nombre de la ruta, para identificarla en la configuración y los registros.
- **`predicates`**: condición para que una petición entre por la ruta. La más común es `Path`, que compara la URL.
- **`uri`**: destino. Con `lb://pagatu-catalogo-ms`, el Gateway resuelve el nombre lógico en Eureka y elige una instancia viva.

**Tabla 3. Destino fijo frente a destino balanceado**

| | `uri: http://localhost:8080` | `uri: lb://pagatu-catalogo-ms` |
|---|---|---|
| ¿Consulta el registro? | No | Sí, para saber qué instancias están vivas |
| Instancias que atiende | Una sola | Todas las registradas |
| Instancia nueva | No recibe tráfico hasta editar la ruta | Recibe tráfico en cuanto se registra |
| Instancia caída | El Gateway le sigue enviando peticiones y fallan | Deja de recibir tráfico cuando el registro la retira |

### 2.4 Distribución de tráfico entre instancias

El **balanceo de carga** decide qué instancia recibe cada petición entre las que están vivas. El destino `lb://` lo resuelve Spring Cloud LoadBalancer, que por defecto usa ***round-robin***: reparte por turnos, una instancia después de otra.

Balancear y enrutar son patrones distintos: un balanceador puro reparte tráfico entre copias de un mismo servicio sin enrutar por ruta, y un Gateway podría enrutar a servicios de una sola copia sin repartir nada. `pagatu-gateway` combina los dos.

**Tabla 4. Algoritmos de balanceo y cuándo convienen**

| Algoritmo | Cómo decide | Conviene cuando |
|---|---|---|
| *Round-robin* | Por turnos | Las instancias son iguales y no guardan estado. Es el caso de `pagatu-catalogo-ms`. |
| Aleatorio | Al azar | Igual que el anterior; Spring lo trae listo como `RandomLoadBalancer`. |
| *Round-robin* con pesos | Proporcional a un peso | Las instancias tienen capacidad distinta. |
| Menos conexiones | La instancia con menos conexiones activas | Las peticiones duran tiempos muy distintos. |
| *Hash* de IP | El mismo cliente siempre a la misma instancia | La instancia guarda estado en memoria. |

*Nota.* Adaptado de *Load Balancing*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

Las dos instancias del catálogo tienen la misma capacidad y guardan su estado en la base de datos, no en memoria: *round-robin* es suficiente, y un algoritmo más complejo solo agregaría trabajo sin beneficio.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-gateway` y verificación del balanceo entre dos instancias de `pagatu-catalogo-ms` (Producto de la sesión en 1.4).

**Propósito de la actividad:** cerrar el sistema base de la unidad: entrada única, configuración centralizada, registro y varias instancias.

**Orientaciones metodológicas:** esta sesión usa cinco terminales: config, eureka, catálogo 8080, catálogo 8081 y gateway. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Las pruebas están en PowerShell; en macOS o Linux usa `curl`.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear `pagatu-gateway`.
- **3.3** Definir las rutas en `config-repo`.
- **3.4** Probar las rutas por el Gateway.
- **3.5** Verificar el reparto entre instancias.
- **3.6** Detener una instancia sin que el cliente lo note.
- **3.7** Documentar y subir el avance.
- **3.8** Producción local con Docker (opcional).

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S3, no desde su propio avance individual.

```powershell
git clone --branch s03 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta en este orden, cada uno en su terminal: `infra/pagatu-config`, `infra/pagatu-eureka`, la base de datos del catálogo (`docker compose -f compose-dev.yml up -d`) y las dos instancias de `pagatu-catalogo-ms` (8080 y 8081), como en S3.

**Producto del paso:** el panel de Eureka (`http://localhost:18761`) muestra `PAGATU-CATALOGO-MS` con dos instancias `UP`.

### 3.2 Crear `pagatu-gateway`

En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**, y genera el proyecto dentro de `infra/`.

**Tabla 5. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | La misma versión 4.x de `pagatu-config` |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `pagatu-gateway` |
| Package name | `pe.edu.upeu.pagatu.gateway` |
| Packaging | Jar |
| Dependencias | Gateway (Spring Cloud Routing, variante Web MVC), Config Client, Eureka Discovery Client, Spring Boot Actuator, Spring Boot DevTools |

Revisa en el `pom.xml` que estén estas dos dependencias y que `spring-cloud.version` sea de la línea `2025.1.x`:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

El Gateway no necesita anotaciones adicionales: se activa con las dependencias, y todo su comportamiento vive en la configuración.

**`src/main/resources/application.yml`** (reemplaza a `application.properties`; elimina ese archivo):

```yaml
spring:
  application:
    name: pagatu-gateway
  profiles:
    active: dev
  config:
    import: "optional:configserver:${CONFIG_SERVER_URL:http://localhost:18888}"
```

**Producto del paso:** proyecto `infra/pagatu-gateway` con `gateway-server-webmvc` y su configuración apuntando a `pagatu-config`.

**Error frecuente:** el Gateway arranca con Netty y no encuentra las rutas. Se eligió la variante reactiva (`gateway-server-webflux`); las rutas de esta guía están bajo `spring.cloud.gateway.server.webmvc`.

### 3.3 Definir las rutas en `config-repo`

**`infra/pagatu-config/config-repo/pagatu-gateway-dev.yml`**

```yaml
server:
  port: 18080

spring:
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            - id: pagatu-catalogo-categorias
              uri: lb://pagatu-catalogo-ms
              predicates:
                - Path=/api/v1/categorias/**
            - id: pagatu-catalogo-productos
              uri: lb://pagatu-catalogo-ms
              predicates:
                - Path=/api/v1/productos/**

eureka:
  instance:
    hostname: localhost
    instance-id: ${spring.application.name}:${server.port}
  client:
    service-url:
      defaultZone: http://localhost:18761/eureka

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

**`infra/pagatu-config/config-repo/pagatu-gateway-prod.yml`**

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            - id: pagatu-catalogo-categorias
              uri: lb://pagatu-catalogo-ms
              predicates:
                - Path=/api/v1/categorias/**
            - id: pagatu-catalogo-productos
              uri: lb://pagatu-catalogo-ms
              predicates:
                - Path=/api/v1/productos/**

eureka:
  instance:
    instance-id: ${spring.application.name}:${random.value}
  client:
    service-url:
      defaultZone: http://pagatu-eureka:8761/eureka

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: never
```

En desarrollo, el Gateway usa `18080` porque `8080` ya lo ocupa la primera instancia del catálogo. Cada recurso tiene su propia ruta aunque ambas vayan al mismo servicio: el Gateway agrupa por patrón de entrada, no por destino.

**Producto del paso:** rutas de `dev` y `prod` en `config-repo`.

### 3.4 Probar las rutas por el Gateway

Terminal **gateway**:

```powershell
cd infra/pagatu-gateway
.\mvnw.cmd spring-boot:run
```

```powershell
Invoke-RestMethod -Uri "http://localhost:18080/api/v1/categorias"
Invoke-RestMethod -Uri "http://localhost:18080/api/v1/productos" | ConvertTo-Json -Depth 4
curl.exe -i http://localhost:18080/categorias
```

**Producto del paso:** `PAGATU-GATEWAY` aparece `UP` en el panel de Eureka; categorías y productos responden por el puerto `18080`, igual que por las instancias directas; `/categorias` responde `404` porque ninguna ruta lo reclama.

**Error frecuente:** `503 Service Unavailable` en las rutas. El Gateway todavía no recibió la lista de instancias de Eureka: espera unos segundos tras arrancarlo y repite.

### 3.5 Verificar el reparto entre instancias

**Necesidad:** comprobar quién atendió cada petición. Las dos instancias devuelven los mismos datos, así que la respuesta no lo muestra; los registros sí, gracias al identificador de traza de S1.

```powershell
1..4 | ForEach-Object {
    Invoke-RestMethod -Uri "http://localhost:18080/api/v1/categorias" -Headers @{ "X-Trace-ID" = "lb-$_" } | Out-Null
}
```

Busca en las terminales **catálogo 8080** y **catálogo 8081** las líneas `[lb-1]` a `[lb-4]`.

**Producto del paso:** las cuatro peticiones se reparten entre las dos instancias, alternando: dos en cada terminal.

El Gateway reenvía la cabecera `X-Trace-ID`, y el filtro de cada instancia la usa en vez de generar una nueva: la misma traza sigue a la petición de un servicio a otro.

### 3.6 Detener una instancia sin que el cliente lo note

Detén la instancia 8081 con `Ctrl+C` y espera a que desaparezca del panel de Eureka. Repite las cuatro peticiones con trazas `lb-5` a `lb-8`.

**Producto del paso:** las cuatro peticiones responden `200` y todas aparecen en la terminal de la instancia 8080. El cliente siguió usando la misma dirección.

Vuelve a levantar la 8081, espera a que se registre y repite: el reparto vuelve a alternar sin tocar la configuración del Gateway.

**Error frecuente:** justo después de detener la instancia, alguna petición responde `503` o tarda. El Gateway guarda en caché la lista de instancias por unos segundos y todavía elige la que se detuvo. Cuando la lista se actualiza, el error desaparece.

**Reto para quien termina antes** (no está resuelto en la guía): cambia una de las rutas a `uri: http://localhost:8081`, detén esa instancia y compara qué pasa con la otra ruta, que sigue con `lb://`.

### 3.7 Documentar y subir el avance

Crea `infra/pagatu-gateway/README.md` con: qué hace el Gateway, cómo ejecutarlo, la tabla de rutas (patrón de entrada → servicio) y el orden de arranque completo del sistema base. Actualiza el `README.md` de la raíz con la dirección única de entrada: `http://localhost:18080`.

```powershell
git add .
git commit -m "S4: punto unico de acceso con pagatu-gateway"
git tag s04
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `infra/pagatu-gateway`, sus rutas y la etiqueta `s04`.

### 3.8 Producción local con Docker (opcional)

No es necesaria para lograr la sesión. Crea `infra/pagatu-gateway/Dockerfile` con el mismo contenido que el de `pagatu-config`, cambiando `EXPOSE 8888` por `EXPOSE 8080`.

**`infra/compose.yml`** (agrega):

```yaml
  pagatu-gateway:
    build: ./pagatu-gateway
    container_name: pagatu-gateway-prod
    restart: unless-stopped
    ports:
      - "28080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      CONFIG_SERVER_URL: http://pagatu-config:8888
    depends_on:
      pagatu-config:
        condition: service_healthy
    networks:
      - pagatu-prod-net
```

```powershell
cd infra
docker compose up -d --build
cd ../services/pagatu-catalogo-ms
docker compose up -d --scale pagatu-catalogo-ms=2
Invoke-RestMethod -Uri "http://localhost:28080/api/v1/categorias"
```

**Producto del paso:** las categorías responden por `28080`. Es el único puerto de negocio publicado en producción: las réplicas del catálogo solo son alcanzables dentro de la red Docker.

**Evidencia de aprendizaje:** `pagatu-gateway` registrado en Eureka, rutas de categorías y productos respondiendo por `18080`, peticiones repartidas entre las dos instancias según sus trazas, servicio disponible con una instancia detenida y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Integra **el servicio propio de tu equipo** al punto único de acceso y verifica el reparto de su tráfico.

1. Agrega en `config-repo` las rutas `lb://` hacia cada recurso del servicio propio, en `dev` y en `prod`.
2. Prueba por el Gateway una operación de lectura y una de escritura del servicio propio, con un caso de éxito y uno de error.
3. Con dos instancias del servicio propio, demuestra con trazas propias cómo se repartieron cuatro peticiones.
4. Detén una instancia y demuestra que el Gateway sigue respondiendo.

### 4.2 Propósito

Demostrar que cualquier servicio nuevo del sistema se publica por la misma entrada, sin que el cliente conozca sus instancias.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S04_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
Si mañana tu servicio se divide en dos, ¿qué cambia en el Gateway y qué cambia para quien consume tu API?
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
- Las rutas del servicio propio están en `config-repo`, con destino `lb://` y en ambos perfiles.
- Las operaciones del servicio propio responden por el Gateway, con un caso de éxito y uno de error.
- Las trazas muestran peticiones repartidas entre dos instancias del servicio propio.
- Hay evidencia de que el Gateway sigue respondiendo con una instancia detenida.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué gana un cliente al conocer solo la dirección del Gateway?
2. ¿Qué diferencia hay entre `uri: http://...` y `uri: lb://...` en una ruta?
3. ¿Cómo demostraste a qué instancia llegó cada petición?
4. ¿Por qué *round-robin* basta para tu servicio y cuándo no bastaría?
5. ¿Qué pasa con el sistema si el Gateway se cae?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Punto único de acceso con rutas del servicio propio* | 25 | Rutas `lb://` en ambos perfiles, con éxito y error probados por el Gateway. | Rutas funcionales con un caso sin probar. | Una sola ruta o destino fijo. | Sin rutas propias. | |
| 2. Distribución de tráfico entre instancias* | 25 | Reparto demostrado con trazas en dos instancias. | Reparto con evidencia parcial. | Una sola instancia detrás del Gateway. | Sin evidencia. | |
| 3. Continuidad ante una instancia detenida* | 25 | El Gateway responde con una instancia detenida y vuelve a repartir al recuperarla. | Responde con una detenida, sin la recuperación. | Evidencia confusa o incompleta. | Sin evidencia. | |
| 4. Comprensión del Gateway y el balanceo* | 25 | Explica rutas, descubrimiento en el servidor, algoritmos y costos con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** el sistema base está completo: una sola entrada, rutas en la configuración central, instancias que se registran solas y tráfico repartido entre las que están vivas.

**Dinámica participativa:** un estudiante detiene una instancia sin avisar y el resto, mirando solo las trazas, identifica cuál fue.

**Metacognición:** ¿qué componente del sistema base podrías explicar sin mirar la guía y cuál todavía no?

**Proyección:** la siguiente sesión es la evaluación de la Unidad I: presentarás y sustentarás el sistema base completo de tu equipo.

## Bibliografía

- SACAViX. (2026). *Catálogo de patrones*. SACAViX System Design. https://systemdesign.sacavix.com/patterns
- Spring. (s. f.). *Spring Cloud Gateway reference documentation*. https://docs.spring.io/spring-cloud-gateway/reference/
- Spring. (s. f.). *Spring Cloud Commons: Spring Cloud LoadBalancer*. https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html
