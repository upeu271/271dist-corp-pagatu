# S7 - Seguridad distribuida y control de acceso

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

En un sistema con un solo programa, la seguridad vive en un lugar. En un sistema distribuido, cada petición atraviesa varios servicios y cada uno debe saber quién la hizo y qué puede hacer, sin pedirle la contraseña al usuario otra vez ni guardar sesiones propias. En esta sesión la identidad la emite un servidor especializado, la entrada del sistema decide qué rutas puede usar cada rol y cada servicio confía en una credencial firmada que viaja con la petición.

### 1.2 Índice

1. Seguridad en un sistema distribuido.
2. Token firmado y servidor de identidad.
3. Autorización por roles en el punto único de acceso.
4. Identidad del usuario dentro de cada servicio.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y verificar** la autenticación y la autorización de un sistema distribuido, protegiendo sus rutas según el rol y los datos según el usuario.

### 1.4 Producto de sesión

`Keycloak` 26 en Docker con el realm `pagatu` importado (roles `CLIENTE` y `ADMIN`, clientes `pagatu-frontend` y `pagatu-pruebas`, usuarios semilla); `pagatu-gateway` como servidor de recursos OAuth2 que valida el JWT y autoriza por rol cada ruta; `pagatu-orden-ms` que valida el mismo token y toma `idCliente` del `sub`, de modo que cada cliente solo ve sus propias órdenes.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar lo que ya sabes de Keycloak por LP2: realm, cliente, usuario, rol y token. Revisar quién crea hoy una orden en `pagatu` y con qué `idCliente`. | Guía S6 y esta guía. |
| Clase presencial | El docente levanta Keycloak con el realm del proyecto y protege el Gateway; cada estudiante lo replica, protege `pagatu-orden-ms` y prueba accesos permitidos y denegados con tres usuarios. | Pasos 3.1 a 3.7 de esta guía. |
| Evaluación formativa | Revisión de la matriz de accesos (`401`, `403`, `200`/`201`) y de órdenes aisladas por usuario. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el número de cliente que cualquiera podía cambiar

En la tienda en línea (caso hipotético), la aplicación envía el número de cliente dentro de cada pedido. Un usuario curioso cambia ese número en la petición y obtiene el historial de compras de otra persona, con su dirección. Al revisar, el equipo descubre que además cualquiera podía crear productos llamando directo a la API, porque solo la pantalla de administración ocultaba el botón.

**Activación de conocimientos previos**

En S6 creaste órdenes enviando `idCliente` en la petición. ¿Qué impedía enviar el de otra persona?

**Comprensión**

¿De dónde debería sacar el servicio de pedidos la identidad del cliente para que nadie pueda cambiarla desde la petición?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: rutas protegidas por rol y órdenes aisladas por usuario.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Seguridad distribuida en desarrollo**

```mermaid
flowchart TB
    CL["Cliente: consola"] -->|"1. usuario y clave"| KC["Keycloak<br/>realm pagatu<br/>18180"]
    KC -->|"2. token firmado"| CL
    CL -->|"3. petición + Authorization: Bearer"| GW["pagatu-gateway<br/>valida firma y rol"]
    GW -->|"4. reenvía con el mismo token"| OR["pagatu-orden-ms<br/>valida firma, usa sub"]
    GW --> CAT["pagatu-catalogo-ms"]
    GW -. "claves públicas" .-> KC
    OR -. "claves públicas" .-> KC
    KC --> KDB[("PostgreSQL de Keycloak")]
```

Lectura del diagrama: el usuario se autentica una sola vez ante Keycloak y recibe un token. Cada petición lleva ese token. El Gateway comprueba la firma con las claves públicas de Keycloak y decide si el rol puede usar la ruta. `pagatu-orden-ms` vuelve a validar el token y toma de él quién es el cliente. Ningún servicio guarda contraseñas ni sesiones.

### 2.2 Seguridad en un sistema distribuido

La **autenticación** responde quién hace la petición; la **autorización**, qué puede hacer. En un monolito ambas se resuelven con una sesión en memoria. En un sistema distribuido eso no escala: las peticiones pasan por varios servicios y varias instancias, y ninguna comparte memoria con las otras.

La solución es separar responsabilidades:

**Tabla 2. Quién hace qué en la seguridad del sistema**

| Componente | Responsabilidad | No hace |
|---|---|---|
| Keycloak | Autentica usuarios y emite tokens firmados con sus roles. | No conoce las rutas ni los datos del negocio. |
| `pagatu-gateway` | Rechaza tokens inválidos y autoriza cada ruta según el rol. | No guarda contraseñas ni sesiones. |
| `pagatu-orden-ms` | Valida el token otra vez y aplica reglas sobre los datos del usuario. | No decide qué rol entra a qué ruta. |

Que el servicio valide el token aunque el Gateway ya lo hizo es **defensa en profundidad**: si alguien llega al servicio sin pasar por el Gateway, igual necesita un token válido.

### 2.3 Token firmado y servidor de identidad

Un **JWT** (JSON Web Token) es un texto en tres partes separadas por puntos: cabecera, contenido (*claims*) y firma. El servidor de identidad firma con su clave privada; cualquiera puede verificar la firma con la clave pública, que el servidor publica. Si alguien cambia un solo carácter del contenido, la firma deja de coincidir.

**OAuth2** es el estándar que define cómo se obtienen y usan esos tokens, y **OpenID Connect** agrega la identidad del usuario. Keycloak implementa ambos; lo configuraste desde cero en LP2. Aquí se levanta con el realm del proyecto ya definido en un archivo.

**Tabla 3. Datos del token que usa `pagatu`**

| Claim | Contenido | Quién lo usa |
|---|---|---|
| `iss` | Dirección del realm que emitió el token. | Gateway y servicios, para aceptar solo tokens de su realm. |
| `exp` | Momento en que el token vence. | Gateway y servicios, para rechazar tokens vencidos. |
| `sub` | Identificador único del usuario, generado por Keycloak. | `pagatu-orden-ms`, como `idCliente`. |
| `realm_access.roles` | Roles del usuario en el realm. | Gateway, para autorizar rutas. |

`sub` reemplaza al número de cliente que llegaba en la petición: lo genera Keycloak, es único y viaja firmado, así que el usuario no puede cambiarlo.

**Tabla 4. Clientes del realm `pagatu`**

| Cliente | Tipo | Para qué |
|---|---|---|
| `pagatu-frontend` | Público, Authorization Code con PKCE (S256) | La aplicación Angular de S11. |
| `pagatu-pruebas` | Público, solo *Direct access grants* | Pedir tokens desde la consola en el laboratorio. No se usa en producción. |

### 2.4 Autorización por roles en el punto único de acceso

El **control de acceso basado en roles** (RBAC, *Role-Based Access Control*) asigna permisos a roles, y roles a usuarios. Como todo el tráfico entra por el Gateway, ahí se escribe la tabla de acceso de todo el sistema en un solo lugar.

**Tabla 5. Matriz de acceso del sistema**

| Ruta | Sin token | `CLIENTE` | `ADMIN` |
|---|---|---|---|
| `GET /api/v1/productos/**`, `GET /api/v1/categorias/**` | Permitido | Permitido | Permitido |
| `POST`, `PUT`, `DELETE` de productos y categorías | `401` | `403` | Permitido |
| `/api/v1/ordenes/**` | `401` | Permitido | Permitido |

`401 Unauthorized` significa "no sé quién eres": falta el token o no es válido. `403 Forbidden` significa "sé quién eres, pero no puedes": el token es válido y el rol no alcanza.

Spring Security espera los roles con el prefijo `ROLE_`. Keycloak los entrega en `realm_access.roles` sin prefijo, por eso el Gateway necesita un conversor que los lea y los adapte.

### 2.5 Identidad del usuario dentro de cada servicio

El rol decide a qué rutas entra un usuario; la **propiedad de los datos** decide qué registros ve. Dos clientes con el mismo rol entran a `/api/v1/ordenes`, pero cada uno solo debe ver las suyas. Esa regla vive en el servicio, porque solo él conoce sus datos: `pagatu-orden-ms` guarda el `sub` al crear la orden y filtra por él al consultarla.

Pedir la orden de otra persona responde `404`, no `403`: así el servicio no confirma que esa orden exista.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** integración guiada de Keycloak con el Gateway y con `pagatu-orden-ms` (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar la identidad y los permisos resueltos para todo el sistema, antes de que se sumen la mensajería y el cliente web.

**Orientaciones metodológicas:** cada paso de protección se comprueba con dos peticiones: una que debe pasar y otra que debe rechazarse. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Las pruebas están en PowerShell.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Levantar Keycloak con el realm del proyecto.
- **3.3** Obtener e inspeccionar un token.
- **3.4** Convertir el Gateway en servidor de recursos.
- **3.5** Proteger `pagatu-orden-ms` y tomar el cliente del token.
- **3.6** Comprobar que cada cliente ve solo sus órdenes.
- **3.7** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S6, no desde su propio avance individual.

```powershell
git clone --branch s06 https://github.com/upeu271/271dist-corp-pagatu.git
```

Levanta `pagatu-config`, `pagatu-eureka`, `pagatu-catalogo-ms`, `pagatu-orden-ms` (con sus bases de datos) y `pagatu-gateway`.

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:18080/api/v1/categorias" -ContentType "application/json" -Body '{"nombre":"Prueba"}'
```

**Producto del paso:** cualquiera, sin identificarse, crea una categoría. Es el problema que resuelve la sesión.

### 3.2 Levantar Keycloak con el realm del proyecto

**`keycloak/realm/pagatu-realm.json`**

```json
{
  "realm": "pagatu",
  "enabled": true,
  "roles": {
    "realm": [
      { "name": "CLIENTE" },
      { "name": "ADMIN" }
    ]
  },
  "clients": [
    {
      "clientId": "pagatu-frontend",
      "publicClient": true,
      "standardFlowEnabled": true,
      "directAccessGrantsEnabled": false,
      "redirectUris": ["http://localhost:4200/*"],
      "webOrigins": ["http://localhost:4200"],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "http://localhost:4200/*"
      }
    },
    {
      "clientId": "pagatu-pruebas",
      "publicClient": true,
      "standardFlowEnabled": false,
      "directAccessGrantsEnabled": true
    }
  ],
  "users": [
    {
      "username": "cliente1",
      "email": "cliente1@pagatu.com",
      "firstName": "Ana",
      "lastName": "Quispe",
      "emailVerified": true,
      "enabled": true,
      "credentials": [{ "type": "password", "value": "cliente123", "temporary": false }],
      "realmRoles": ["CLIENTE"]
    },
    {
      "username": "cliente2",
      "email": "cliente2@pagatu.com",
      "firstName": "Luis",
      "lastName": "Mamani",
      "emailVerified": true,
      "enabled": true,
      "credentials": [{ "type": "password", "value": "cliente123", "temporary": false }],
      "realmRoles": ["CLIENTE"]
    },
    {
      "username": "admin1",
      "email": "admin1@pagatu.com",
      "firstName": "Rosa",
      "lastName": "Torres",
      "emailVerified": true,
      "enabled": true,
      "credentials": [{ "type": "password", "value": "admin123", "temporary": false }],
      "realmRoles": ["ADMIN"]
    }
  ]
}
```

El archivo define todo lo que en LP2 hiciste con la consola: roles, clientes y usuarios. Versionarlo permite que todo el equipo tenga el mismo realm. Las contraseñas son de laboratorio.

**`keycloak/compose-dev.yml`**

```yaml
name: pagatu-keycloak-dev

services:
  keycloak-db-dev:
    image: postgres:17-alpine
    container_name: pagatu-keycloak-db-dev
    restart: unless-stopped
    environment:
      POSTGRES_DB: pagatu_keycloak
      POSTGRES_USER: pagatu_keycloak
      POSTGRES_PASSWORD: pagatu
    ports:
      - "15436:5432"
    volumes:
      - pagatu_keycloak_db_dev_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pagatu_keycloak -d pagatu_keycloak"]
      interval: 10s
      timeout: 5s
      retries: 10

  keycloak-dev:
    image: quay.io/keycloak/keycloak:26.8.0
    container_name: pagatu-keycloak-dev
    restart: unless-stopped
    command: start-dev --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin123
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db-dev:5432/pagatu_keycloak
      KC_DB_USERNAME: pagatu_keycloak
      KC_DB_PASSWORD: pagatu
    ports:
      - "18180:8080"
    volumes:
      - ./realm:/opt/keycloak/data/import
    depends_on:
      keycloak-db-dev:
        condition: service_healthy

volumes:
  pagatu_keycloak_db_dev_data:
```

```powershell
cd keycloak
docker compose -f compose-dev.yml up -d
docker logs -f pagatu-keycloak-dev
```

Espera la línea `Realm 'pagatu' imported` y luego `Listening on: http://0.0.0.0:8080`; sal de los registros con `Ctrl+C`. Abre `http://localhost:18180` (usuario `admin`, clave `admin123`) y revisa en el realm `pagatu` los roles, clientes y usuarios.

**Producto del paso:** Keycloak en `18180` con el realm `pagatu` importado.

**Error frecuente:** cambiaste `pagatu-realm.json` y Keycloak no toma el cambio. La importación solo crea el realm si no existe; con el realm ya guardado en la base de datos, el archivo se ignora. En laboratorio, recrea todo con `docker compose -f compose-dev.yml down -v` y vuelve a levantarlo.

### 3.3 Obtener e inspeccionar un token

Guarda esta función en la terminal de pruebas; la usarás el resto de la sesión:

```powershell
function Get-Token($usuario, $clave) {
    $respuesta = Invoke-RestMethod -Method Post `
        -Uri "http://localhost:18180/realms/pagatu/protocol/openid-connect/token" `
        -ContentType "application/x-www-form-urlencoded" `
        -Body @{ grant_type = "password"; client_id = "pagatu-pruebas"; username = $usuario; password = $clave }
    return $respuesta.access_token
}

function Show-Token($token) {
    $p = $token.Split('.')[1].Replace('-', '+').Replace('_', '/')
    $p += '=' * ((4 - $p.Length % 4) % 4)
    [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($p)) | ConvertFrom-Json |
        Select-Object iss, sub, preferred_username, @{ n = "roles"; e = { $_.realm_access.roles -join ", " } }
}

$tokenCliente1 = Get-Token "cliente1" "cliente123"
$tokenCliente2 = Get-Token "cliente2" "cliente123"
$tokenAdmin = Get-Token "admin1" "admin123"
Show-Token $tokenCliente1
Show-Token $tokenAdmin
```

**Producto del paso:** los dos tokens muestran `iss` igual a `http://localhost:18180/realms/pagatu`, un `sub` distinto por usuario (un UUID de 36 caracteres) y el rol `CLIENTE` o `ADMIN`, según el usuario.

Los tokens vencen en 5 minutos. Si una prueba responde `401` con un token que antes funcionaba, vuelve a pedirlo con `Get-Token`.

### 3.4 Convertir el Gateway en servidor de recursos

**`infra/pagatu-gateway/pom.xml`** (agrega):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

**`config-repo/pagatu-gateway-dev.yml`** (agrega bajo `spring:`):

```yaml
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:18180/realms/pagatu
```

Con `issuer-uri`, el Gateway descarga de Keycloak sus claves públicas y rechaza los tokens de otro emisor.

**`infra/pagatu-gateway/src/main/java/pe/edu/upeu/pagatu/gateway/config/SecurityConfig.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.gateway.config;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
            Object roles = realmAccess == null ? null : realmAccess.get("roles");
            if (!(roles instanceof Collection<?> lista)) {
                return List.<GrantedAuthority>of();
            }
            return lista.stream()
                    .map(rol -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + rol))
                    .toList();
        });
        return converter;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http,
                                                   JwtAuthenticationConverter jwtAuthenticationConverter) throws Exception {
        http
                .csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/productos/**", "/api/v1/categorias/**").permitAll()
                        .requestMatchers("/api/v1/productos/**", "/api/v1/categorias/**").hasRole("ADMIN")
                        .requestMatchers("/api/v1/ordenes/**").hasAnyRole("CLIENTE", "ADMIN")
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter))
                );
        return http.build();
    }
}
```

Las reglas se evalúan en orden y gana la primera que coincide: la lectura pública del catálogo va antes que la regla general de `ADMIN`. CSRF se desactiva porque la API no usa cookies de sesión, sino un token en la cabecera.

Reinicia `pagatu-gateway` y recorre la matriz de la Tabla 5:

```powershell
$gw = "http://localhost:18080/api/v1"
$cat = '{"nombre":"Congelados","descripcion":"Helados y hielo"}'
curl.exe -s -o NUL -w "%{http_code}`n" "$gw/productos"
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$gw/categorias" -H "Content-Type: application/json" -d $cat
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$gw/categorias" -H "Content-Type: application/json" -H "Authorization: Bearer $tokenCliente1" -d $cat
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$gw/categorias" -H "Content-Type: application/json" -H "Authorization: Bearer $tokenAdmin" -d $cat
curl.exe -s -o NUL -w "%{http_code}`n" "$gw/ordenes"
```

**Producto del paso:** `200` al listar productos sin token, `401` al crear sin token, `403` con el token de cliente, `201` con el de administrador y `401` al pedir órdenes sin token.

**Error frecuente:** todas las peticiones con token responden `401`. El Gateway no pudo validar el emisor: Keycloak no estaba levantado cuando arrancó, o el `issuer-uri` no coincide con el `iss` del token (`localhost` frente a `127.0.0.1`, o el puerto).

**Error frecuente:** el administrador recibe `403`. Falta el conversor de roles: sin él, Spring busca autoridades en el claim `scope` y nunca encuentra `ROLE_ADMIN`.

### 3.5 Proteger `pagatu-orden-ms` y tomar el cliente del token

**`services/pagatu-orden-ms/pom.xml`** (agrega la misma dependencia del Gateway).

**`config-repo/pagatu-orden-ms-dev.yml`** (agrega bajo `spring:`):

```yaml
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:18180/realms/pagatu
```

**`config/SecurityConfig.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.orden.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/**", "/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
        return http.build();
    }
}
```

El servicio no repite la matriz de roles: le basta un token válido. Lo que sí le corresponde es saber de quién es cada orden.

**`dto/OrdenRequest.java`** (quita el campo `idCliente`): la identidad ya no llega en la petición.

**`repository/OrdenRepository.java`** (agrega dentro de la interfaz, con `import java.util.List;` y `import java.util.Optional;`):

```java
    List<Orden> findByIdCliente(String idCliente);

    Optional<Orden> findByIdAndIdCliente(Long id, String idCliente);
```

**`service/OrdenService.java`** (cambia)

`crear` recibe la identidad como segundo parámetro y la usa en lugar de la de la petición:

```java
    @Transactional
    public OrdenResponse crear(OrdenRequest request, String idCliente) {
        Orden orden = Orden.builder()
                .idCliente(idCliente)
                .metodoPago(request.getMetodoPago())
                .build();
```

El resto de `crear` no cambia. Reemplaza `listar` y `obtener`:

```java
    @Transactional(readOnly = true)
    public List<OrdenResponse> listar(String idCliente) {
        return ordenRepository.findByIdCliente(idCliente).stream()
                .map(ordenMapper::toResponse)
                .toList();
    }

    @Transactional(readOnly = true)
    public OrdenResponse obtener(Long id, String idCliente) {
        return ordenRepository.findByIdAndIdCliente(id, idCliente)
                .map(ordenMapper::toResponse)
                .orElseThrow(() -> new ResourceNotFoundException("Orden no encontrada: " + id));
    }
```

**`controller/OrdenController.java`** (reemplaza los tres métodos)

Arriba, con los otros `import`:

```java
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
```

Dentro de la clase:

```java
    @GetMapping
    public List<OrdenResponse> listar(@AuthenticationPrincipal Jwt jwt) {
        return ordenService.listar(jwt.getSubject());
    }

    @GetMapping("/{id}")
    public OrdenResponse obtener(@PathVariable Long id, @AuthenticationPrincipal Jwt jwt) {
        return ordenService.obtener(id, jwt.getSubject());
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrdenResponse crear(@Valid @RequestBody OrdenRequest request, @AuthenticationPrincipal Jwt jwt) {
        return ordenService.crear(request, jwt.getSubject());
    }
```

`@AuthenticationPrincipal Jwt` entrega el token ya validado; `getSubject()` devuelve su `sub`.

**Producto del paso:** `pagatu-orden-ms` reinicia sin errores y `http://localhost:8082/api/v1/ordenes` sin token responde `401`, aunque se llame sin pasar por el Gateway.

### 3.6 Comprobar que cada cliente ve solo sus órdenes

```powershell
$body = '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":2}]}'
$h1 = @{ Authorization = "Bearer $tokenCliente1" }
$h2 = @{ Authorization = "Bearer $tokenCliente2" }

$orden = Invoke-RestMethod -Method Post -Uri "$gw/ordenes" -ContentType "application/json" -Body $body -Headers $h1
$orden | Select-Object id, idCliente, estado, total
(Invoke-RestMethod -Uri "$gw/ordenes" -Headers $h1).Count
(Invoke-RestMethod -Uri "$gw/ordenes" -Headers $h2).Count
curl.exe -s -o NUL -w "%{http_code}`n" "$gw/ordenes/$($orden.id)" -H "Authorization: Bearer $tokenCliente2"
```

**Producto del paso:** la orden guarda como `idCliente` el `sub` de `cliente1`; `cliente1` ve sus órdenes y `cliente2` ninguna; `cliente2` recibe `404` al pedir la orden de `cliente1`.

**Error frecuente:** `Schema-validation` o `value too long` al guardar la orden. La columna `id_cliente` no es `VARCHAR(36)`: revisa la migración de S6.

**Reto para quien termina antes** (no está resuelto en la guía): agrega a `pagatu-orden-ms` la ruta `GET /api/v1/ordenes/todas`, solo para `ADMIN`, que liste las órdenes de todos los clientes. Decide si la regla va en el Gateway, en el servicio o en ambos.

### 3.7 Documentar y subir el avance

Crea `keycloak/README.md` con: cómo levantar Keycloak, qué contiene el realm y los usuarios de laboratorio. En el `README.md` de la raíz agrega la Tabla 5 y cómo pedir un token.

```powershell
git add .
git commit -m "S7: seguridad con Keycloak en el Gateway y en pagatu-orden-ms"
git tag s07
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `keycloak/`, la seguridad del Gateway y de órdenes, y la etiqueta `s07`.

**Evidencia de aprendizaje:** Keycloak con el realm importado, tokens inspeccionados con su `sub` y sus roles, matriz de accesos verificada con `200`, `201`, `401` y `403`, órdenes aisladas por usuario y repositorio actualizado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Protege **los servicios propios de tu equipo** con el mismo esquema.

1. Agrega al realm del proyecto los roles de tu dominio y un usuario de prueba por rol.
2. Escribe la matriz de acceso de tus rutas (quién puede qué) y configúrala en el Gateway.
3. Convierte en servidor de recursos al servicio propio que guarde datos de un usuario y toma su identidad del `sub`.
4. Demuestra con tokens reales cada celda de tu matriz y que un usuario no ve los datos de otro.

### 4.2 Propósito

Demostrar que puedes decidir y aplicar quién accede a qué en un sistema distribuido, sin confiar en datos que envía el cliente.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S07_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué regla de acceso de tu proyecto pusiste en el Gateway, cuál en el servicio, y por qué no al revés?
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
- El realm del proyecto está versionado con los roles y usuarios de prueba del dominio.
- La matriz de acceso del proyecto está documentada y cada celda tiene evidencia con un token real.
- Hay al menos un `401`, un `403` y un acceso permitido por rol.
- El servicio propio toma la identidad del token y un usuario no ve los datos de otro.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre `401` y `403` en tu sistema?
2. ¿Cómo sabe el Gateway que un token no fue alterado?
3. ¿Por qué el servicio vuelve a validar el token si el Gateway ya lo hizo?
4. ¿Por qué el identificador del cliente sale del `sub` y no de la petición?
5. ¿Por qué pedir el recurso de otro usuario responde `404` y no `403`?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Autenticación con servidor de identidad* | 25 | Realm versionado con roles y usuarios del dominio, tokens obtenidos e inspeccionados. | Realm funcional sin versionar o sin inspección del token. | Solo usuarios del ejemplo de clase. | Sin servidor de identidad. | |
| 2. Protección de rutas por rol* | 25 | Matriz completa en el Gateway, con evidencia de cada celda. | Matriz con celdas sin evidencia. | Rutas protegidas sin distinción de rol. | Rutas sin protección. | |
| 3. Identidad del usuario en el servicio* | 25 | El servicio valida el token, usa el `sub` y aísla los datos por usuario. | Usa el `sub` sin aislar las consultas. | Valida el token pero confía en datos de la petición. | No valida el token. | |
| 4. Comprensión de la seguridad distribuida* | 25 | Explica token, firma, roles, defensa en profundidad y propiedad de datos con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** Keycloak emite la identidad, el Gateway decide por rol qué rutas se usan y `pagatu-orden-ms` decide por usuario qué datos se ven, todo con un mismo token firmado.

**Dinámica participativa:** el docente muestra una petición y un token, y el grupo predice si la respuesta será `200`, `401`, `403` o `404`.

**Metacognición:** ¿qué te costó más distinguir: autenticación de autorización, o rol de propiedad de los datos?

**Proyección:** hoy crear una orden y cobrarla serían una sola llamada que espera respuesta. En la siguiente sesión el pago reaccionará a un evento, sin que la orden tenga que esperarlo.

## Bibliografía

- Hardt, D. (Ed.). (2012). *The OAuth 2.0 authorization framework* (RFC 6749). IETF. https://www.rfc-editor.org/rfc/rfc6749
- Jones, M., Bradley, J., & Sakimura, N. (2015). *JSON Web Token (JWT)* (RFC 7519). IETF. https://www.rfc-editor.org/rfc/rfc7519
- Keycloak. (s. f.). *Server administration guide*. https://www.keycloak.org/docs/latest/server_admin/
- Spring. (s. f.). *Spring Security reference: OAuth 2.0 Resource Server JWT*. https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
