# S13 - Validación end-to-end del producto del curso

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cada sesión terminó con su propia prueba, y cada pieza funciona. Pero un usuario no usa piezas: inicia sesión, compra, espera su pago y revisa sus pedidos, mientras otros usuarios hacen lo mismo y algunos servicios fallan. Hay defectos que solo aparecen al recorrer el sistema completo, con varios usuarios y por caminos que ninguna prueba individual tomó. En esta sesión validas el producto de punta a punta con un conjunto de pruebas repetible, encuentras un defecto real, lo corriges y demuestras que no volvió.

### 1.2 Índice

1. Validación de punta a punta.
2. Casos de prueba de los flujos principales.
3. Autorización en cada capa.
4. Hallazgos, corrección y no regresión.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Ejecutar y documentar** pruebas integrales de los flujos principales del producto, corrigiendo los fallos detectados.

### 1.4 Producto de sesión

Matriz de casos end-to-end del producto, script `e2e/e2e-pagatu.ps1` que la ejecuta contra el sistema completo e informa `PASA` o `FALLA` por caso, un hallazgo real de autorización en `pagatu-pago-ms` diagnosticado y corregido, la ejecución completa en verde y la bitácora de hallazgos en `docs/`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar la matriz de acceso (S7), los dos finales de la Saga (S9) y el recorrido del cliente web (S11). Confirmar que el sistema completo arranca en tu equipo. | Guías S7, S9 y S11, y esta guía. |
| Clase presencial | El docente presenta la matriz de casos y el script; cada estudiante lo ejecuta, analiza el caso que falla, corrige el servicio y vuelve a ejecutar todo hasta verlo en verde. | Pasos 3.1 a 3.8 de esta guía. |
| Evaluación formativa | Revisión de la ejecución antes y después de la corrección, y de la bitácora. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la API que pedía iniciar sesión, pero no preguntaba de quién eran los datos

En noviembre de 2018, el periodista Brian Krebs informó que una API del Servicio Postal de Estados Unidos permitía que cualquier usuario con sesión iniciada consultara los datos de cuenta de cualquier otro usuario: correo, dirección y teléfono de unos 60 millones de personas. La API exigía autenticación, pero no verificaba que el dato pedido perteneciera a quien lo pedía. Un investigador había avisado más de un año antes.

*Nota.* Adaptado de *USPS site exposed data on 60 million users*, por B. Krebs, 2018, Krebs on Security (https://krebsonsecurity.com/2018/11/usps-site-exposed-data-on-60-million-users/).

**Activación de conocimientos previos**

En S7, `cliente2` recibió `404` al pedir la orden de `cliente1`. ¿Qué componente hizo esa verificación y qué pasaría si se llamara a ese servicio sin pasar por el Gateway?

**Comprensión**

¿Por qué una prueba con un solo usuario, siempre por el camino previsto, nunca habría encontrado la falla del caso?

### 1.7 Ubicación en el curso

- Unidad: U3 - Validación y consolidación del producto del curso.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Avance del producto en esta sesión: producto validado con pruebas repetibles y su bitácora de hallazgos.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Validación end-to-end"] --> B["S14: Revisión y estabilización"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Validación del sistema completo**

```mermaid
flowchart TB
    S["e2e-pagatu.ps1<br/>3 usuarios"] -->|token| KC["Keycloak"]
    S -->|"casos por la entrada pública"| GW["pagatu-gateway"]
    S -.->|"casos directos a un servicio"| PA["pagatu-pago-ms :8086"]
    GW --> CAT["catálogo"]
    GW --> OR["orden"]
    GW --> PA
    OR -. eventos .-> PA
    S --> R["Resultado por caso:<br/>PASA / FALLA"]
```

Lectura del diagrama: el script obtiene tokens de tres usuarios y recorre los flujos por el Gateway, como lo haría un cliente. Algunos casos llaman a un servicio directamente, saltándose el Gateway, para comprobar que cada capa se defiende sola. Cada caso compara el resultado esperado con el obtenido.

### 2.2 Validación de punta a punta

Una **prueba de punta a punta** (*end-to-end*) ejercita el sistema completo como lo usa un cliente: autenticación, entrada pública, servicios, eventos y bases de datos reales. No reemplaza a las pruebas de cada pieza; encuentra lo que ellas no ven: la interacción entre componentes, el orden de los eventos y las diferencias entre usuarios.

**Tabla 2. Pruebas por pieza frente a pruebas de punta a punta**

| | Por pieza | De punta a punta |
|---|---|---|
| Qué ejercita | Un servicio o una clase. | El sistema completo. |
| Usuarios | Uno, o ninguno. | Varios, con roles distintos. |
| Encuentra | Errores de lógica interna. | Errores de integración, seguridad entre usuarios y consistencia. |
| Costo | Rápida y aislada. | Lenta y necesita todo levantado. |

Una prueba vale si es **repetible**: el mismo script, contra un sistema recién levantado, da el mismo resultado. Por eso los casos se escriben en un script y no se prueban a mano cada vez.

### 2.3 Casos de prueba de los flujos principales

Un **caso de prueba** define una acción, quién la hace y el resultado esperado. Los casos se eligen para cubrir lo que el producto promete, incluidos los caminos de error.

**Tabla 3. Matriz de casos end-to-end de `pagatu`**

| Caso | Flujo | Usuario | Acción | Esperado |
|---|---|---|---|---|
| E2E-01 | Catálogo público | Sin sesión | Listar productos | `200` |
| E2E-02 | Seguridad por rol | Sin sesión | Crear categoría | `401` |
| E2E-03 | Seguridad por rol | `cliente1` | Crear categoría | `403` |
| E2E-04 | Compra pagada | `cliente1` | Orden con `YAPE` | Termina `PAGADA` |
| E2E-05 | Compra compensada | `cliente1` | Orden con `TARJETA_RECHAZADA` | Termina `CANCELADA` |
| E2E-06 | Datos por usuario | `cliente2` | Pedir la orden de E2E-04 | `404` |
| E2E-07 | Pagos solo para administrador | `cliente1` | Listar pagos por el Gateway | `403` |
| E2E-08 | Defensa en profundidad | `cliente1` | Listar pagos directo en `8086` | `403` |
| E2E-09 | Pagos para administrador | `admin1` | Listar pagos por el Gateway | `200` |
| E2E-10 | Cliente web | Origen `4200` | Petición previa CORS | `200` |

Dos casos se verifican a mano porque exigen detener un componente: la orden en `CARRITO` con el catálogo detenido (S6) y el *lag* recuperado con pagos detenido (S8).

### 2.4 Autorización en cada capa

La **autorización de ruta** decide si un rol puede usar una ruta; la **autorización de objeto** decide si un usuario puede ver un registro concreto. El Gateway hace la primera; el servicio dueño del dato hace la segunda.

**Defensa en profundidad** significa que cada capa se protege sin suponer que la anterior lo hizo. En producción solo el Gateway está expuesto, pero una configuración de red equivocada, un servicio publicado por error o un atacante dentro de la red llegan directo al servicio. Si el servicio confía en que "el Gateway ya revisó el rol", queda abierto.

### 2.5 Hallazgos, corrección y no regresión

Un **hallazgo** es un resultado distinto al esperado, con evidencia. Se registra en una **bitácora** con: caso, síntoma, causa, corrección y prueba de que quedó resuelto. Después de corregir se ejecuta **toda** la matriz otra vez, no solo el caso que fallaba: es la **prueba de no regresión**, que confirma que la corrección no rompió otro flujo.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** validación guiada del producto de punta a punta con un script repetible (Producto de la sesión en 1.4).

**Propósito de la actividad:** pasar de "cada pieza funciona" a "el producto cumple lo que promete", con evidencia que cualquiera puede repetir.

**Orientaciones metodológicas:** no corrijas nada antes de ejecutar la matriz completa y registrar lo que falla. Cada corrección se acompaña de una nueva ejecución completa. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Levantar el sistema completo.
- **3.2** Escribir el script de casos.
- **3.3** Ejecutar la matriz y registrar el resultado.
- **3.4** Diagnosticar el caso que falla.
- **3.5** Corregir `pagatu-pago-ms`.
- **3.6** Ejecutar la matriz otra vez.
- **3.7** Verificar los casos manuales y el cliente web.
- **3.8** Registrar la bitácora y subir el avance.

### 3.1 Levantar el sistema completo

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S11, no desde su propio avance individual.

```powershell
git clone --branch s11 https://github.com/upeu271/271dist-corp-pagatu.git
```

**Tabla 4. Orden de arranque**

| Orden | Componente | Comprobación |
|---|---|---|
| 1 | Keycloak, Kafka y las bases de datos de catálogo, orden y pago | `docker ps` con todos `Up` |
| 2 | `pagatu-config` | `http://localhost:18888/actuator/health` |
| 3 | `pagatu-eureka` | Panel en `http://localhost:18761` |
| 4 | `pagatu-catalogo-ms`, `pagatu-orden-ms`, `pagatu-pago-ms` | Los tres `UP` en Eureka |
| 5 | `pagatu-gateway` | `UP` en Eureka |
| 6 | `obs/` y `pagatu-frontend` (opcional para el script) | Grafana y `http://localhost:4200` |

**Producto del paso:** los cuatro componentes de la fila 4 y 5 aparecen `UP` en Eureka.

### 3.2 Escribir el script de casos

**`e2e/e2e-pagatu.ps1`**

```powershell
$gw = "http://localhost:18080/api/v1"
$kc = "http://localhost:18180/realms/pagatu/protocol/openid-connect/token"
$resultados = @()

function Get-Token($usuario, $clave) {
    (Invoke-RestMethod -Method Post -Uri $kc -ContentType "application/x-www-form-urlencoded" `
        -Body @{ grant_type = "password"; client_id = "pagatu-pruebas"; username = $usuario; password = $clave }).access_token
}

function Invoke-Api($metodo, $url, $token, $cuerpo, $cabeceras = @{}) {
    $params = @{ Method = $metodo; Uri = $url; ContentType = "application/json"; UseBasicParsing = $true; Headers = $cabeceras }
    if ($token) { $params.Headers["Authorization"] = "Bearer $token" }
    if ($cuerpo) { $params.Body = $cuerpo }
    try {
        $r = Invoke-WebRequest @params
        return [pscustomobject]@{ Status = [int]$r.StatusCode; Body = $r.Content }
    } catch {
        if ($null -eq $_.Exception.Response) { throw }
        return [pscustomobject]@{ Status = [int]$_.Exception.Response.StatusCode; Body = $null }
    }
}

function Wait-Estado($idOrden, $token) {
    for ($i = 0; $i -lt 10; $i++) {
        $estado = ((Invoke-Api GET "$gw/ordenes/$idOrden" $token).Body | ConvertFrom-Json).estado
        if ($estado -ne "PENDIENTE_PAGO") { return $estado }
        Start-Sleep -Seconds 1
    }
    return "PENDIENTE_PAGO"
}

function Test-Caso($caso, $descripcion, $esperado, $obtenido) {
    $script:resultados += [pscustomobject]@{
        Caso = $caso; Descripcion = $descripcion; Esperado = "$esperado"; Obtenido = "$obtenido"
        Resultado = $(if ("$esperado" -eq "$obtenido") { "PASA" } else { "FALLA" })
    }
}

$cliente1 = Get-Token "cliente1" "cliente123"
$cliente2 = Get-Token "cliente2" "cliente123"
$admin = Get-Token "admin1" "admin123"
$categoria = '{"nombre":"E2E","descripcion":"Prueba"}'

Test-Caso "E2E-01" "Productos sin sesion" 200 (Invoke-Api GET "$gw/productos").Status
Test-Caso "E2E-02" "Crear categoria sin sesion" 401 (Invoke-Api POST "$gw/categorias" $null $categoria).Status
Test-Caso "E2E-03" "Crear categoria como cliente" 403 (Invoke-Api POST "$gw/categorias" $cliente1 $categoria).Status

$pagada = (Invoke-Api POST "$gw/ordenes" $cliente1 '{"metodoPago":"YAPE","detalles":[{"idProducto":1,"cantidad":1}]}').Body | ConvertFrom-Json
Test-Caso "E2E-04" "Orden YAPE termina pagada" "PAGADA" (Wait-Estado $pagada.id $cliente1)

$rechazada = (Invoke-Api POST "$gw/ordenes" $cliente1 '{"metodoPago":"TARJETA_RECHAZADA","detalles":[{"idProducto":1,"cantidad":1}]}').Body | ConvertFrom-Json
Test-Caso "E2E-05" "Orden rechazada termina cancelada" "CANCELADA" (Wait-Estado $rechazada.id $cliente1)

Test-Caso "E2E-06" "cliente2 pide la orden de cliente1" 404 (Invoke-Api GET "$gw/ordenes/$($pagada.id)" $cliente2).Status
Test-Caso "E2E-07" "Pagos como cliente por el Gateway" 403 (Invoke-Api GET "$gw/pagos" $cliente1).Status
Test-Caso "E2E-08" "Pagos como cliente directo al servicio" 403 (Invoke-Api GET "http://localhost:8086/api/v1/pagos" $cliente1).Status
Test-Caso "E2E-09" "Pagos como administrador" 200 (Invoke-Api GET "$gw/pagos" $admin).Status

$cors = @{ Origin = "http://localhost:4200"; "Access-Control-Request-Method" = "POST" }
Test-Caso "E2E-10" "Peticion previa CORS desde 4200" 200 (Invoke-Api OPTIONS "$gw/ordenes" $null $null $cors).Status

$resultados | Format-Table -AutoSize
$fallas = @($resultados | Where-Object Resultado -eq "FALLA").Count
Write-Host "Casos: $($resultados.Count)  Fallas: $fallas"
```

Cada caso sigue la matriz de la Tabla 3. `Invoke-Api` devuelve el código de respuesta también cuando es un error, para poder compararlo. `Wait-Estado` espera hasta 10 segundos a que el proceso asíncrono termine.

**Producto del paso:** script `e2e/e2e-pagatu.ps1` en el repositorio.

### 3.3 Ejecutar la matriz y registrar el resultado

```powershell
.\e2e\e2e-pagatu.ps1
```

**Producto del paso:** nueve casos `PASA` y uno `FALLA`: E2E-08 espera `403` y obtiene `200`. Guarda la captura: es la evidencia del hallazgo.

**Error frecuente:** el script no se ejecuta por la política de ejecución de PowerShell. Ejecútalo con `powershell -ExecutionPolicy Bypass -File .\e2e\e2e-pagatu.ps1`.

### 3.4 Diagnosticar el caso que falla

```powershell
$c1 = Get-Token "cliente1" "cliente123"
Invoke-RestMethod -Uri "http://localhost:8086/api/v1/pagos" -Headers @{ Authorization = "Bearer $c1" } | Format-Table ordenId, idCliente, monto
```

La respuesta trae los pagos de **todos** los clientes. Revisa `config/SecurityConfig.java` de `pagatu-pago-ms`: exige un token válido (`anyRequest().authenticated()`), pero no un rol. La regla de `ADMIN` solo existe en el Gateway.

**Tabla 5. Diagnóstico del hallazgo**

| Pregunta | Respuesta |
|---|---|
| ¿Qué capa autorizó la ruta? | Solo el Gateway. |
| ¿Qué capa validó el token? | El Gateway y `pagatu-pago-ms`. |
| ¿Qué capa verificó el rol? | Solo el Gateway. |
| Consecuencia | Quien llegue a `pagatu-pago-ms` sin pasar por el Gateway, con cualquier token válido, ve todos los pagos con el `idCliente` de cada uno. |

**Producto del paso:** causa del hallazgo identificada con evidencia.

### 3.5 Corregir `pagatu-pago-ms`

**`config/SecurityConfig.java`** de `pagatu-pago-ms` (reemplaza)

```java
package pe.edu.upeu.pagatu.pago.config;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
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
                        .requestMatchers("/actuator/**", "/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                        .requestMatchers("/api/v1/pagos/**").hasRole("ADMIN")
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter))
                );
        return http.build();
    }
}
```

El servicio repite la regla del Gateway para sus propios datos: ya no depende de que alguien haya revisado el rol antes. Reinicia `pagatu-pago-ms`.

**Producto del paso:** `pagatu-pago-ms` responde `403` a un cliente y `200` al administrador, también cuando se le llama directo.

### 3.6 Ejecutar la matriz otra vez

```powershell
.\e2e\e2e-pagatu.ps1
```

**Producto del paso:** los diez casos en `PASA`. La corrección resolvió E2E-08 sin romper E2E-09, que usa el mismo servicio con otro rol.

**Reto para quien termina antes** (no está resuelto en la guía): agrega un caso que compruebe que `admin1`, aunque puede ver todos los pagos, no ve en **Mis pedidos** las órdenes de `cliente1`. Decide si eso es correcto para el negocio y justifícalo.

### 3.7 Verificar los casos manuales y el cliente web

1. **Catálogo detenido.** Detén `pagatu-catalogo-ms` y crea una orden desde el cliente web: queda con precios sin confirmar. Levántalo otra vez.
2. **Pagos detenido.** Detén `pagatu-pago-ms`, crea dos órdenes y observa el *lag* en Kafka UI; al levantarlo, las órdenes pasan a **Pagado** en **Mis pedidos** sin recargar.
3. **Traza de una compra.** Copia el `X-Trace-ID` de una compra en la pestaña **Red** del navegador y búscalo en Grafana (S10).

**Producto del paso:** capturas de los tres recorridos manuales.

### 3.8 Registrar la bitácora y subir el avance

**`docs/bitacora-hallazgos.md`** (nuevo), con una fila por hallazgo:

**Tabla 6. Estructura de la bitácora**

| Campo | Contenido en el hallazgo de clase |
|---|---|
| Caso | E2E-08 |
| Síntoma | Un cliente obtiene `200` y todos los pagos al llamar directo a `pagatu-pago-ms`. |
| Causa | El rol `ADMIN` solo se verificaba en el Gateway. |
| Corrección | Conversor de roles y regla `hasRole("ADMIN")` en `pagatu-pago-ms`. |
| Prueba de no regresión | Matriz completa en verde (captura con fecha). |

```powershell
git add .
git commit -m "S13: validacion end-to-end y correccion de autorizacion en pagatu-pago-ms"
git tag s13
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `e2e/`, la corrección, la bitácora y la etiqueta `s13`.

**Evidencia de aprendizaje:** matriz de casos del producto, ejecución con el caso E2E-08 en `FALLA`, diagnóstico con evidencia, corrección en el servicio, ejecución completa en `PASA`, casos manuales verificados y bitácora actualizada.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Valida **el producto de tu equipo** de punta a punta y corrige los fallos detectados en sus flujos principales.

1. Escribe la matriz de casos de tu producto: al menos un caso de éxito y uno de error por flujo principal, uno de compensación, dos de seguridad (rol y propiedad de datos) y uno de defensa en profundidad.
2. Automatiza los casos en un script que informe `PASA` o `FALLA`.
3. Ejecútalo contra el sistema recién levantado, registra cada fallo en la bitácora y corrígelo.
4. Ejecuta la matriz completa después de cada corrección hasta tenerla en verde.

### 4.2 Propósito

Demostrar que el producto propio cumple lo que promete con evidencia repetible, y que sabes encontrar y cerrar un defecto sin romper lo demás.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S13_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué defecto de tu producto solo apareció al probar con dos usuarios o saltándote el Gateway, y qué dice eso de cómo probabas antes?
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
- La matriz cubre éxito y error de cada flujo principal, compensación, rol, propiedad de datos y defensa en profundidad.
- El script está en el repositorio y se ejecuta contra el sistema recién levantado.
- Hay evidencia de al menos un fallo detectado, su corrección y la matriz completa en verde después.
- La bitácora registra caso, síntoma, causa, corrección y prueba de no regresión.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué encuentra una prueba de punta a punta que no encuentra una prueba por pieza?
2. ¿Cómo elegiste los casos de tu matriz?
3. ¿Qué diferencia hay entre autorización de ruta y autorización de objeto en tu producto?
4. ¿Por qué un servicio no debe confiar en que el Gateway ya revisó el rol?
5. ¿Por qué después de corregir se ejecuta toda la matriz y no solo el caso que falló?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Pruebas integrales de los flujos principales* | 25 | Matriz completa automatizada y repetible. | Matriz completa con casos manuales. | Matriz parcial. | Sin matriz. | |
| 2. Evidencias end-to-end* | 25 | Ejecuciones antes y después con fecha, y casos manuales con captura. | Una sola ejecución. | Capturas aisladas. | Sin evidencia. | |
| 3. Corrección de fallos detectados* | 25 | Fallo diagnosticado, corregido y verificado sin regresión, registrado en la bitácora. | Corregido sin prueba de no regresión. | Diagnosticado sin corregir. | Sin hallazgos. | |
| 4. Comprensión de la validación end-to-end* | 25 | Explica cobertura, capas de autorización y no regresión con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** una matriz de casos convertida en script recorre el producto completo con varios usuarios; encontró un servicio que confiaba en el Gateway, se corrigió y la matriz entera volvió a pasar.

**Dinámica participativa:** cada equipo propone un caso que la matriz de clase no cubre y el grupo predice si pasaría.

**Metacognición:** ¿qué caso de tu propio producto no se te habría ocurrido probar antes de hoy?

**Proyección:** el producto ya está validado. En la siguiente sesión lo estabilizarás para que otra persona pueda levantarlo y demostrarlo sin tu ayuda.

## Bibliografía

- Krebs, B. (2018, 21 de noviembre). *USPS site exposed data on 60 million users*. Krebs on Security. https://krebsonsecurity.com/2018/11/usps-site-exposed-data-on-60-million-users/
- OWASP Foundation. (2023). *API1:2023 Broken object level authorization*. OWASP API Security Top 10. https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
- Spring. (s. f.). *Spring Security reference: Authorize HTTP requests*. https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html
