# S2 - Gestión centralizada de configuración y ambientes

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando un sistema tiene un solo servicio, guardar su configuración dentro del propio proyecto parece suficiente. Con varios servicios, el mismo valor termina copiado en muchos archivos, cada ajuste obliga a volver a construir y desplegar, y tarde o temprano dos copias dejan de coincidir. En esta sesión sacas la configuración de los servicios a un único lugar, separada del código y organizada por ambiente.

### 1.2 Índice

1. Configuración duplicada entre servicios.
2. Patrón de configuración centralizada.
3. Servidor y repositorio de configuración.
4. Configuración por ambiente y convención de nombres.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Externalizar y verificar** la configuración de un servicio por ambiente, consultándola desde un servidor central sin recompilar el servicio.

### 1.4 Producto de sesión

`pagatu-config` (Spring Cloud Config Server) en `infra/pagatu-config`, con `config-repo` local que contiene `pagatu-catalogo-ms-dev.yml` y `pagatu-catalogo-ms-prod.yml`, consultado por HTTP en ambos perfiles, y `pagatu-catalogo-ms` convertido en Config Client que arranca en DEV con su configuración externa.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Comparar `application-dev.yml` y `application-prod.yml` de `pagatu-catalogo-ms` e identificar qué valores cambian entre ambientes. Confirmar que el servicio de S1 arranca. | Guía S1 y esta guía. |
| Clase presencial | El docente construye en vivo el servidor de configuración y la migración del primer valor; cada estudiante lo replica, mueve el resto de la configuración y verifica cada consulta antes de avanzar. | Pasos 3.1 a 3.8 de esta guía (3.9 es opcional). |
| Evaluación formativa | Revisión de `pagatu-config` respondiendo ambos perfiles y del servicio arrancando con configuración externa. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el tiempo de espera que había que cambiar en cinco lugares

La tienda en línea de S1 (caso hipotético) ya tiene cinco servicios. En campaña, el proveedor de pagos empieza a responder lento y hay que subir un tiempo de espera. El valor está escrito en el archivo de configuración de cada servicio que llama al proveedor, así que el equipo lo cambia, vuelve a construir y despliega cinco veces. En uno de los servicios alguien escribe `3000` en vez de `30000`, y ese servicio sigue cortando las llamadas durante toda la campaña sin que nadie sepa por qué.

**Activación de conocimientos previos**

En S1 escribiste el mismo usuario y contraseña de la base de datos en `compose-dev.yml` y en `application-dev.yml`. ¿Qué pasaría si cambias uno y olvidas el otro?

**Comprensión**

¿Qué tendría que cambiar en la tienda para que ese tiempo de espera se corrija en un solo lugar y ningún servicio tenga que volver a construirse?

### 1.7 Ubicación en el curso

- Unidad: U1 - Sistema distribuido base orientado a producción.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido base funcional, configurable y preparado para múltiples instancias.
- Avance del producto en esta sesión: configuración externa por ambiente, servida por `pagatu-config`.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Servicio base"] --> B["S2: Configuración centralizada"] --> C["S3: Descubrimiento e instancias"] --> D["S4: Gateway y balanceo"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Configuración centralizada en desarrollo**

```mermaid
flowchart TB
    CL["Cliente: consola o navegador"] -->|"GET /pagatu-catalogo-ms/dev"| CS["pagatu-config<br/>localhost:18888"]
    CS -->|lee| CR[("config-repo<br/>pagatu-catalogo-ms-dev.yml<br/>pagatu-catalogo-ms-prod.yml")]
    CAT["pagatu-catalogo-ms<br/>8080 y 8081"] -->|"al arrancar: spring.config.import"| CS
    CAT --> DB[("PostgreSQL<br/>15432")]
```

Lectura del diagrama: `pagatu-config` es un servicio más, cuya única tarea es entregar configuración por HTTP. Los archivos viven en `config-repo`. Al arrancar, cada instancia de `pagatu-catalogo-ms` pide su configuración con su nombre y su perfil, y recién entonces se conecta a la base de datos.

### 2.2 Configuración duplicada entre servicios

La **configuración** es todo lo que cambia entre ambientes sin cambiar el código: puertos, conexiones, credenciales, tiempos de espera, qué se expone para monitoreo. Cuando cada servicio la guarda dentro de su proyecto, aparecen tres problemas:

- **Duplicación:** los mismos tipos de valores se repiten en cada servicio y en cada ambiente.
- **Acoplamiento al despliegue:** cambiar un valor obliga a volver a construir y desplegar el servicio.
- **Sin fuente única:** nadie puede responder rápido qué valor usa cada servicio en cada ambiente.

En el proyecto, `pagatu-catalogo-ms` tiene hoy `application-dev.yml` dentro de su código. Cuando se sumen `pagatu-orden-ms` y `pagatu-pago-ms`, cada uno traería su propia copia de la misma estructura.

### 2.3 Patrón de configuración centralizada

**Centralized Configuration** es el patrón que reúne la configuración de todos los servicios en un servicio dedicado. Cada servicio la obtiene al arrancar y los archivos quedan versionados en un solo lugar.

**Figura 3. Patrón de configuración centralizada**

```mermaid
flowchart TB
    G[("Repositorio de configuración")] -->|fuente de verdad| C["Servidor de configuración"]
    C -->|al arrancar| A["Servicio A"]
    C -->|al arrancar| B["Servicio B"]
    C -->|al arrancar| D["Servicio C"]
```

*Nota.* Adaptado de *Centralized Configuration*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns/centralized-config).

**Tabla 2. Ventajas y costos del patrón**

| Aporta | Cuesta |
|---|---|
| Un solo lugar para cambiar y revisar valores. | El servidor de configuración se vuelve un punto único de falla: un servicio que arranca sin él no obtiene sus valores. |
| Cambios sin recompilar: basta reiniciar el servicio. | Más tiempo de arranque: la configuración llega por red. |
| Historial de cambios si el repositorio está versionado. | Los secretos necesitan protección propia (cifrado o un gestor de secretos). |

Este patrón es uno de los que el curso va construyendo. Ubicarlos desde ahora ayuda a ver el sistema completo:

**Tabla 3. Patrones de microservicios en el curso**

| Categoría | Patrón | Sesión |
|---|---|---|
| Datos | Base de datos por servicio | S1 |
| Gobernanza | Configuración centralizada | S2 (hoy) |
| Fundamentales | Registro de servicios | S3 |
| Fundamentales | API Gateway y balanceo de carga | S4 |
| Resiliencia | Circuit Breaker, Retry, Timeout | S6 |
| Seguridad | OAuth2 / OpenID Connect y control de acceso por roles | S7 |
| Comunicación | Publicación-suscripción | S8 |
| Datos | Saga, consumidor idempotente | S9 |
| Observabilidad | Correlation ID, métricas, logs centralizados | S1, S10 |

*Nota.* Categorías adaptadas de *Catálogo de patrones*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

### 2.4 Servidor y repositorio de configuración

Son dos responsabilidades distintas:

- El **servidor de configuración** atiende peticiones HTTP y responde con las propiedades de un servicio y un perfil.
- El **repositorio de configuración** guarda los archivos. Puede ser un repositorio Git aparte o, como en el curso, una carpeta local.

En el proyecto, el servidor es `pagatu-config` (Spring Cloud Config Server) y el repositorio es la carpeta `infra/pagatu-config/config-repo`, servida con el perfil `native`. Un servicio que lee su configuración de ahí es un **Config Client**.

Que la carpeta sea local no protege las contraseñas: todo lo que subes a un repositorio público queda visible. Los valores del curso son de laboratorio; con credenciales reales se versiona solo una plantilla, igual que `.env.example` en S1.

### 2.5 Configuración por ambiente y convención de nombres

Un **perfil** es una variante de la configuración para un ambiente: `dev` para tu equipo y `prod` para producción. El servidor arma el nombre del archivo así:

```text
{spring.application.name}-{perfil}.yml
```

Y lo entrega en esta ruta:

```text
http://<servidor>/{spring.application.name}/{perfil}
```

**Tabla 4. Archivos y rutas de `pagatu-catalogo-ms`**

| Ambiente | Archivo en `config-repo` | Consulta |
|---|---|---|
| Desarrollo | `pagatu-catalogo-ms-dev.yml` | `http://localhost:18888/pagatu-catalogo-ms/dev` |
| Producción local | `pagatu-catalogo-ms-prod.yml` | `http://localhost:28888/pagatu-catalogo-ms/prod` |

El nombre debe coincidir letra por letra. Si el servicio se llama `pagatu-catalogo-ms` y el archivo `catalogo-ms-dev.yml`, el servidor responde sin propiedades y el servicio no encuentra su base de datos.

**Tabla 5. Puertos de host por ambiente**

| Componente | Desarrollo | Producción local |
|---|---|---|
| PostgreSQL de catálogo | `15432` | `25432` |
| `pagatu-catalogo-ms` | `8080`, `8081` | sin puerto publicado |
| `pagatu-config` | `18888` | `28888` |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-config` y migración de `pagatu-catalogo-ms` a Config Client (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar listo el servidor que entregará la configuración de todos los servicios que se agreguen al sistema.

**Orientaciones metodológicas:** cada paso termina con una consulta que debes ver funcionar antes de seguir. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Las pruebas están en PowerShell; en macOS o Linux usa `curl`.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear `pagatu-config`.
- **3.3** Configurar el repositorio de configuración.
- **3.4** Probar el servidor con el repositorio vacío.
- **3.5** Mover la configuración de `pagatu-catalogo-ms` a `config-repo`.
- **3.6** Convertir `pagatu-catalogo-ms` en Config Client.
- **3.7** Arrancar el servicio con configuración externa.
- **3.8** Documentar y subir el avance.
- **3.9** Producción local con Docker (opcional).

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S1, no desde su propio avance individual.

```powershell
git clone --branch s01 https://github.com/upeu271/271dist-corp-pagatu.git
cd 271dist-corp-pagatu/services/pagatu-catalogo-ms
docker compose -f compose-dev.yml up -d
.\mvnw.cmd spring-boot:run
```

En otra terminal:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
```

**Producto del paso:** `pagatu-catalogo-ms` responde `UP`. Si falla, el problema es de S1: resuélvelo antes de continuar. Detén la aplicación (`Ctrl+C`) y deja la base de datos levantada.

### 3.2 Crear `pagatu-config`

Crea la carpeta `infra` en la raíz del repositorio. En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**, y genera el proyecto dentro de `infra/`.

**Tabla 6. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | 4.1.1, o la versión 4.x estable que ofrezca el asistente |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `pagatu-config` |
| Package name | `pe.edu.upeu.pagatu.config` |
| Packaging | Jar |
| Dependencias | Config Server, Spring Boot Actuator, Spring Boot DevTools |

Initializr agrega el BOM (Bill of Materials) de Spring Cloud al `pom.xml`. Revisa que la versión sea de la línea `2025.1.x`, la compatible con Spring Boot 4:

```xml
<properties>
    <java.version>21</java.version>
    <spring-cloud.version>2025.1.2</spring-cloud.version>
</properties>
```

Habilita el servidor en la clase principal:

**`PagatuConfigApplication.java`**

```java
package pe.edu.upeu.pagatu.config;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.config.server.EnableConfigServer;

@SpringBootApplication
@EnableConfigServer
public class PagatuConfigApplication {

    public static void main(String[] args) {
        SpringApplication.run(PagatuConfigApplication.class, args);
    }
}
```

**Producto del paso:** proyecto `infra/pagatu-config` con `@EnableConfigServer`.

**Error frecuente:** el proyecto no compila o falla al arrancar con beans que no encuentra. La versión de Spring Cloud es anterior a `2025.1.x` y no es compatible con Spring Boot 4.

### 3.3 Configurar el repositorio de configuración

Crea la carpeta `infra/pagatu-config/config-repo`.

**`src/main/resources/application.yml`** (reemplaza a `application.properties`; elimina ese archivo):

```yaml
server:
  port: 18888

spring:
  application:
    name: pagatu-config
  profiles:
    active: native
  cloud:
    config:
      server:
        native:
          search-locations: ${CONFIG_REPO_LOCATION:file:./config-repo}

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

El perfil `native` lee archivos de una carpeta en vez de un repositorio Git. `file:./config-repo` es relativo a la carpeta desde donde ejecutas el servidor: ejecútalo siempre desde `infra/pagatu-config`.

**Producto del paso:** servidor configurado para leer `config-repo`.

### 3.4 Probar el servidor con el repositorio vacío

```powershell
cd infra/pagatu-config
.\mvnw.cmd spring-boot:run
```

En otra terminal:

```powershell
Invoke-RestMethod -Uri "http://localhost:18888/actuator/health"
Invoke-RestMethod -Uri "http://localhost:18888/pagatu-catalogo-ms/dev" | ConvertTo-Json -Depth 5
```

**Producto del paso:** salud `UP` y una respuesta con `"name": "pagatu-catalogo-ms"`, `"profiles": ["dev"]` y `"propertySources": []`. El servidor sabe responder por ese nombre, pero todavía no tiene archivos que servir.

### 3.5 Mover la configuración de `pagatu-catalogo-ms` a `config-repo`

**Necesidad:** que los valores de cada ambiente vivan fuera del código del servicio.

**`infra/pagatu-config/config-repo/pagatu-catalogo-ms-dev.yml`** (el contenido de `application-dev.yml` de S1):

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:15432/pagatu_catalogo_db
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
  devtools:
    restart:
      enabled: true
      quiet-period: 2s
      poll-interval: 3s
    livereload:
      enabled: true

springdoc:
  swagger-ui:
    path: /swagger-ui.html

logging:
  level:
    pe.edu.upeu.pagatu.catalogo: DEBUG

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

**`infra/pagatu-config/config-repo/pagatu-catalogo-ms-prod.yml`** (el contenido de `application-prod.yml` de S1, 3.14):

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
```

Con `native`, el servidor lee los archivos en cada consulta: no hace falta reiniciarlo.

```powershell
Invoke-RestMethod -Uri "http://localhost:18888/pagatu-catalogo-ms/dev" | ConvertTo-Json -Depth 5
Invoke-RestMethod -Uri "http://localhost:18888/pagatu-catalogo-ms/prod" | ConvertTo-Json -Depth 5
Invoke-RestMethod -Uri "http://localhost:18888/catalogo/dev" | ConvertTo-Json -Depth 5
```

**Producto del paso:** `dev` y `prod` traen en `propertySources` su archivo (`file:./config-repo/pagatu-catalogo-ms-dev.yml`) con `server.port`, `spring.datasource.url` y el resto de propiedades. La consulta a `catalogo` vuelve vacía: ese nombre no coincide con ningún archivo.

**Error frecuente:** `propertySources` sigue vacío. El nombre del archivo no coincide con `pagatu-catalogo-ms`, o ejecutaste el servidor desde otra carpeta y `./config-repo` apunta a un lugar que no existe.

### 3.6 Convertir `pagatu-catalogo-ms` en Config Client

**`services/pagatu-catalogo-ms/pom.xml`** (agrega)

Dentro de `<properties>`:

```xml
<spring-cloud.version>2025.1.2</spring-cloud.version>
```

Después de `<dependencies>`, el BOM de Spring Cloud:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Dentro de `<dependencies>`:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

**`src/main/resources/application.yml`** (reemplaza su contenido):

```yaml
spring:
  application:
    name: pagatu-catalogo-ms
  profiles:
    active: dev
  config:
    import: "optional:configserver:${CONFIG_SERVER_URL:http://localhost:18888}"
```

Elimina `application-dev.yml` y `application-prod.yml` del servicio: su contenido ya vive en `config-repo`. Mantenerlos duplicaría el problema del caso.

`optional:` deja arrancar el servicio aunque el servidor no responda, pero sin él no recibe la URL de la base de datos: en la práctica sigue dependiendo de `pagatu-config`.

**Producto del paso:** el servicio solo conserva su nombre, su perfil y la dirección del servidor de configuración.

### 3.7 Arrancar el servicio con configuración externa

Con `pagatu-config` en ejecución, en otra terminal:

```powershell
cd services/pagatu-catalogo-ms
.\mvnw.cmd spring-boot:run
```

Al arrancar, la consola muestra `Fetching config from server at : http://localhost:18888` y el perfil `dev`. Comprueba que el servicio funciona igual que en S1:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/categorias"
```

Levanta la segunda instancia en otra terminal:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"
```

**Cambiar un valor sin tocar el código.** Detén la segunda instancia. En `pagatu-catalogo-ms-dev.yml` cambia el nivel de `logging.level.pe.edu.upeu.pagatu.catalogo` a `INFO` y vuelve a levantarla: las líneas `DEBUG` del servicio dejan de aparecer, sin que hayas editado ni recompilado el servicio. Regresa el valor a `DEBUG`.

**Producto del paso:** dos instancias que responden el mismo CRUD con la configuración recibida de `pagatu-config`.

**Error frecuente:** `Failed to configure a DataSource: 'url' attribute is not specified`. El servicio no recibió su configuración: `pagatu-config` está detenido o `spring.application.name` no coincide con el nombre del archivo.

### 3.8 Documentar y subir el avance

Crea `infra/pagatu-config/README.md` con: qué hace el servidor, cómo ejecutarlo, la convención de nombres de los archivos y cómo consultar la configuración de un servicio. En el `README.md` de `pagatu-catalogo-ms`, indica que debe arrancar después de `pagatu-config`.

```powershell
git add .
git commit -m "S2: configuracion centralizada con pagatu-config"
git tag s02
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `infra/pagatu-config`, el servicio migrado y la etiqueta `s02`.

### 3.9 Producción local con Docker (opcional)

No es necesaria para lograr la sesión. En producción local, `pagatu-config` corre en un contenedor y los servicios lo encuentran por nombre dentro de una red Docker compartida.

**`infra/pagatu-config/Dockerfile`**

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app

COPY pom.xml .
RUN mvn -q -DskipTests dependency:go-offline

COPY src ./src
RUN mvn -q clean package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8888

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**`infra/compose.yml`**

```yaml
name: pagatu-infra-prod

services:
  pagatu-config:
    build: ./pagatu-config
    container_name: pagatu-config-prod
    restart: unless-stopped
    ports:
      - "28888:8888"
    volumes:
      - ./pagatu-config/config-repo:/config-repo
    environment:
      SERVER_PORT: 8888
      SPRING_PROFILES_ACTIVE: native
      CONFIG_REPO_LOCATION: file:/config-repo
    networks:
      - pagatu-prod-net

networks:
  pagatu-prod-net:
    name: pagatu-prod-net
```

El volumen monta la misma carpeta `config-repo`: no se duplica ningún archivo.

**`services/pagatu-catalogo-ms/compose.yml`** (cambia el servicio de la aplicación y las redes):

```yaml
  pagatu-catalogo-ms:
    build: .
    restart: unless-stopped
    depends_on:
      postgres-catalogo:
        condition: service_healthy
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE}
      CONFIG_SERVER_URL: ${CONFIG_SERVER_URL}
      DB_HOST: pagatu-postgres-catalogo-prod
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASS: ${DB_PASS}
    volumes:
      - ./logs:/app/logs
    networks:
      - pagatu-catalogo-int
      - pagatu-prod-net

volumes:
  pagatu_catalogo_data:

networks:
  pagatu-catalogo-int:
    name: pagatu-catalogo-int
  pagatu-prod-net:
    external: true
```

`external: true` indica que la red ya existe y el servicio solo se une. Por eso `infra` se levanta primero.

**`.env`** (y `.env.example`) agrega:

```env
CONFIG_SERVER_URL=http://pagatu-config:8888
```

```powershell
cd infra
docker compose up -d --build
Invoke-RestMethod -Uri "http://localhost:28888/pagatu-catalogo-ms/prod" | ConvertTo-Json -Depth 5

cd ../services/pagatu-catalogo-ms
docker compose up -d --build --scale pagatu-catalogo-ms=2
docker run --rm --network pagatu-catalogo-int curlimages/curl:8.10.1 -s http://pagatu-catalogo-ms:8080/api/v1/categorias
```

Al terminar, baja en orden inverso: primero el servicio y luego `infra`, cada uno con `docker compose down`.

**Producto del paso:** las categorías responden desde la red Docker, con la configuración `prod` entregada por `pagatu-config-prod`.

**Error frecuente:** `network pagatu-prod-net declared as external, but could not be found`. Levantaste el servicio antes que `infra`.

**Error frecuente:** `Migration checksum mismatch` en los registros del servicio. El volumen de producción guarda una versión anterior de la migración. Como son datos de práctica, bájalo con `docker compose down -v` y vuelve a levantarlo.

**Evidencia de aprendizaje:** `pagatu-config` en ejecución, consultas `dev` y `prod` con sus propiedades, `pagatu-catalogo-ms` arrancando con su configuración externa en dos instancias, un valor cambiado sin recompilar el servicio y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Configura por ambiente **otro microservicio del proyecto de tu equipo** desde el servidor de configuración.

1. Crea en `config-repo` los archivos `-dev.yml` y `-prod.yml` del servicio que construiste en la actividad autónoma de S1, con sus propios valores.
2. Conviértelo en Config Client y elimina sus archivos de configuración locales.
3. Consulta por HTTP sus dos perfiles y comprueba que el servicio arranca y responde con la configuración externa.
4. Cambia un valor en `config-repo` y demuestra que el servicio lo toma al reiniciarse, sin recompilar.

Además, como equipo, completa el [Brief técnico](../proyecto-sello/brief.md) del Proyecto Sello: dominio, flujo de negocio principal y servicios previstos. Es una sola entrega por equipo.

### 4.2 Propósito

Demostrar que puedes separar el código de la configuración en un servicio propio, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S02_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué valor de tu servicio cambia entre desarrollo y producción, y qué pasaría si quedara escrito dentro del código?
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
- El servicio propio tiene sus archivos `-dev.yml` y `-prod.yml` en `config-repo`, con valores propios y diferencias reales entre ambientes.
- El servicio propio ya no tiene archivos de configuración por ambiente dentro de su código.
- Hay evidencia de las consultas HTTP de ambos perfiles y del servicio arrancando con ellos.
- Hay evidencia de un valor cambiado en `config-repo` que el servicio toma sin recompilar.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre el servidor de configuración y el repositorio de configuración?
2. ¿Cómo arma el servidor la ruta y el nombre del archivo de tu servicio?
3. ¿Qué pasa si tu servicio arranca y el servidor de configuración está detenido?
4. ¿Qué valor de tu servicio cambia entre `dev` y `prod`, y por qué?
5. ¿Por qué la carpeta de configuración local no protege por sí sola las contraseñas?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Servidor de configuración operativo* | 25 | Responde salud y ambos perfiles del servicio propio. | Responde, con un perfil sin verificar. | Arranca sin consultas verificadas. | No funciona. | |
| 2. Configuración externa por ambiente* | 25 | Archivos `dev` y `prod` completos con diferencias reales. | Ambos archivos con diferencias parciales. | Un solo perfil o valores copiados sin adaptar. | Sin separación entre código y configuración. | |
| 3. Servicio como Config Client* | 25 | Arranca con la configuración externa y toma un cambio sin recompilar. | Arranca con la configuración externa, sin el cambio demostrado. | Arranque parcial o con archivos locales todavía presentes. | No se conecta al servidor. | |
| 4. Comprensión de la configuración centralizada* | 25 | Explica el patrón, sus costos y sus decisiones con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** la configuración salió del código: `pagatu-config` la entrega por ambiente desde un solo lugar y `pagatu-catalogo-ms` la pide al arrancar.

**Dinámica participativa:** el docente cambia un valor en `config-repo` y el grupo predice qué instancia lo verá y cuándo.

**Metacognición:** ¿qué parte de tu configuración te costó decidir si era de `dev`, de `prod` o de ambos?

**Proyección:** hoy cada instancia se consulta por un puerto fijo que tú conoces. En la siguiente sesión los servicios se registrarán solos y se encontrarán por nombre.

## Bibliografía

- SACAViX. (2026). *Catálogo de patrones*. SACAViX System Design. https://systemdesign.sacavix.com/patterns
- SACAViX. (2026). *Centralized Configuration*. SACAViX System Design. https://systemdesign.sacavix.com/patterns/centralized-config
- Spring. (s. f.). *Spring Cloud Config reference documentation*. https://docs.spring.io/spring-cloud-config/reference/
- Spring. (s. f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/
