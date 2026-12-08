# S3 - Registro, descubrimiento y ejecución concurrente de servicios

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un servicio que corre en varias copias deja de tener una sola dirección. Las copias aparecen cuando sube la demanda, desaparecen cuando una falla y cambian de lugar en cada despliegue. Si cada cliente guarda la lista de direcciones a mano, esa lista queda vieja en minutos. En esta sesión cada copia de un servicio anuncia por sí misma dónde está, y quien la necesita la encuentra preguntando por su nombre.

### 1.2 Índice

1. Registro de servicios.
2. Descubrimiento de servicios.
3. Ejecución concurrente de instancias.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Registrar y verificar** varias instancias de un servicio que se anuncian solas y se localizan por su nombre lógico.

### 1.4 Producto de sesión

`pagatu-eureka` (Eureka Server) en `infra/pagatu-eureka`, con su configuración en `config-repo`, y `pagatu-catalogo-ms` registrado como cliente con dos instancias `UP` en el panel de Eureka, consultables por su nombre lógico en la API de Eureka.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar cómo se levantó la segunda instancia en S1 y cómo un servicio lee su configuración de `pagatu-config` en S2. | Guías S1 y S2. |
| Clase presencial | El docente construye en vivo el servidor de registro y conecta la primera instancia; cada estudiante lo replica, agrega la segunda instancia y provoca la caída de una para ver cómo sale del registro. | Pasos 3.1 a 3.8 de esta guía (3.9 es opcional). |
| Evaluación formativa | Revisión del panel con dos instancias y de una instancia retirada al detenerla. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la lista de direcciones que nadie actualizó

En la tienda en línea (caso hipotético), el servicio de pedidos llama al catálogo usando una lista de tres direcciones escrita en su configuración. Una noche se agregan dos copias más del catálogo para la campaña, pero nadie actualiza la lista: las copias nuevas reciben cero tráfico mientras las tres antiguas se saturan. A la mañana siguiente se retira una copia antigua y su dirección sigue en la lista: uno de cada tres pedidos falla al consultar precios.

**Activación de conocimientos previos**

En S1 levantaste una segunda instancia en el puerto 8081. ¿Cómo sabría otro servicio que esa instancia existe?

**Comprensión**

¿Qué información tendría que publicar cada copia del catálogo, y dónde, para que el servicio de pedidos nunca dependa de una lista escrita a mano?

### 1.7 Ubicación en el curso

- Unidad: U1 - Sistema distribuido base orientado a producción.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido base funcional, configurable y preparado para múltiples instancias.
- Avance del producto en esta sesión: instancias que se registran solas y se encuentran por nombre.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Servicio base"] --> B["S2: Configuración centralizada"] --> C["S3: Descubrimiento e instancias"] --> D["S4: Gateway y balanceo"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Registro y descubrimiento en desarrollo**

```mermaid
flowchart TB
    CS["pagatu-config<br/>18888"]
    EU["pagatu-eureka<br/>18761"]
    I1["pagatu-catalogo-ms<br/>instancia 8080"]
    I2["pagatu-catalogo-ms<br/>instancia 8081"]
    CL["Cliente: navegador o consola"]
    EU -->|su configuración| CS
    I1 -->|su configuración| CS
    I2 -->|su configuración| CS
    I1 -->|"se registra y envía latidos"| EU
    I2 -->|"se registra y envía latidos"| EU
    CL -->|"¿dónde está PAGATU-CATALOGO-MS?"| EU
```

Lectura del diagrama: `pagatu-eureka` también pide su configuración a `pagatu-config`. Cada instancia del catálogo se registra al arrancar y envía un latido periódico. Quien necesita al catálogo le pregunta a Eureka por su nombre y recibe las direcciones vivas.

### 2.2 Registro de servicios

Un **registro de servicios** (*Service Registry*) es una base de datos de las ubicaciones de red de todas las instancias en ejecución. Cada instancia se **registra a sí misma** al arrancar (*self-registration*): publica su nombre lógico, su dirección y su puerto. Luego envía un **latido** (*heartbeat*) periódico. Si los latidos dejan de llegar, el registro la retira sin que nadie intervenga. El registro no sale a buscar servicios: solo recibe lo que cada instancia le anuncia.

**Figura 3. Patrón de registro de servicios**

```mermaid
flowchart TB
    R["Registro de servicios"]
    X["Servicio X"] -->|"1. se registra"| R
    Y["Servicio Y"] -->|"1. se registra"| R
    Y -->|"2. pregunta por X"| R
    Y -->|"3. llama directo"| X
```

*Nota.* Adaptado de *Service Registry*, por SACAViX, 2026, SACAViX System Design (https://systemdesign.sacavix.com/patterns).

En el proyecto, el registro es `pagatu-eureka`, construido con Spring Cloud Netflix Eureka Server. El propio registro no se registra en sí mismo.

**Tabla 2. Lo que aporta y lo que cuesta el registro**

| Aporta | Cuesta |
|---|---|
| Ninguna dirección escrita a mano. | Es otro componente crítico: sin él, un cliente nuevo no encuentra a nadie. |
| Las instancias caídas salen solas. | Entre la caída y la salida pasan algunos segundos en los que la instancia todavía aparece. |

### 2.3 Descubrimiento de servicios

El **descubrimiento** es la capacidad de obtener una instancia viva preguntando solo por el nombre lógico. En Spring, ese nombre es `spring.application.name`, el mismo que ya usa `pagatu-config` desde S2: un solo nombre identifica al servicio ante la configuración y ante el registro.

Hay dos formas de hacerlo:

- **En el cliente** (*client-side discovery*): el propio cliente consulta el registro, recibe la lista y elige una instancia. Es lo que verás hoy consultando la API de Eureka, y lo que hará `pagatu-orden-ms` en S6.
- **En el servidor** (*server-side discovery*): el cliente llama siempre a un punto único, y ese punto consulta el registro y reenvía. Es lo que hará el Gateway en S4.

### 2.4 Ejecución concurrente de instancias

La **ejecución concurrente** es tener varias instancias del mismo servicio funcionando a la vez, todas bajo el mismo nombre lógico. Cada una necesita un identificador propio en el registro (`instance-id`); si dos se registran con el mismo, Eureka las trata como una sola.

**Tabla 3. Cómo se identifica cada instancia**

| Ambiente | Puerto | `instance-id` |
|---|---|---|
| Desarrollo | Fijo y distinto por instancia: `8080`, `8081` | `pagatu-catalogo-ms:8080` |
| Producción local | El mismo `8080` dentro de cada contenedor | `pagatu-catalogo-ms:<valor aleatorio>` |

En desarrollo, las instancias comparten tu equipo y necesitan puertos distintos. En producción local cada réplica tiene su propio contenedor, por eso todas usan `8080` y el identificador se distingue con un valor aleatorio.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-eureka` y registro de dos instancias de `pagatu-catalogo-ms` (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar el registro que usarán el Gateway y todos los servicios que se comuniquen entre sí.

**Orientaciones metodológicas:** necesitarás varias terminales abiertas a la vez; ponles nombre (config, eureka, catálogo 8080, catálogo 8081). Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Las pruebas están en PowerShell; en macOS o Linux usa `curl`.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear `pagatu-eureka`.
- **3.3** Configurar el registro desde `config-repo`.
- **3.4** Probar el registro vacío.
- **3.5** Registrar `pagatu-catalogo-ms`.
- **3.6** Registrar una segunda instancia.
- **3.7** Descubrir instancias por nombre y retirar una.
- **3.8** Documentar y subir el avance.
- **3.9** Producción local con Docker (opcional).

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S2, no desde su propio avance individual.

```powershell
git clone --branch s02 https://github.com/upeu271/271dist-corp-pagatu.git
```

Terminal **config**:

```powershell
cd 271dist-corp-pagatu/infra/pagatu-config
.\mvnw.cmd spring-boot:run
```

Terminal **catálogo 8080**:

```powershell
cd 271dist-corp-pagatu/services/pagatu-catalogo-ms
docker compose -f compose-dev.yml up -d
.\mvnw.cmd spring-boot:run
```

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
```

**Producto del paso:** `pagatu-config` en ejecución y `pagatu-catalogo-ms` respondiendo `UP` con su configuración externa. Detén el catálogo (`Ctrl+C`); `pagatu-config` sigue corriendo.

### 3.2 Crear `pagatu-eureka`

En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**, y genera el proyecto dentro de `infra/`.

**Tabla 4. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | La misma versión 4.x de `pagatu-config` |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `pagatu-eureka` |
| Package name | `pe.edu.upeu.pagatu.eureka` |
| Packaging | Jar |
| Dependencias | Eureka Server, Config Client, Spring Boot Actuator, Spring Boot DevTools |

Revisa en el `pom.xml` que `spring-cloud.version` sea de la línea `2025.1.x`.

**`PagatuEurekaApplication.java`**

```java
package pe.edu.upeu.pagatu.eureka;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class PagatuEurekaApplication {

    public static void main(String[] args) {
        SpringApplication.run(PagatuEurekaApplication.class, args);
    }
}
```

**`src/main/resources/application.yml`** (reemplaza a `application.properties`; elimina ese archivo):

```yaml
spring:
  application:
    name: pagatu-eureka
  profiles:
    active: dev
  config:
    import: "optional:configserver:${CONFIG_SERVER_URL:http://localhost:18888}"
```

El registro es un componente más del sistema: también lee su configuración de `pagatu-config`.

**Producto del paso:** proyecto `infra/pagatu-eureka` con `@EnableEurekaServer` y su configuración apuntando a `pagatu-config`.

### 3.3 Configurar el registro desde `config-repo`

**`infra/pagatu-config/config-repo/pagatu-eureka-dev.yml`**

```yaml
server:
  port: 18761

eureka:
  server:
    enable-self-preservation: false
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://localhost:18761/eureka/

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

**`infra/pagatu-config/config-repo/pagatu-eureka-prod.yml`**

```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://pagatu-eureka:8761/eureka/

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: never
```

`register-with-eureka` y `fetch-registry` en `false` evitan que el registro se registre a sí mismo como cliente.

La **autopreservación** (*self-preservation*) protege contra una falla de red: si llegan menos latidos de los esperados, Eureka deja de retirar instancias. Con una o dos instancias casi siempre se activa sin motivo, y las instancias detenidas se quedan en el panel como `UP`. Por eso se apaga solo en desarrollo; en producción se deja activa.

**Producto del paso:** archivos `pagatu-eureka-dev.yml` y `pagatu-eureka-prod.yml` en `config-repo`.

### 3.4 Probar el registro vacío

Terminal **eureka**:

```powershell
cd infra/pagatu-eureka
.\mvnw.cmd spring-boot:run
```

```powershell
Invoke-RestMethod -Uri "http://localhost:18761/actuator/health"
```

Abre el panel en `http://localhost:18761`.

**Producto del paso:** el panel carga en el puerto `18761` con la sección *Instances currently registered with Eureka* vacía, y un aviso de que la autopreservación está apagada. Ese aviso es informativo, no un error.

**Error frecuente:** Eureka arranca en el puerto `8080`. No recibió su configuración: `pagatu-config` está detenido o el archivo no se llama `pagatu-eureka-dev.yml`.

### 3.5 Registrar `pagatu-catalogo-ms`

**`services/pagatu-catalogo-ms/pom.xml`** (agrega; el BOM de Spring Cloud ya está desde S2):

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**`config-repo/pagatu-catalogo-ms-dev.yml`** (agrega al final):

```yaml
eureka:
  instance:
    hostname: localhost
    instance-id: ${spring.application.name}:${server.port}
  client:
    service-url:
      defaultZone: http://localhost:18761/eureka
```

**`config-repo/pagatu-catalogo-ms-prod.yml`** (agrega al final):

```yaml
eureka:
  instance:
    instance-id: ${spring.application.name}:${random.value}
  client:
    service-url:
      defaultZone: http://pagatu-eureka:8761/eureka
```

En la terminal **catálogo 8080**:

```powershell
.\mvnw.cmd spring-boot:run
```

Refresca el panel de Eureka.

**Producto del paso:** `PAGATU-CATALOGO-MS` aparece con estado `UP` y la instancia `pagatu-catalogo-ms:8080`.

**Error frecuente:** el servicio arranca pero no aparece en el panel. Falta la dependencia de Eureka Client o el servicio se levantó antes de agregar la configuración de `eureka` en `config-repo`: reinícialo.

### 3.6 Registrar una segunda instancia

Terminal **catálogo 8081**:

```powershell
cd services/pagatu-catalogo-ms
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"
```

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/categorias"
Invoke-RestMethod -Uri "http://localhost:8081/api/v1/categorias"
```

**Producto del paso:** el panel muestra dos instancias de `PAGATU-CATALOGO-MS` (`:8080` y `:8081`), las dos `UP`, y ambas responden las mismas categorías.

**Error frecuente:** `Port 8080 was already in use`. Falta el argumento `--server.port=8081`: sin él, la segunda instancia toma el puerto fijo de `config-repo`.

### 3.7 Descubrir instancias por nombre y retirar una

**Necesidad:** comprobar que basta el nombre lógico para obtener las direcciones vivas, como lo hará un cliente del registro.

```powershell
$apps = Invoke-RestMethod -Uri "http://localhost:18761/eureka/apps/PAGATU-CATALOGO-MS" -Headers @{ Accept = "application/json" }
$apps.application.instance | Select-Object instanceId, hostName, @{n="port";e={$_.port.'$'}}, status
```

La respuesta trae una fila por instancia, con su dirección y su puerto. Ningún dato se escribió a mano: lo publicó cada instancia.

Ahora detén la instancia 8081 con `Ctrl+C` y repite la consulta cada 15 segundos.

**Producto del paso:** primero dos instancias `UP`; después de detener la 8081, solo queda `pagatu-catalogo-ms:8080`, tanto en la consulta como en el panel.

Si la instancia alcanza a avisar su salida al apagarse, el registro la quita de inmediato. Si se cae sin avisar, Eureka la retira cuando vence su último latido; por defecto eso puede tardar hasta 90 segundos, más lo que tarde en refrescarse el panel.

**Reto para quien termina antes** (no está resuelto en la guía): levanta una tercera instancia en el puerto 8082 y cierra su terminal sin `Ctrl+C`. Mide cuánto tarda en desaparecer del panel.

### 3.8 Documentar y subir el avance

Crea `infra/pagatu-eureka/README.md` con qué hace el registro, cómo ejecutarlo y el orden de arranque: `pagatu-config`, `pagatu-eureka` y luego los servicios. Actualiza el `README.md` de `pagatu-catalogo-ms` con cómo levantar una segunda instancia.

```powershell
git add .
git commit -m "S3: registro y descubrimiento con pagatu-eureka"
git tag s03
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `infra/pagatu-eureka`, la configuración nueva y la etiqueta `s03`.

### 3.9 Producción local con Docker (opcional)

No es necesaria para lograr la sesión. Crea `infra/pagatu-eureka/Dockerfile` con el mismo contenido que el de `pagatu-config`, cambiando `EXPOSE 8888` por `EXPOSE 8761`.

**`infra/compose.yml`** (agrega un `healthcheck` a `pagatu-config` y el servicio `pagatu-eureka`):

```yaml
  pagatu-config:
    # ...lo de S2
    healthcheck:
      test: ["CMD-SHELL", "bash -c '</dev/tcp/localhost/8888' || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 10s

  pagatu-eureka:
    build: ./pagatu-eureka
    container_name: pagatu-eureka-prod
    restart: unless-stopped
    ports:
      - "28761:8761"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      CONFIG_SERVER_URL: http://pagatu-config:8888
    depends_on:
      pagatu-config:
        condition: service_healthy
    networks:
      - pagatu-prod-net
```

Sin el `healthcheck`, ambos contenedores arrancan a la vez. Como la importación es `optional:`, Eureka no falla si `pagatu-config` aún no responde: arranca con valores por defecto, en otro puerto. La imagen `eclipse-temurin:21-jre` no trae `curl`, por eso la prueba abre una conexión TCP con `bash`.

```powershell
cd infra
docker compose up -d --build
cd ../services/pagatu-catalogo-ms
docker compose up -d --build --scale pagatu-catalogo-ms=2
```

Abre `http://localhost:28761`.

**Producto del paso:** el panel de producción muestra dos instancias de `PAGATU-CATALOGO-MS` con identificadores aleatorios distintos.

**Error frecuente:** después de agregar el `healthcheck`, `docker compose up -d` deja corriendo el `pagatu-config` anterior. Fuerza su recreación con `docker compose up -d --force-recreate pagatu-config pagatu-eureka`.

**Evidencia de aprendizaje:** `pagatu-eureka` en ejecución con su configuración externa, dos instancias de `pagatu-catalogo-ms` registradas y consultadas por nombre, una instancia retirada al detenerla y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Registra **el servicio propio de tu equipo** en el registro y demuestra que se ejecuta en varias instancias.

1. Convierte en cliente de Eureka el servicio que configuraste en S2, con su `instance-id` para desarrollo y para producción.
2. Levanta dos instancias del servicio propio junto a las de `pagatu-catalogo-ms`.
3. Consulta las instancias de tu servicio por su nombre lógico en la API de Eureka.
4. Detén una instancia y documenta cuánto tarda en salir del registro, con `Ctrl+C` y cerrando la terminal.

### 4.2 Propósito

Demostrar que un servicio propio se anuncia y se encuentra por nombre, sin direcciones escritas a mano.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S03_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Cuánto tardó tu instancia en salir del registro en cada caso y qué explica la diferencia (o la ausencia de diferencia)?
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
- El servicio propio aparece registrado con su nombre lógico y dos instancias `UP`.
- Hay evidencia de la consulta por nombre en la API de Eureka con las direcciones de ambas instancias.
- Hay evidencia de una instancia retirada del registro y del tiempo que tomó en los dos casos.
- La configuración de Eureka del servicio propio vive en `config-repo`, no en el código.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Quién avisa al registro que una instancia existe: la instancia o el registro?
2. ¿Qué pasa en el registro cuando una instancia deja de enviar latidos?
3. ¿Por qué en producción el `instance-id` lleva un valor aleatorio y en desarrollo no?
4. ¿Qué es la autopreservación y por qué la apagaste solo en desarrollo?
5. ¿Qué diferencia hay entre descubrir en el cliente y descubrir en el servidor?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Registro de servicios operativo* | 25 | Registro con configuración externa y servicio propio registrado. | Registro funcional con configuración local. | Registro sin el servicio propio. | No funciona. | |
| 2. Múltiples instancias registradas* | 25 | Dos instancias `UP` del servicio propio, con identificadores distintos. | Dos instancias con evidencia parcial. | Una sola instancia. | Sin evidencia. | |
| 3. Descubrimiento y retiro de instancias* | 25 | Consulta por nombre y retiro medido en los dos casos. | Consulta por nombre y retiro en un caso. | Solo el panel, sin consulta por nombre. | Sin evidencia. | |
| 4. Comprensión del registro y descubrimiento* | 25 | Explica registro, latidos, autopreservación y tipos de descubrimiento con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** cada instancia se anuncia sola en `pagatu-eureka`, se encuentra por su nombre y sale del registro cuando deja de responder.

**Dinámica participativa:** el docente detiene instancias de distintas formas y el grupo predice qué mostrará el panel y en cuánto tiempo.

**Metacognición:** ¿qué terminal te confundió más al tener varios componentes a la vez, y cómo lo ordenaste?

**Proyección:** hoy el cliente todavía elige el puerto de la instancia. En la siguiente sesión un Gateway será la única puerta de entrada y repartirá las peticiones entre las instancias registradas.

## Bibliografía

- SACAViX. (2026). *Catálogo de patrones*. SACAViX System Design. https://systemdesign.sacavix.com/patterns
- Spring. (s. f.). *Spring Cloud Netflix reference documentation*. https://docs.spring.io/spring-cloud-netflix/reference/
- Spring. (s. f.). *Spring Cloud Config reference documentation*. https://docs.spring.io/spring-cloud-config/reference/
