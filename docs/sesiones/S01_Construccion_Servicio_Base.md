# S1 - Construcción de un servicio base para un sistema distribuido

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una tienda en línea que crece deja de poder vivir en una sola aplicación: un cambio pequeño obliga a desplegar todo y una falla en un módulo detiene las ventas. Dividirla en servicios resuelve parte del problema, pero solo si cada servicio nace bien hecho. En esta sesión construyes el primero: con una responsabilidad clara, sus propios datos, una forma de saber si está sano y capaz de ejecutarse en varias copias.

### 1.2 Índice

1. Microservicio: responsabilidad única y capas internas.
2. Contrato REST, validación y manejo de errores.
3. Persistencia propia y migraciones de base de datos.
4. Ejecución reproducible, observable y con múltiples instancias.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Construir y verificar** un servicio REST persistente, observable y preparado para ejecutarse de forma reproducible.

### 1.4 Producto de sesión

`pagatu-catalogo-ms` con CRUD de categorías y de productos en `/api/v1`, `PostgreSQL` en `Docker`, migraciones y datos semilla con `Flyway`, validación y errores uniformes, trazabilidad con `X-Trace-ID`, `Swagger`, `Actuator`, dos instancias en paralelo y `README.md` de ejecución.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Leer el sílabo de la Unidad I y el caso de 1.6. Instalar Java 21, Visual Studio Code y Docker Desktop. | Sílabo del curso y esta guía. |
| Clase presencial | El servicio se construye por incrementos: el docente escribe en vivo el patrón y la relación, cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.13 de esta guía (3.14 es opcional). |
| Evaluación formativa | Revisión del servicio ejecutando con dos instancias. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la tienda que no puede desplegar un viernes

Una tienda en línea (caso hipotético) tiene catálogo, pedidos y pagos en una sola aplicación y una sola base de datos. Una corrección en la descripción de los productos obliga a desplegar todo el sistema. La última vez, un error en esa entrega dejó sin cobrar a la tienda durante dos horas. En campaña, solo las consultas del catálogo se saturan, pero para atenderlas hay que duplicar la aplicación entera.

**Preguntas de análisis**

**Activación de conocimientos previos**

1. En un proyecto que hayas construido, ¿qué ocurría si fallaba la base de datos?
2. ¿Qué diferencia hay entre una página web y una API?

**Comprensión**

1. ¿Qué parte de la tienda separarías primero y por qué?
2. ¿Qué problemas nuevos aparecen cuando el sistema se divide en servicios?

### 1.7 Ubicación en el curso

- Unidad: U1 - Sistema distribuido base orientado a producción.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido base funcional, configurable y preparado para múltiples instancias.
- Avance del producto en esta sesión: primer servicio REST persistente y observable.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Servicio base"] --> B["S2: Configuración centralizada"] --> C["S3: Descubrimiento e instancias"] --> D["S4: Gateway y balanceo"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Componentes de `pagatu-catalogo-ms`**

```mermaid
flowchart TB
    CL["Cliente: Swagger o consola"] -->|HTTP + JSON| F["CorrelationIdFilter"]
    F --> C["Controller"]
    C --> S["Service"]
    S --> M["Mapper (MapStruct)"]
    S --> R["Repository"]
    R --> DB[("PostgreSQL")]
    FW["Flyway"] -->|crea las tablas| DB
    C -. error .-> H["GlobalExceptionHandler"]
    S -. error .-> H
```

Lectura del diagrama: cada petición pasa por el filtro, que le asigna un identificador de traza; el controlador recibe y valida; el servicio aplica las reglas, el *mapper* convierte entre DTO y entidad, y el repositorio accede a los datos. Los errores de cualquier capa terminan en un solo manejador. Flyway prepara las tablas al arrancar.

### 2.2 Microservicio: responsabilidad única y capas internas

Un **microservicio** es una aplicación pequeña que cubre una capacidad del negocio, se despliega por separado y es dueña de sus datos. No se define por su tamaño ni por tener una sola función: puede ofrecer muchas operaciones y manejar varias entidades, siempre que todas sirvan a la **misma responsabilidad**. Tiene una sola razón de negocio para cambiar. Por dentro se organiza en **capas**, para que el protocolo, las reglas y los datos no se mezclen.

**Tabla 2. Capas del servicio**

| Capa | Responsabilidad | No debe |
|---|---|---|
| Controller | Recibir la petición HTTP (Hypertext Transfer Protocol) y devolver la respuesta. | Acceder a la base de datos. |
| DTO (Data Transfer Object) | Definir lo que entra y sale por la API. | Ser la entidad de la base de datos. |
| Service | Aplicar reglas y delimitar transacciones. | Conocer detalles de HTTP. |
| Mapper | Convertir entre DTO y entidad. `MapStruct` genera el código al compilar. | Consultar datos ni aplicar reglas. |
| Repository | Consultar y guardar entidades. | Contener reglas de negocio. |

En el proyecto, `pagatu-catalogo-ms` solo administra categorías y productos. Los pedidos serán de `pagatu-orden-ms`, que consultará el precio por red y nunca leerá la base de datos del catálogo.

### 2.3 Contrato REST, validación y manejo de errores

Una **API** (Application Programming Interface) **REST** (Representational State Transfer) expone recursos identificados por una dirección y usa los métodos de HTTP para operar sobre ellos. Su **contrato** incluye las rutas, los datos y también los errores.

**Tabla 3. Contrato de categorías** (productos sigue el mismo patrón en `/api/v1/productos`)

| Método y ruta | Propósito | Éxito | Error |
|---|---|---:|---|
| `GET /api/v1/categorias` | Listar | 200 | 500 |
| `GET /api/v1/categorias/{id}` | Obtener una | 200 | 404 |
| `POST /api/v1/categorias` | Crear | 201 | 400 |
| `PUT /api/v1/categorias/{id}` | Actualizar | 200 | 400, 404 |
| `DELETE /api/v1/categorias/{id}` | Eliminar | 204 | 404, 409 |

El prefijo `v1` permite publicar más adelante un `v2` sin romper a quienes ya consumen la API. La validación se hace al entrar, y los errores salen siempre con la misma forma.

### 2.4 Persistencia propia y migraciones de base de datos

En una arquitectura distribuida, cada servicio tiene **su propia base de datos**: nadie más lee ni escribe en ella. Una **migración** es un script versionado que lleva el esquema de una versión a la siguiente, de modo que cualquier equipo obtiene las mismas tablas.

Aquí `Flyway` ejecuta `V1__create_catalogo_tables.sql` una sola vez. JPA (Jakarta Persistence API) solo **valida** que las entidades coincidan con las tablas (`ddl-auto: validate`).

**Figura 3. Modelo de datos del catálogo**

```mermaid
erDiagram
    CATEGORIAS ||--o{ PRODUCTOS : agrupa
    CATEGORIAS {
        bigint id PK
        varchar nombre
        varchar descripcion
    }
    PRODUCTOS {
        bigint id PK
        varchar nombre
        varchar descripcion
        numeric precio
        boolean activo
        bigint id_categoria FK
    }
```

### 2.5 Ejecución reproducible, observable y con múltiples instancias

Una ejecución es **reproducible** cuando otra persona obtiene el mismo resultado siguiendo los archivos del repositorio. Un servicio es **observable** cuando desde fuera se puede saber si está sano y seguir lo que hizo con una petición. Y puede tener **múltiples instancias** si no guarda estado propio en memoria (*stateless*).

En desarrollo (DEV), la aplicación corre en tu equipo con Maven Wrapper y solo la base de datos corre en Docker. `Actuator` informa la salud, y el identificador `X-Trace-ID` aparece en cada línea de registro (*log*).

**Figura 4. Dos instancias en desarrollo**

```mermaid
flowchart TB
    CL["Cliente"] -->|8080| A["catalogo-ms instancia 1"]
    CL -->|8081| B["catalogo-ms instancia 2"]
    A -->|15432| DB[("PostgreSQL en Docker")]
    B -->|15432| DB
```

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-catalogo-ms` (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un servicio que sirva de patrón para todos los demás del sistema.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Cada paso de construcción indica su modo: **en vivo** (el docente escribe y tú escribes a la par) o **replica** (lo escribes tú). Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado. Las pruebas están en PowerShell; en macOS o Linux usa `curl` o Swagger.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir el proyecto, la responsabilidad del servicio y crearlo.
- **3.3** Configurar el ambiente de desarrollo.
- **3.4** Crear las excepciones y la trazabilidad.
- **3.5** Crear las tablas y sembrar datos.
- **3.6** Listar categorías.
- **3.7** Obtener una categoría.
- **3.8** Crear una categoría.
- **3.9** Actualizar y eliminar una categoría.
- **3.10** Listar productos con su categoría.
- **3.11** Completar el CRUD de productos.
- **3.12** Comprobar salud, trazabilidad y dos instancias.
- **3.13** Documentar y subir el avance.
- **3.14** Producción local con Docker (opcional).

### 3.1 Verificar el punto de partida

```powershell
java --version
javac --version
docker version
git --version
```

Java debe mostrar la versión 21. Si falta, instálala y abre una terminal nueva:

```powershell
winget install --id EclipseAdoptium.Temurin.21.JDK --exact
winget install -e --id Microsoft.VisualStudioCode
```

En macOS: `brew install --cask temurin@21 visual-studio-code`. En Linux usa el paquete `temurin-21-jdk` del repositorio de Adoptium.

Instala las extensiones de Visual Studio Code:

```powershell
code --install-extension vscjava.vscode-java-pack
code --install-extension vmware.vscode-boot-dev-pack
code --install-extension cweijan.vscode-database-client2
```

**Producto del paso:** Java 21, Docker en ejecución, Git y Visual Studio Code con sus extensiones.

**Error frecuente:** `Ctrl+Shift+P` y "Spring" no muestran comandos. El paquete de extensiones está instalado pero deshabilitado: actívalo en el panel de extensiones.

### 3.2 Definir el proyecto, la responsabilidad del servicio y crearlo

Antes de generar código, define el **nombre de tu proyecto**: corto, en minúsculas, sin espacios, tildes ni guiones. Lo usarás durante todo el curso. En la clase es `pagatu`.

**Tabla 4. Dónde se usa el nombre del proyecto**

| Elemento | Patrón | Ejemplo de clase |
|---|---|---|
| Repositorio | `271dist-<campus>-<proyecto>` | `271dist-corp-pagatu` |
| Package | `pe.edu.upeu.<proyecto>.<servicio>` | `pe.edu.upeu.pagatu.catalogo` |
| Artifact Id | `<proyecto>-<servicio>-ms` | `pagatu-catalogo-ms` |
| Base de datos | `<proyecto>_<servicio>_db` | `pagatu_catalogo_db` |
| Contenedor | `<proyecto>-postgres-<servicio>-dev` | `pagatu-postgres-catalogo-dev` |

El nombre del proyecto va en el package para que tus clases no se confundan con las de otro sistema que tenga un servicio con el mismo nombre. Cambiarlo después obliga a mover carpetas y editar todos los archivos.

En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**. Genera el proyecto dentro de la carpeta `services/` de tu repositorio.

**Define la responsabilidad antes de crear el servicio.** Escríbela en una sola frase, y también lo que queda fuera:

```text
pagatu-catalogo-ms administra el catálogo: qué se vende, a qué precio y en qué categoría.
No registra pedidos, clientes ni pagos.
```

**Tabla 5. Funciones y responsabilidad**

| Función propuesta | ¿Va en `catalogo-ms`? | Motivo |
|---|---|---|
| Crear y actualizar productos | Sí | Es administrar el catálogo. |
| Listar productos por categoría | Sí | Es consultar el catálogo. |
| Registrar un pedido | No | Es otra responsabilidad: `orden-ms`. |
| Cobrar un pedido | No | Es otra responsabilidad: `pago-ms`. |

Tres preguntas para comprobarlo: ¿la frase se entiende sin unir dos temas con "y además"? ¿Todas las funciones trabajan sobre datos que son de este servicio? ¿Cambian por la misma razón del negocio? Copia la frase al inicio del `README.md` del servicio.

**Crear el proyecto.** En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**. Genera el proyecto dentro de la carpeta `services/` de tu repositorio.

**Tabla 6. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | 4.1.1, o la versión 4.x estable que ofrezca el asistente |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `pagatu-catalogo-ms` |
| Package name | `pe.edu.upeu.pagatu.catalogo` |
| Packaging | Jar |
| Dependencias | Spring Web, Validation, Lombok, Spring Boot DevTools, SpringDoc OpenAPI WebMvc UI, Spring Boot Actuator, Spring Data JPA, PostgreSQL Driver, Flyway Migration |

Si el asistente genera `spring-boot-starter-webmvc` o varios *starters* de prueba, es lo esperado en Spring Boot 4.

**Agregar `MapStruct`.** No aparece en Spring Initializr: se agrega a mano en el `pom.xml`. Dentro de `<dependencies>`:

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.6.3</version>
</dependency>
```

En el `maven-compiler-plugin` que generó Initializr hay dos bloques `<annotationProcessorPaths>` (compilación y pruebas). En **los dos**, agrega `mapstruct-processor` **después** de `lombok`:

```xml
<annotationProcessorPaths>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </path>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>1.6.3</version>
    </path>
</annotationProcessorPaths>
```

Recarga el proyecto Maven en Visual Studio Code.

El proyecto trae Maven Wrapper: no necesitas instalar Maven. Ejecútalo una primera vez:

```powershell
cd services/pagatu-catalogo-ms
.\mvnw.cmd spring-boot:run
```

En macOS o Linux usa `./mvnw spring-boot:run`.

Debe **fallar** con este mensaje, porque todavía no hay base de datos configurada:

```text
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.
```

**Producto del paso:** proyecto en `services/pagatu-catalogo-ms`, con el nombre del proyecto en el package.

### 3.3 Configurar el ambiente de desarrollo

**`compose-dev.yml`** (en `services/pagatu-catalogo-ms`):

```yaml
name: pagatu-catalogo-dev

services:
  postgres-catalogo-dev:
    image: postgres:16-alpine
    container_name: pagatu-postgres-catalogo-dev
    restart: unless-stopped
    environment:
      POSTGRES_DB: pagatu_catalogo_db
      POSTGRES_USER: pagatu
      POSTGRES_PASSWORD: pagatu
    ports:
      - "15432:5432"
    volumes:
      - pagatu_catalogo_dev_data:/var/lib/postgresql/data

volumes:
  pagatu_catalogo_dev_data:
```

**`src/main/resources/application.yml`** (reemplaza a `application.properties`; elimina ese archivo):

```yaml
spring:
  application:
    name: pagatu-catalogo-ms
  profiles:
    active: dev
```

**`src/main/resources/application-dev.yml`**:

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

Estas claves son de laboratorio. No uses claves reales en el repositorio. Los valores de `quiet-period` y `poll-interval` dan tiempo a que el editor termine de compilar antes de que DevTools reinicie.

Levanta la base de datos y compruébala:

```powershell
docker compose -f compose-dev.yml up -d
docker exec -it pagatu-postgres-catalogo-dev psql -U pagatu -d pagatu_catalogo_db -c "SELECT current_database();"
```

Ejecuta la aplicación y déjala corriendo:

```powershell
.\mvnw.cmd spring-boot:run
```

**Comprueba la recarga en caliente.** Sin detener la aplicación, crea este controlador temporal:

**`controller/SaludoController.java`**

```java
package pe.edu.upeu.pagatu.catalogo.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class SaludoController {

    @GetMapping("/saludo")
    public String saludo() {
        return "pagatu-catalogo-ms activo";
    }
}
```

Al guardar, la terminal muestra que DevTools reinició la aplicación sola (`Restarting due to ... class path change`). Prueba:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/saludo"
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
```

**Producto del paso:** base de datos en Docker, aplicación arrancada en el puerto 8080, `/saludo` respondiendo y salud `UP`.

**Error frecuente:** `Connection refused` al arrancar. La base de datos no está levantada o el puerto no es `15432`.

### 3.4 Crear las excepciones y la trazabilidad

Estas piezas son comunes a todo el servicio: se crean antes que las entidades.

**`exception/ResourceNotFoundException.java`**

```java
package pe.edu.upeu.pagatu.catalogo.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String mensaje) {
        super(mensaje);
    }
}
```

**`exception/GlobalExceptionHandler.java`**

```java
package pe.edu.upeu.pagatu.catalogo.exception;

import java.time.Instant;
import java.util.HashMap;
import java.util.Map;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(ResourceNotFoundException ex) {
        return error(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(MethodArgumentNotValidException ex) {
        return error(HttpStatus.BAD_REQUEST, "Error de validación en los datos enviados");
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<Map<String, Object>> handleConflict(DataIntegrityViolationException ex) {
        return error(HttpStatus.CONFLICT, "El registro está en uso o no cumple las reglas de la base de datos");
    }

    private ResponseEntity<Map<String, Object>> error(HttpStatus status, String mensaje) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", status.value());
        body.put("error", status.getReasonPhrase());
        body.put("message", mensaje);
        return ResponseEntity.status(status).body(body);
    }
}
```

**`filter/CorrelationIdFilter.java`**

```java
package pe.edu.upeu.pagatu.catalogo.filter;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.UUID;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String TRACE_ID_HEADER = "X-Trace-ID";
    public static final String MDC_KEY = "traceId";
    private static final Logger log = LoggerFactory.getLogger(CorrelationIdFilter.class);

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String traceId = request.getHeader(TRACE_ID_HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString();
        }
        try {
            MDC.put(MDC_KEY, traceId);
            response.setHeader(TRACE_ID_HEADER, traceId);
            filterChain.doFilter(request, response);
            log.info("{} {} -> {}", request.getMethod(), request.getRequestURI(), response.getStatus());
        } finally {
            MDC.remove(MDC_KEY);
        }
    }
}
```

**`src/main/resources/logback-spring.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

    <property name="LOG_PATTERN"
              value="%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{traceId}] %-5level %logger{36} - %msg%n"/>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/catalogo.log</file>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/catalogo-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>7</maxHistory>
        </rollingPolicy>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

Detén la aplicación (`Ctrl+C`) y vuelve a ejecutarla para que tome el nuevo formato.

**Producto del paso:** las líneas del registro muestran `[]` al arrancar y, por cada petición, una línea con su identificador entre corchetes, el método, la ruta y el código de respuesta.

### 3.5 Crear las tablas y sembrar datos

Detén la aplicación y reinicia la base de datos vacía, para que Flyway aplique la migración sobre una base limpia:

```powershell
docker compose -f compose-dev.yml down -v
docker compose -f compose-dev.yml up -d
```

**`src/main/resources/db/migration/V1__create_catalogo_tables.sql`**

```sql
CREATE TABLE IF NOT EXISTS categorias (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS productos (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    precio NUMERIC(10,2) NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT true,
    id_categoria BIGINT NOT NULL REFERENCES categorias(id),
    PRIMARY KEY (id)
);
```

**`src/main/resources/db/migration/V2__seed_categorias_productos.sql`**

Las semillas dan datos para consultar antes de programar el registro. No se envían los `id`: los genera la base.

```sql
INSERT INTO categorias (nombre, descripcion) VALUES
    ('Bebidas', 'Jugos y aguas'),
    ('Snacks', 'Galletas y frutos secos'),
    ('Limpieza', 'Articulos de aseo');

INSERT INTO productos (nombre, descripcion, precio, activo, id_categoria) VALUES
    ('Jugo de naranja', 'Botella de 500 ml', 6.50, true, 1),
    ('Galletas de avena', 'Paquete de 6 unidades', 4.20, true, 2),
    ('Detergente', 'Bolsa de 1 kg', 12.90, true, 3);
```

Guarda los dos archivos terminados, ejecuta la aplicación y verifica:

```powershell
docker exec -it pagatu-postgres-catalogo-dev psql -U pagatu -d pagatu_catalogo_db -c "\dt"
docker exec -it pagatu-postgres-catalogo-dev psql -U pagatu -d pagatu_catalogo_db -c "SELECT * FROM categorias;"
```

**Producto del paso:** existen `categorias`, `productos` y `flyway_schema_history`, con tres categorías y tres productos.

**Error frecuente:** `Migration checksum mismatch`. Editaste una migración después de aplicarla. En laboratorio, repite el reinicio con `down -v`; con datos que importan, crea un archivo nuevo con la siguiente versión.

### 3.6 Listar categorías

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** ver desde la API las categorías que ya están en la base. Es el recorrido mínimo por todas las capas.

Antes de escribir: ¿qué capa recibe la petición y cuál consulta la base?

**`entity/Categoria.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "categorias")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "nombre", nullable = false, length = 100)
    private String nombre;

    @Column(name = "descripcion", length = 255)
    private String descripcion;
}
```

**`repository/CategoriaRepository.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.pagatu.catalogo.entity.Categoria;

public interface CategoriaRepository extends JpaRepository<Categoria, Long> {
}
```

**`dto/CategoriaResponse.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.dto;

import lombok.*;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CategoriaResponse {

    private Long id;
    private String nombre;
    private String descripcion;
}
```

**`mapper/CategoriaMapper.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.mapper;

import org.mapstruct.Mapper;
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaResponse;
import pe.edu.upeu.pagatu.catalogo.entity.Categoria;

@Mapper(componentModel = "spring")
public interface CategoriaMapper {

    CategoriaResponse toResponse(Categoria categoria);
}
```

**`service/CategoriaService.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.service;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaResponse;
import pe.edu.upeu.pagatu.catalogo.mapper.CategoriaMapper;
import pe.edu.upeu.pagatu.catalogo.repository.CategoriaRepository;

@Service
@RequiredArgsConstructor
public class CategoriaService {

    private final CategoriaRepository categoriaRepository;
    private final CategoriaMapper categoriaMapper;

    public List<CategoriaResponse> listar() {
        return categoriaRepository.findAll().stream()
                .map(categoriaMapper::toResponse)
                .toList();
    }
}
```

**`controller/CategoriaController.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.controller;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaResponse;
import pe.edu.upeu.pagatu.catalogo.service.CategoriaService;

@RestController
@RequestMapping("/api/v1/categorias")
@RequiredArgsConstructor
public class CategoriaController {

    private final CategoriaService categoriaService;

    @GetMapping
    public List<CategoriaResponse> listar() {
        return categoriaService.listar();
    }
}
```

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/categorias"
```

**Producto del paso:** la respuesta trae las tres categorías sembradas.

**Error frecuente:** `No qualifying bean of type '...CategoriaMapper'`. Falta `mapstruct-processor` en el `pom.xml`. Si ya está, detén la aplicación y vuelve a ejecutarla para que genere la implementación.

**Error frecuente:** `Schema validation: missing column`. El nombre de una columna en la entidad no coincide con la migración.

### 3.7 Obtener una categoría

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** pedir una sola categoría y responder bien cuando no existe.

**`service/CategoriaService.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.pagatu.catalogo.entity.Categoria;
import pe.edu.upeu.pagatu.catalogo.exception.ResourceNotFoundException;
```

Dentro de la clase:

```java
    public CategoriaResponse obtener(Long id) {
        return categoriaMapper.toResponse(buscarOFallar(id));
    }

    private Categoria buscarOFallar(Long id) {
        return categoriaRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Categoria no encontrada: " + id));
    }
```

**`controller/CategoriaController.java`** (agrega)

Dentro de la clase:

```java
    @GetMapping("/{id}")
    public CategoriaResponse obtener(@PathVariable Long id) {
        return categoriaService.obtener(id);
    }
```

**Prueba:**

```powershell
curl.exe -i http://localhost:8080/api/v1/categorias/1
curl.exe -i http://localhost:8080/api/v1/categorias/999
```

**Producto del paso:** `200` con la categoría 1 y `404` con el mensaje "Categoria no encontrada: 999".

### 3.8 Crear una categoría

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** registrar datos sin aceptar peticiones incompletas. La entrada tiene su propio DTO y se valida antes de llegar a la base.

**`dto/CategoriaRequest.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class CategoriaRequest {

    @NotBlank
    @Size(max = 100)
    private String nombre;

    @Size(max = 255)
    private String descripcion;
}
```

**`mapper/CategoriaMapper.java`** (agrega)

El `id` lo pone la base de datos, por eso se ignora de forma explícita.

Arriba, con los otros `import`:

```java
import org.mapstruct.Mapping;
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaRequest;
```

Dentro de la clase:

```java
    @Mapping(target = "id", ignore = true)
    Categoria toEntity(CategoriaRequest request);
```

**`service/CategoriaService.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaRequest;
```

Dentro de la clase:

```java
    public CategoriaResponse crear(CategoriaRequest request) {
        Categoria categoria = categoriaMapper.toEntity(request);
        return categoriaMapper.toResponse(categoriaRepository.save(categoria));
    }
```

**`controller/CategoriaController.java`** (agrega)

Arriba, con los otros `import`:

```java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import pe.edu.upeu.pagatu.catalogo.dto.CategoriaRequest;
```

Dentro de la clase:

```java
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CategoriaResponse crear(@Valid @RequestBody CategoriaRequest request) {
        return categoriaService.crear(request);
    }
```

**Prueba:**

```powershell
$cat = Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/v1/categorias" -ContentType "application/json" -Body '{"nombre":"Lacteos","descripcion":"Leche y derivados"}'
$cat
```

Desde Swagger, envía una categoría sin `nombre`.

**Producto del paso:** `201` al crear y `400` sin nombre.

**Error frecuente:** se guardan categorías sin nombre. Falta `@Valid` junto a `@RequestBody`. Pruébalo: quítalo, envía la petición y vuelve a ponerlo.

### 3.9 Actualizar y eliminar una categoría

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** completar el ciclo de vida del recurso.

**`service/CategoriaService.java`** (agrega)

Dentro de la clase:

```java
    public CategoriaResponse actualizar(Long id, CategoriaRequest request) {
        Categoria categoria = buscarOFallar(id);
        categoria.setNombre(request.getNombre());
        categoria.setDescripcion(request.getDescripcion());
        return categoriaMapper.toResponse(categoriaRepository.save(categoria));
    }

    public void eliminar(Long id) {
        categoriaRepository.delete(buscarOFallar(id));
    }
```

**`controller/CategoriaController.java`** (agrega)

Dentro de la clase:

```java
    @PutMapping("/{id}")
    public CategoriaResponse actualizar(@PathVariable Long id, @Valid @RequestBody CategoriaRequest request) {
        return categoriaService.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        categoriaService.eliminar(id);
    }
```

**Prueba:**

```powershell
Invoke-RestMethod -Method Put -Uri "http://localhost:8080/api/v1/categorias/$($cat.id)" -ContentType "application/json" -Body '{"nombre":"Lacteos","descripcion":"Leche, queso y yogur"}'
curl.exe -i -X DELETE "http://localhost:8080/api/v1/categorias/$($cat.id)"
curl.exe -i -X DELETE http://localhost:8080/api/v1/categorias/1
```

**Producto del paso:** la actualización responde `200`, eliminar la categoría nueva responde `204` y eliminar la categoría 1 responde `409`, porque tiene productos.

### 3.10 Listar productos con su categoría

**Modo: en vivo.** El docente escribe y tú escribes a la par. Aquí está lo nuevo: la relación.

**Necesidad:** quien consume el listado necesita el nombre de la categoría, no solo su número. `Producto` tiene muchos a uno con `Categoria` (`@ManyToOne`), la respuesta incluye la categoría completa y `JOIN FETCH` la trae en una sola consulta; sin él habría una consulta adicional por cada categoría (problema N+1).

**`entity/Producto.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import lombok.*;

@Entity
@Table(name = "productos")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "nombre", nullable = false, length = 100)
    private String nombre;

    @Column(name = "descripcion", length = 255)
    private String descripcion;

    @Column(name = "precio", nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(name = "activo", nullable = false)
    private Boolean activo;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "id_categoria", nullable = false)
    private Categoria categoria;
}
```

**`repository/ProductoRepository.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.repository;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pe.edu.upeu.pagatu.catalogo.entity.Producto;

public interface ProductoRepository extends JpaRepository<Producto, Long> {

    @Query("SELECT p FROM Producto p JOIN FETCH p.categoria")
    List<Producto> findAllConCategoria();
}
```

**`dto/ProductoResponse.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.dto;

import java.math.BigDecimal;
import lombok.*;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ProductoResponse {

    private Long id;
    private String nombre;
    private String descripcion;
    private BigDecimal precio;
    private Boolean activo;
    private CategoriaResponse categoria;
}
```

**`mapper/ProductoMapper.java`** (nuevo)

`uses` indica que la categoría anidada se convierte con `CategoriaMapper`.

```java
package pe.edu.upeu.pagatu.catalogo.mapper;

import org.mapstruct.Mapper;
import pe.edu.upeu.pagatu.catalogo.dto.ProductoResponse;
import pe.edu.upeu.pagatu.catalogo.entity.Producto;

@Mapper(componentModel = "spring", uses = CategoriaMapper.class)
public interface ProductoMapper {

    ProductoResponse toResponse(Producto producto);
}
```

**`service/ProductoService.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.service;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import pe.edu.upeu.pagatu.catalogo.dto.ProductoResponse;
import pe.edu.upeu.pagatu.catalogo.mapper.ProductoMapper;
import pe.edu.upeu.pagatu.catalogo.repository.ProductoRepository;

@Service
@RequiredArgsConstructor
public class ProductoService {

    private final ProductoRepository productoRepository;
    private final ProductoMapper productoMapper;

    public List<ProductoResponse> listar() {
        return productoRepository.findAllConCategoria().stream()
                .map(productoMapper::toResponse)
                .toList();
    }
}
```

**`controller/ProductoController.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.controller;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;
import pe.edu.upeu.pagatu.catalogo.dto.ProductoResponse;
import pe.edu.upeu.pagatu.catalogo.service.ProductoService;

@RestController
@RequestMapping("/api/v1/productos")
@RequiredArgsConstructor
public class ProductoController {

    private final ProductoService productoService;

    @GetMapping
    public List<ProductoResponse> listar() {
        return productoService.listar();
    }
}
```

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos" | ConvertTo-Json -Depth 4
```

Revisa en la terminal el SQL: debe haber **una sola** consulta con `join`.

**Producto del paso:** los productos sembrados, cada uno con su objeto `categoria`.

### 3.11 Completar el CRUD de productos

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña. El docente explica en vivo solo cómo se asigna la categoría.

**Necesidad:** registrar y mantener productos. La petición trae `categoriaId`; el mapper ignora la categoría y el **servicio** la busca y la asigna. Si no existe, responde `404`.

**`dto/ProductoRequest.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.catalogo.dto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;
import java.math.BigDecimal;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class ProductoRequest {

    @NotBlank
    @Size(max = 100)
    private String nombre;

    @Size(max = 255)
    private String descripcion;

    @NotNull
    @DecimalMin(value = "0.0", inclusive = true)
    private BigDecimal precio;

    @NotNull
    private Boolean activo;

    @NotNull
    private Long categoriaId;
}
```

**`mapper/ProductoMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.mapstruct.Mapping;
import pe.edu.upeu.pagatu.catalogo.dto.ProductoRequest;
```

Dentro de la clase:

```java
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "categoria", ignore = true)
    Producto toEntity(ProductoRequest request);
```

**`service/ProductoService.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.pagatu.catalogo.dto.ProductoRequest;
import pe.edu.upeu.pagatu.catalogo.entity.Categoria;
import pe.edu.upeu.pagatu.catalogo.entity.Producto;
import pe.edu.upeu.pagatu.catalogo.exception.ResourceNotFoundException;
import pe.edu.upeu.pagatu.catalogo.repository.CategoriaRepository;
```

Dentro de la clase:

```java
    private final CategoriaRepository categoriaRepository;

    public ProductoResponse obtener(Long id) {
        return productoMapper.toResponse(buscarOFallar(id));
    }

    public ProductoResponse crear(ProductoRequest request) {
        Producto producto = productoMapper.toEntity(request);
        producto.setCategoria(buscarCategoriaOFallar(request.getCategoriaId()));
        return productoMapper.toResponse(productoRepository.save(producto));
    }

    public ProductoResponse actualizar(Long id, ProductoRequest request) {
        Producto producto = buscarOFallar(id);
        producto.setNombre(request.getNombre());
        producto.setDescripcion(request.getDescripcion());
        producto.setPrecio(request.getPrecio());
        producto.setActivo(request.getActivo());
        producto.setCategoria(buscarCategoriaOFallar(request.getCategoriaId()));
        return productoMapper.toResponse(productoRepository.save(producto));
    }

    public void eliminar(Long id) {
        productoRepository.delete(buscarOFallar(id));
    }

    private Producto buscarOFallar(Long id) {
        return productoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Producto no encontrado: " + id));
    }

    private Categoria buscarCategoriaOFallar(Long categoriaId) {
        return categoriaRepository.findById(categoriaId)
                .orElseThrow(() -> new ResourceNotFoundException("Categoria no encontrada: " + categoriaId));
    }
```

**`controller/ProductoController.java`** (agrega)

Arriba, con los otros `import`:

```java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import pe.edu.upeu.pagatu.catalogo.dto.ProductoRequest;
```

Dentro de la clase:

```java
    @GetMapping("/{id}")
    public ProductoResponse obtener(@PathVariable Long id) {
        return productoService.obtener(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProductoResponse crear(@Valid @RequestBody ProductoRequest request) {
        return productoService.crear(request);
    }

    @PutMapping("/{id}")
    public ProductoResponse actualizar(@PathVariable Long id, @Valid @RequestBody ProductoRequest request) {
        return productoService.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
    }
```

**Prueba:**

```powershell
$base = "http://localhost:8080/api/v1/productos"
$body = @{ nombre = "Agua mineral"; descripcion = "Botella de 625 ml"; precio = 2.5; activo = $true; categoriaId = 1 } | ConvertTo-Json
$prod = Invoke-RestMethod -Method Post -Uri $base -ContentType "application/json" -Body $body
Invoke-RestMethod -Uri "$base/$($prod.id)" | ConvertTo-Json -Depth 4
Invoke-RestMethod -Method Put -Uri "$base/$($prod.id)" -ContentType "application/json" -Body $body
curl.exe -i -X DELETE "$base/$($prod.id)"
```

Desde Swagger, prueba un precio negativo (`400`) y `categoriaId` 9999 (`404`).

**Producto del paso:** `201`, `200`, `204`, `400` y `404` según el caso.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega `GET /api/v1/categorias/{id}/productos`.
2. Agrega el campo `stock` a `Producto` con una migración `V3`, sin editar las anteriores.
3. Haz que no se puedan crear dos categorías con el mismo nombre y que responda `409`.

### 3.12 Comprobar salud, trazabilidad y dos instancias

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

```powershell
curl.exe -i -H "X-Trace-ID: clase-s01" http://localhost:8080/actuator/health
```

Resultado: `200` con `"status":"UP"` y la cabecera `X-Trace-ID: clase-s01`. En la terminal de la aplicación (o en `logs/catalogo.log`) busca `[clase-s01]`: es la línea de esa petición.

Revisa también las métricas en `http://localhost:8080/actuator/metrics`.

**Dos instancias.** Con la primera en ejecución, abre otra terminal en la carpeta del servicio:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"
```

En macOS o Linux: `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8081`.

```powershell
Invoke-RestMethod -Uri "http://localhost:8081/saludo"
Invoke-RestMethod -Uri "http://localhost:8081/api/v1/productos"
```

**Producto del paso:** las dos instancias devuelven los mismos productos, porque comparten la base de datos y no guardan estado propio.

**Error frecuente:** `Port 8080 was already in use`. La primera instancia sigue en ese puerto: levanta la segunda en 8081.

### 3.13 Documentar y subir el avance

Crea `services/pagatu-catalogo-ms/README.md` con: responsabilidad del servicio, requisitos, cómo levantar la base de datos y la aplicación, tabla de endpoints y cómo comprobar la salud.

Verifica que `target/`, `logs/` y `.env` estén en `.gitignore` y sube el avance:

```powershell
git add .
git commit -m "S1: servicio base pagatu-catalogo-ms"
git tag s01
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con el servicio, su `README.md` y la etiqueta `s01`.

### 3.14 Producción local con Docker (opcional)

No es necesaria para lograr la sesión. En producción local la aplicación también corre en un contenedor.

**`Dockerfile`** (en la carpeta del servicio):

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

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**`.env`** (no se sube; publica una copia como `.env.example`):

```env
SPRING_PROFILES_ACTIVE=prod
DB_NAME=pagatu_catalogo_db
DB_USER=pagatu
DB_PASS=pagatu
```

**`src/main/resources/application-prod.yml`**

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

**`compose.yml`**

```yaml
name: pagatu-catalogo-prod

services:
  postgres-catalogo:
    image: postgres:16-alpine
    container_name: pagatu-postgres-catalogo
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASS}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s
    volumes:
      - pagatu_catalogo_data:/var/lib/postgresql/data
    ports:
      - "25432:5432"
    networks:
      - pagatu-catalogo-int

  pagatu-catalogo-ms:
    build: .
    restart: unless-stopped
    depends_on:
      postgres-catalogo:
        condition: service_healthy
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE}
      DB_HOST: pagatu-postgres-catalogo
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASS: ${DB_PASS}
    volumes:
      - ./logs:/app/logs
    networks:
      - pagatu-catalogo-int

volumes:
  pagatu_catalogo_data:

networks:
  pagatu-catalogo-int:
    name: pagatu-catalogo-int
```

Levanta dos instancias y comprueba la salud desde la red de Docker, porque el servicio no publica puerto en tu equipo:

```powershell
docker compose up -d --build --scale pagatu-catalogo-ms=2
docker compose ps
docker run --rm --network pagatu-catalogo-int curlimages/curl:8.10.1 -s http://pagatu-catalogo-ms:8080/actuator/health
docker compose down
```

**Producto del paso:** respuesta `{"status":"UP"}` desde la red Docker.

**Evidencia de aprendizaje:** servicio ejecutando en desarrollo con dos instancias, tablas creadas por Flyway, pruebas con códigos `201`, `400`, `404` y `409`, salud `UP`, identificador de traza en el registro y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Replica el patrón del servicio base en **otro recurso, en el proyecto de tu equipo**, y documenta sus endpoints principales.

1. Con el nombre de proyecto de tu equipo, escribe en una frase la responsabilidad del servicio y lo que no hace; luego elige un recurso de tu dominio y créale su propio microservicio, con su base de datos y un puerto de base de datos distinto.
2. Implementa el CRUD con migración, validación, errores uniformes y trazabilidad.
3. Pruébalo con casos de éxito y de error, y con dos instancias.
4. Documenta el servicio en su `README.md`.

### 4.2 Propósito

Demostrar que puedes construir el servicio base sin seguir la guía paso a paso, sobre un problema propio.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S01_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué tu servicio puede ejecutarse en dos instancias? ¿Qué cambio en el código haría que dejaran de responder igual?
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
- El `README.md` declara la responsabilidad única del servicio y lo que queda fuera.
- El nombre del proyecto del equipo aparece en el package, el Artifact Id, la base de datos y el repositorio.
- El servicio propio arranca desde cero siguiendo su `README.md`.
- Las tablas se crean con una migración versionada.
- Hay evidencia de al menos un caso de éxito y dos de error.
- Se ven dos instancias respondiendo en puertos distintos.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Cuál es la responsabilidad de tu servicio y qué función dejaste fuera por pertenecer a otro?
2. ¿Por qué el controlador no usa directamente el repositorio?
3. ¿Qué diferencia hay entre un `400`, un `404` y un `409` en tu servicio?
4. ¿Qué pasaría si dos servicios compartieran las mismas tablas?
5. ¿Para qué sirve el identificador de traza cuando hay varios servicios?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Servicio REST funcional y persistente* | 25 | CRUD completo, con migración y datos que persisten. | CRUD con una operación o la migración incompleta. | Funciona solo en parte o sin persistencia verificable. | No funciona. | |
| 2. Validación, errores y observabilidad* | 25 | Errores uniformes, salud y traza verificados. | Falta uno de los tres. | Falta evidencia de dos. | Sin evidencia. | |
| 3. Ejecución reproducible, múltiples instancias y documentación* | 25 | Se reproduce con el `README.md` y hay dos instancias. | Reproducible con vacíos menores. | Solo una instancia o documentación insuficiente. | No se puede reproducir. | |
| 4. Comprensión de la arquitectura del servicio* | 25 | Explica capas y decisiones con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** construiste un servicio con una sola responsabilidad, capas claras, datos propios, errores uniformes y capacidad de ejecutarse en varias instancias.

**Dinámica participativa:** en parejas, uno provoca un error y el otro lo ubica usando solo el identificador de traza.

**Metacognición:** ¿en qué paso te trabaste y cómo lo resolviste?

**Proyección:** hoy la configuración vive dentro del servicio. En la siguiente sesión la sacarás a un servidor de configuración.

## Bibliografía

- Flyway. (s. f.). *Documentation*. Redgate. https://documentation.red-gate.com/flyway
- PostgreSQL Global Development Group. (s. f.). *PostgreSQL 16 documentation*. https://www.postgresql.org/docs/16/
- Spring. (s. f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/
- Spring. (s. f.). *Spring Data JPA reference documentation*. https://docs.spring.io/spring-data/jpa/reference/
