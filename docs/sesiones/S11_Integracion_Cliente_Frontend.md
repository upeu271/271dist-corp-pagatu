# S11 - Integración con cliente frontend

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Hasta ahora el sistema se usó desde la consola. Un cliente real es una aplicación web que corre en el navegador, en otro origen, y que no debe conocer cuántos servicios hay detrás ni dónde están. Además, el navegador impone reglas propias: solo deja llamar a otro origen si el servidor lo autoriza. Y como el pago se procesa por eventos, la pantalla debe mostrar un pedido "en proceso" que se actualiza solo. En esta sesión una aplicación Angular inicia sesión con Keycloak y usa todo el sistema a través del Gateway.

### 1.2 Índice

1. Cliente web frente a un sistema distribuido.
2. Política de orígenes cruzados en el punto único de acceso.
3. Consumo de APIs protegidas desde el navegador.
4. Consistencia eventual en la interfaz.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Integrar y verificar** un cliente web con el sistema distribuido mediante el punto único de acceso, consumiendo APIs protegidas.

### 1.4 Producto de sesión

`clients/pagatu-frontend` (Angular 22) con inicio de sesión en Keycloak por Authorization Code con PKCE, interceptores que envían `Authorization: Bearer` y `X-Trace-ID`, pantallas de productos, nueva orden, **Mis pedidos** que se actualiza mientras el pago está en proceso y **Pagos** solo para `ADMIN`; todo a través de `pagatu-gateway`, que concentra la política CORS.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el inicio de sesión con PKCE, los interceptores y los *guards* de LP2 (S11), y la matriz de acceso de S7. Tener Node.js 22 o superior. | Guía S11 de LP2, guía S7 y esta guía. |
| Clase presencial | El docente habilita CORS en el Gateway y conecta la primera pantalla; cada estudiante integra el inicio de sesión, crea órdenes desde la interfaz y observa cómo cambian de estado sin recargar. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de una compra completa desde el navegador, de un pago rechazado y de las pantallas según el rol. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el botón que el cliente presionó tres veces

En la tienda en línea (caso hipotético), el pago se procesa en segundo plano, pero la pantalla de compra muestra "Error" cuando la respuesta no trae el pago confirmado. El cliente, creyendo que su compra falló, presiona "Comprar" otras dos veces y termina con tres pedidos. La semana siguiente, el equipo publica una nueva versión de la aplicación que apunta directo a la dirección interna del servicio de pedidos, y el navegador bloquea todas las llamadas con un error que nadie del equipo había visto antes.

**Activación de conocimientos previos**

En S8 viste que una orden recién creada está en `PENDIENTE_PAGO` y segundos después en `PAGADA`. ¿Qué debería mostrar la pantalla en esos segundos?

**Comprensión**

¿Qué tendría que conocer la aplicación web del sistema para comprar, y qué no debería conocer?

### 1.7 Ubicación en el curso

- Unidad: U2 - Sistema distribuido robusto.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido seguro, resiliente, consistente, observable e integrado con cliente frontend.
- Avance del producto en esta sesión: cliente web integrado por el Gateway, con sesión y roles.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Comunicación resiliente"] --> B["S7: Seguridad distribuida"] --> C["S8: Mensajería asíncrona"] --> D["S9: Consistencia distribuida"] --> E["S10: Observabilidad"] --> F["S11: Cliente frontend"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D,E done;
    class F today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Cliente web integrado al sistema**

```mermaid
flowchart TB
    NAV["Navegador<br/>pagatu-frontend :4200"]
    KC["Keycloak<br/>:18180"]
    GW["pagatu-gateway :18080<br/>CORS, token y rol"]
    NAV -->|"1. inicio de sesión (PKCE)"| KC
    KC -->|"2. token"| NAV
    NAV -->|"3. API + Bearer + X-Trace-ID"| GW
    GW --> CAT["pagatu-catalogo-ms"]
    GW --> OR["pagatu-orden-ms"]
    GW --> PA["pagatu-pago-ms"]
    OR -. eventos .-> PA
```

Lectura del diagrama: el navegador solo conoce dos direcciones: Keycloak para iniciar sesión y el Gateway para todo lo demás. El Gateway autoriza el origen de la aplicación (CORS), valida el token y reparte a los servicios. Los eventos entre órdenes y pagos siguen ocurriendo por detrás, sin que la aplicación los vea.

### 2.2 Cliente web frente a un sistema distribuido

Una **SPA** (Single Page Application) es una aplicación que se descarga una vez y luego cambia de pantalla sin recargar, pidiendo datos a una API. Frente a un sistema distribuido, la regla es la misma que para cualquier cliente externo (S4): conoce una sola dirección. Así, dividir o mover un servicio interno no obliga a publicar otra versión de la aplicación.

En el proyecto, `pagatu-frontend` usa una única variable para la API: `apiBaseUrl = http://localhost:18080`, el Gateway.

### 2.3 Política de orígenes cruzados en el punto único de acceso

El navegador considera que dos direcciones tienen el mismo **origen** si coinciden protocolo, dominio y puerto. `http://localhost:4200` y `http://localhost:18080` son orígenes distintos. Por seguridad, el navegador bloquea las respuestas de otro origen salvo que el servidor las autorice con **CORS** (Cross-Origin Resource Sharing).

Antes de una petición con cabeceras como `Authorization`, el navegador envía una **petición previa** (`OPTIONS`, *preflight*) preguntando si puede hacerla. El servidor responde qué origen, métodos y cabeceras acepta.

**Tabla 2. Dónde configurar CORS**

| Opción | Consecuencia |
|---|---|
| En cada servicio | La misma regla repetida; un servicio nuevo olvidado bloquea la aplicación. |
| En el Gateway | Una sola regla para todo el sistema, junto a la seguridad. Es la opción de `pagatu`. |

CORS no reemplaza a la seguridad: lo aplica el navegador, no el servidor. Una llamada desde la consola no envía `Origin` y no se ve afectada; por eso el token sigue siendo obligatorio.

### 2.4 Consumo de APIs protegidas desde el navegador

El inicio de sesión de la SPA es el que construiste en LP2: **Authorization Code con PKCE** contra el cliente público `pagatu-frontend` del realm (S7). La aplicación nunca ve la contraseña: recibe un código y lo canjea demostrando con el `code_verifier` que es la misma pestaña que inició el proceso.

**Tabla 3. Piezas del cliente y su responsabilidad**

| Pieza | Responsabilidad |
|---|---|
| `AuthService` | Iniciar y cerrar sesión, guardar el token en memoria y leer `sub`, usuario y roles. |
| `authInterceptor` | Agregar `Authorization: Bearer` a cada petición y pedir inicio de sesión si llega `401`. |
| `traceInterceptor` | Agregar un `X-Trace-ID` nuevo a cada petición, para seguirla en Loki (S10). |
| `authGuard`, `rolGuard` | Impedir entrar a pantallas sin sesión o sin el rol. |

Ocultar un botón o proteger una ruta de Angular mejora la experiencia, pero no protege nada: quien decide es el Gateway con la matriz de S7. La interfaz solo evita que el usuario llegue a un `403`.

### 2.5 Consistencia eventual en la interfaz

Una orden recién creada todavía no está pagada: el pago ocurre después, por eventos. La interfaz debe decirlo con honestidad y actualizarse sola.

**Tabla 4. Cómo muestra la interfaz cada estado**

| Estado de la orden | Mensaje al usuario | ¿Sigue consultando? |
|---|---|---|
| `PENDIENTE_PAGO` | Procesando pago… | Sí, cada 3 segundos. |
| `PAGADA` | Pagado | No. |
| `CANCELADA` | Pago rechazado | No. |
| `CARRITO` | Precios sin confirmar, intenta otra vez | No. |

Consultar cada cierto tiempo (*polling*) es la forma más simple de reflejar un cambio asíncrono. Se detiene cuando ya no hay pedidos en proceso y al salir de la pantalla, para no cargar al sistema sin motivo.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de `pagatu-frontend` e integración con el sistema por el Gateway (Producto de la sesión en 1.4).

**Propósito de la actividad:** que el sistema distribuido se use como lo usaría un cliente real, desde el navegador.

**Orientaciones metodológicas:** el módulo de autenticación es el de LP2 y se copia; el tiempo de la clase se dedica a CORS, al flujo de compra y a la consistencia eventual. Ten abiertas las herramientas de desarrollador del navegador (pestaña **Red**) durante toda la sesión. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Habilitar CORS en el Gateway.
- **3.3** Crear el proyecto Angular.
- **3.4** Agregar el módulo de autenticación.
- **3.5** Crear el layout, las rutas y la lista de productos.
- **3.6** Crear una orden desde la interfaz.
- **3.7** Mostrar Mis pedidos con consistencia eventual.
- **3.8** Mostrar los pagos al administrador y probar de punta a punta.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo debe comenzar exactamente desde donde quedó S10, no desde su propio avance individual.

```powershell
git clone --branch s10 https://github.com/upeu271/271dist-corp-pagatu.git
node --version
```

Levanta Keycloak, Kafka, `pagatu-config`, `pagatu-eureka`, los tres servicios y el Gateway. Node debe ser 22 o superior.

**Producto del paso:** el sistema responde por el Gateway con un token de S7.

### 3.2 Habilitar CORS en el Gateway

**`infra/pagatu-gateway/src/main/java/pe/edu/upeu/pagatu/gateway/config/CorsConfig.java`** (nuevo)

```java
package pe.edu.upeu.pagatu.gateway.config;

import java.util.Arrays;
import java.util.List;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

@Configuration
public class CorsConfig {

    @Value("${pagatu.cors.allowed-origins}")
    private String allowedOrigins;

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuracion = new CorsConfiguration();
        configuracion.setAllowedOrigins(Arrays.stream(allowedOrigins.split(","))
                .map(String::trim)
                .toList());
        configuracion.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        configuracion.setAllowedHeaders(List.of("*"));
        configuracion.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuracion);
        return source;
    }
}
```

**`SecurityConfig.java`** del Gateway (agrega `.cors(cors -> {})` como primera línea de la cadena):

```java
        http
                .cors(cors -> {})
                .csrf(csrf -> csrf.disable())
```

Con `.cors(...)`, Spring Security responde la petición previa `OPTIONS` antes de exigir el token, usando el `CorsConfigurationSource` anterior.

**`config-repo/pagatu-gateway-dev.yml`** (agrega al final):

```yaml
pagatu:
  cors:
    allowed-origins: http://localhost:4200
```

En `pagatu-gateway-prod.yml` agrega lo mismo con `${CORS_ALLOWED_ORIGINS}`. Reinicia el Gateway y simula la petición previa del navegador:

```powershell
curl.exe -s -i -X OPTIONS http://localhost:18080/api/v1/ordenes -H "Origin: http://localhost:4200" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: authorization,content-type" | Select-String "HTTP/|Access-Control"
curl.exe -s -i -X OPTIONS http://localhost:18080/api/v1/ordenes -H "Origin: http://localhost:9999" -H "Access-Control-Request-Method: POST" | Select-String "HTTP/"
```

**Producto del paso:** el origen `4200` recibe `200` con `Access-Control-Allow-Origin: http://localhost:4200`; un origen no autorizado recibe `403`.

**Error frecuente:** la petición previa responde `401`. Falta `.cors(cors -> {})`: sin él, la seguridad exige token también al `OPTIONS`, que el navegador nunca envía con token.

### 3.3 Crear el proyecto Angular

```powershell
cd clients
npx @angular/cli@22 new pagatu-frontend --routing --style=css --ssr=false --skip-tests
cd pagatu-frontend
```

**`src/environments/environment.ts`** (nuevo)

```ts
export const environment = {
  apiBaseUrl: 'http://localhost:18080',
  keycloak: {
    issuer: 'http://localhost:18180/realms/pagatu',
    clientId: 'pagatu-frontend',
    redirectUri: 'http://localhost:4200/auth/callback',
    postLogoutRedirectUri: 'http://localhost:4200/',
  },
};
```

La aplicación solo conoce la dirección del Gateway y la del realm. Ningún servicio interno aparece aquí.

**`src/app/app.config.ts`** (reemplaza)

```ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { authInterceptor } from './core/interceptors/auth-interceptor';
import { traceInterceptor } from './core/interceptors/trace-interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor, traceInterceptor])),
  ],
};
```

**`src/app/app.html`** (reemplaza todo su contenido):

```html
<router-outlet />
```

**Producto del paso:** proyecto `clients/pagatu-frontend` con su `environment.ts`. Todavía no compila: faltan las piezas de 3.4 y 3.5.

### 3.4 Agregar el módulo de autenticación

Son las piezas de LP2 (S11), con los nombres de `pagatu`. Créalas en `src/app/core/`.

**`auth/pkce.ts`**

```ts
function base64UrlEncode(bytes: Uint8Array): string {
  let binario = '';
  bytes.forEach((byte) => (binario += String.fromCharCode(byte)));
  return btoa(binario).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
}

export function generarCodeVerifier(): string {
  return base64UrlEncode(crypto.getRandomValues(new Uint8Array(32)));
}

export async function generarCodeChallenge(verifier: string): Promise<string> {
  const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(verifier));
  return base64UrlEncode(new Uint8Array(hash));
}

export function generarState(): string {
  return base64UrlEncode(crypto.getRandomValues(new Uint8Array(16)));
}
```

**`auth/jwt.ts`**

```ts
export interface JwtPayload {
  sub: string;
  exp: number;
  preferred_username?: string;
  realm_access?: { roles: string[] };
}

export function decodeJwtPayload(token: string): JwtPayload | null {
  const partes = token.split('.');
  if (partes.length !== 3) return null;
  try {
    const base64 = partes[1].replace(/-/g, '+').replace(/_/g, '/');
    const json = decodeURIComponent(
      atob(base64).split('').map((c) => '%' + c.charCodeAt(0).toString(16).padStart(2, '0')).join(''),
    );
    return JSON.parse(json) as JwtPayload;
  } catch {
    return null;
  }
}
```

La SPA decodifica el token solo para mostrar el usuario y decidir qué menú ver; no verifica la firma, eso lo hace el Gateway.

**`auth/auth-service.ts`**

```ts
import { Injectable, computed, signal } from '@angular/core';
import { environment } from '../../../environments/environment';
import { generarCodeChallenge, generarCodeVerifier, generarState } from './pkce';
import { decodeJwtPayload } from './jwt';

interface SesionKeycloak {
  accessToken: string;
  idToken: string;
  expiraEn: number;
}

const CLAVE_VERIFIER = 'pagatu_pkce_verifier';
const CLAVE_STATE = 'pagatu_pkce_state';
const CLAVE_DESTINO = 'pagatu_pkce_destino';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly sesion = signal<SesionKeycloak | null>(null);

  readonly autenticado = computed(() => {
    const actual = this.sesion();
    return actual !== null && actual.expiraEn > Date.now();
  });

  readonly roles = computed<string[]>(
    () => decodeJwtPayload(this.sesion()?.accessToken ?? '')?.realm_access?.roles ?? [],
  );

  readonly nombreUsuario = computed<string | null>(
    () => decodeJwtPayload(this.sesion()?.accessToken ?? '')?.preferred_username ?? null,
  );

  tieneRol(...rolesPermitidos: string[]): boolean {
    return rolesPermitidos.some((rol) => this.roles().includes(rol));
  }

  accessToken(): string | null {
    return this.sesion()?.accessToken ?? null;
  }

  async iniciarLogin(destino = location.pathname): Promise<void> {
    const verifier = generarCodeVerifier();
    const state = generarState();
    sessionStorage.setItem(CLAVE_VERIFIER, verifier);
    sessionStorage.setItem(CLAVE_STATE, state);
    sessionStorage.setItem(CLAVE_DESTINO, destino);

    const parametros = new URLSearchParams({
      client_id: environment.keycloak.clientId,
      response_type: 'code',
      redirect_uri: environment.keycloak.redirectUri,
      scope: 'openid profile',
      state,
      code_challenge: await generarCodeChallenge(verifier),
      code_challenge_method: 'S256',
    });
    location.href = `${environment.keycloak.issuer}/protocol/openid-connect/auth?${parametros}`;
  }

  async completarLogin(code: string, stateRecibido: string): Promise<void> {
    const stateEsperado = sessionStorage.getItem(CLAVE_STATE);
    const verifier = sessionStorage.getItem(CLAVE_VERIFIER);
    sessionStorage.removeItem(CLAVE_STATE);
    sessionStorage.removeItem(CLAVE_VERIFIER);

    if (!verifier || stateRecibido !== stateEsperado) {
      throw new Error('state o code_verifier invalido: reinicia el inicio de sesion');
    }

    const cuerpo = new URLSearchParams({
      grant_type: 'authorization_code',
      client_id: environment.keycloak.clientId,
      redirect_uri: environment.keycloak.redirectUri,
      code,
      code_verifier: verifier,
    });
    const respuesta = await fetch(`${environment.keycloak.issuer}/protocol/openid-connect/token`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: cuerpo,
    });
    if (!respuesta.ok) throw new Error('No se pudo canjear el codigo por un token');

    const datos = await respuesta.json();
    this.sesion.set({
      accessToken: datos.access_token,
      idToken: datos.id_token,
      expiraEn: Date.now() + datos.expires_in * 1000,
    });
  }

  destinoPendiente(): string {
    const destino = sessionStorage.getItem(CLAVE_DESTINO) ?? '/';
    sessionStorage.removeItem(CLAVE_DESTINO);
    return destino;
  }

  cerrarSesion(): void {
    const idToken = this.sesion()?.idToken;
    this.sesion.set(null);
    const parametros = new URLSearchParams({
      post_logout_redirect_uri: environment.keycloak.postLogoutRedirectUri,
      ...(idToken ? { id_token_hint: idToken } : {}),
    });
    location.href = `${environment.keycloak.issuer}/protocol/openid-connect/logout?${parametros}`;
  }
}
```

El token vive en memoria (una `signal`), no en `localStorage`: si la pestaña se recarga, el *guard* vuelve a iniciar la sesión, y Keycloak la reconoce sin pedir la clave mientras su propia sesión siga activa.

**`auth/auth-callback.ts`**

```ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { AuthService } from './auth-service';

@Component({
  selector: 'app-auth-callback',
  template: `<p>Completando inicio de sesión...</p>`,
})
export class AuthCallback {
  constructor() {
    const route = inject(ActivatedRoute);
    const router = inject(Router);
    const auth = inject(AuthService);

    const codigo = route.snapshot.queryParamMap.get('code');
    const state = route.snapshot.queryParamMap.get('state');

    if (!codigo || !state) {
      router.navigateByUrl('/');
      return;
    }

    auth
      .completarLogin(codigo, state)
      .then(() => router.navigateByUrl(auth.destinoPendiente()))
      .catch(() => router.navigateByUrl('/'));
  }
}
```

**`interceptors/auth-interceptor.ts`**

```ts
import { inject } from '@angular/core';
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';
import { AuthService } from '../auth/auth-service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.accessToken();
  const conToken = token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req;

  return next(conToken).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        auth.iniciarLogin(location.pathname);
      }
      return throwError(() => error);
    }),
  );
};
```

**`interceptors/trace-interceptor.ts`**

```ts
import { HttpInterceptorFn } from '@angular/common/http';

export const traceInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req.clone({ setHeaders: { 'X-Trace-ID': crypto.randomUUID() } }));
};
```

**`guards/auth-guard.ts`**

```ts
import { inject } from '@angular/core';
import { CanActivateFn } from '@angular/router';
import { AuthService } from '../auth/auth-service';

export const authGuard: CanActivateFn = async (_route, state) => {
  const auth = inject(AuthService);
  if (auth.autenticado()) {
    return true;
  }
  await auth.iniciarLogin(state.url);
  return false;
};
```

**`guards/rol-guard.ts`**

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../auth/auth-service';

export function rolGuard(...rolesPermitidos: string[]): CanActivateFn {
  return () => {
    const auth = inject(AuthService);
    if (auth.tieneRol(...rolesPermitidos)) {
      return true;
    }
    return inject(Router).parseUrl('/');
  };
}
```

**Producto del paso:** carpeta `core/` con autenticación, interceptores y *guards*.

### 3.5 Crear el layout, las rutas y la lista de productos

**`src/app/core/layout/layout.ts`**

```ts
import { Component, inject } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { AuthService } from '../auth/auth-service';

@Component({
  selector: 'app-layout',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  templateUrl: './layout.html',
})
export class Layout {
  protected readonly auth = inject(AuthService);
}
```

**`src/app/core/layout/layout.html`**

```html
<header>
  <a routerLink="/">pagatu</a>
  @if (auth.autenticado()) {
    <span>{{ auth.nombreUsuario() }}</span>
    <button type="button" (click)="auth.cerrarSesion()">Cerrar sesión</button>
  } @else {
    <button type="button" (click)="auth.iniciarLogin()">Iniciar sesión</button>
  }
</header>

<nav>
  <a routerLink="/" routerLinkActive="activo" [routerLinkActiveOptions]="{ exact: true }">Productos</a>
  <a routerLink="/ordenes/nueva" routerLinkActive="activo">Nueva orden</a>
  <a routerLink="/mis-pedidos" routerLinkActive="activo">Mis pedidos</a>
  @if (auth.tieneRol('ADMIN')) {
    <a routerLink="/pagos" routerLinkActive="activo">Pagos</a>
  }
</nav>

<main>
  <router-outlet />
</main>
```

**`src/app/features/catalogo/producto.model.ts`**

```ts
export interface Producto {
  id: number;
  nombre: string;
  descripcion: string | null;
  precio: number;
  activo: boolean;
  categoria: { id: number; nombre: string };
}
```

**`src/app/features/catalogo/producto-service.ts`**

```ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { Producto } from './producto.model';

@Injectable({ providedIn: 'root' })
export class ProductoService {
  private readonly http = inject(HttpClient);

  listar(): Observable<Producto[]> {
    return this.http.get<Producto[]>(`${environment.apiBaseUrl}/api/v1/productos`);
  }
}
```

**`src/app/features/catalogo/producto-list.ts`**

```ts
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ProductoService } from './producto-service';

@Component({
  selector: 'app-producto-list',
  template: `
    <h2>Productos</h2>
    <table>
      <tr><th>Producto</th><th>Categoría</th><th>Precio</th></tr>
      @for (producto of productos(); track producto.id) {
        <tr><td>{{ producto.nombre }}</td><td>{{ producto.categoria.nombre }}</td><td>{{ producto.precio }}</td></tr>
      }
    </table>
  `,
})
export class ProductoList {
  protected readonly productos = toSignal(inject(ProductoService).listar(), { initialValue: [] });
}
```

**`src/app/app.routes.ts`** (reemplaza)

```ts
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth-guard';
import { rolGuard } from './core/guards/rol-guard';

export const routes: Routes = [
  {
    path: 'auth/callback',
    loadComponent: () => import('./core/auth/auth-callback').then((m) => m.AuthCallback),
  },
  {
    path: '',
    loadComponent: () => import('./core/layout/layout').then((m) => m.Layout),
    children: [
      {
        path: '',
        loadComponent: () => import('./features/catalogo/producto-list').then((m) => m.ProductoList),
      },
      {
        path: 'ordenes/nueva',
        canActivate: [authGuard],
        loadComponent: () => import('./features/ordenes/orden-crear').then((m) => m.OrdenCrear),
      },
      {
        path: 'mis-pedidos',
        canActivate: [authGuard],
        loadComponent: () => import('./features/ordenes/mis-pedidos').then((m) => m.MisPedidos),
      },
      {
        path: 'pagos',
        canActivate: [authGuard, rolGuard('ADMIN')],
        loadComponent: () => import('./features/ordenes/pago-list').then((m) => m.PagoList),
      },
    ],
  },
];
```

La lista de productos no exige sesión, igual que la matriz de S7. Las pantallas de órdenes y pagos se cargan solo cuando se visitan (`loadComponent`).

**Producto del paso:** rutas y layout listos; la compilación espera las pantallas de 3.6 a 3.8.

### 3.6 Crear una orden desde la interfaz

**`src/app/features/ordenes/orden.model.ts`**

```ts
export interface OrdenRequest {
  metodoPago: string;
  detalles: { idProducto: number; cantidad: number }[];
}

export interface DetalleOrden {
  idProducto: number;
  nombreProducto: string | null;
  cantidad: number;
  precioUnitario: number | null;
  subtotal: number | null;
}

export interface Orden {
  id: number;
  idCliente: string;
  fechaCreacion: string;
  estado: string;
  metodoPago: string;
  total: number | null;
  detalles: DetalleOrden[];
}
```

**`src/app/features/ordenes/orden-service.ts`**

```ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { Orden, OrdenRequest } from './orden.model';

@Injectable({ providedIn: 'root' })
export class OrdenService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiBaseUrl}/api/v1/ordenes`;

  crear(request: OrdenRequest): Observable<Orden> {
    return this.http.post<Orden>(this.url, request);
  }

  listar(): Observable<Orden[]> {
    return this.http.get<Orden[]>(this.url);
  }
}
```

**`src/app/features/ordenes/orden-crear.ts`**

```ts
import { Component, inject, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { RouterLink } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { ProductoService } from '../catalogo/producto-service';
import { OrdenService } from './orden-service';
import { Orden } from './orden.model';

@Component({
  selector: 'app-orden-crear',
  imports: [FormsModule, RouterLink],
  templateUrl: './orden-crear.html',
})
export class OrdenCrear {
  private readonly ordenService = inject(OrdenService);
  protected readonly productos = toSignal(inject(ProductoService).listar(), { initialValue: [] });

  protected idProducto: number | null = null;
  protected cantidad = 1;
  protected metodoPago = 'YAPE';
  protected readonly enviando = signal(false);
  protected readonly resultado = signal<Orden | null>(null);
  protected readonly error = signal<string | null>(null);

  confirmar(): void {
    if (this.idProducto === null || this.enviando()) return;
    this.enviando.set(true);
    this.error.set(null);
    this.ordenService
      .crear({ metodoPago: this.metodoPago, detalles: [{ idProducto: this.idProducto, cantidad: this.cantidad }] })
      .subscribe({
        next: (orden) => {
          this.resultado.set(orden);
          this.enviando.set(false);
        },
        error: () => {
          this.error.set('No se pudo registrar la orden. Intenta otra vez.');
          this.enviando.set(false);
        },
      });
  }
}
```

**`src/app/features/ordenes/orden-crear.html`**

```html
<h2>Nueva orden</h2>

@if (resultado(); as orden) {
  @if (orden.estado === 'PENDIENTE_PAGO') {
    <p>Orden #{{ orden.id }} registrada por {{ orden.total }}. Estamos procesando tu pago.</p>
  } @else {
    <p>Orden #{{ orden.id }} registrada, pero no pudimos confirmar los precios. Intenta otra vez en unos minutos.</p>
  }
  <a routerLink="/mis-pedidos">Ver Mis pedidos</a>
} @else {
  <label>
    Producto
    <select [(ngModel)]="idProducto">
      @for (producto of productos(); track producto.id) {
        <option [ngValue]="producto.id">{{ producto.nombre }} - {{ producto.precio }}</option>
      }
    </select>
  </label>
  <label>
    Cantidad
    <input type="number" min="1" [(ngModel)]="cantidad" />
  </label>
  <label>
    Método de pago
    <select [(ngModel)]="metodoPago">
      <option value="YAPE">Yape</option>
      <option value="TARJETA">Tarjeta</option>
      <option value="TARJETA_RECHAZADA">Tarjeta rechazada (prueba)</option>
    </select>
  </label>
  <button type="button" [disabled]="enviando() || idProducto === null" (click)="confirmar()">Comprar</button>
  @if (error()) {
    <p>{{ error() }}</p>
  }
}
```

El botón se desactiva mientras se envía la orden: un segundo clic no crea una segunda orden. El mensaje no dice "pagado", porque todavía no lo está.

Levanta la aplicación:

```powershell
npm start
```

Abre `http://localhost:4200`, entra a **Nueva orden** e inicia sesión con `cliente1` / `cliente123`.

**Producto del paso:** Keycloak muestra su pantalla de inicio de sesión, la aplicación vuelve a **Nueva orden** y la compra responde "Estamos procesando tu pago". En la pestaña **Red**, la petición previa `OPTIONS` y luego el `POST` al puerto `18080` con `Authorization` y `X-Trace-ID`.

**Error frecuente:** la consola del navegador muestra `blocked by CORS policy`. El origen no coincide letra por letra con `pagatu.cors.allowed-origins` (por ejemplo, `127.0.0.1:4200` en vez de `localhost:4200`), o el Gateway no se reinició.

**Error frecuente:** Keycloak responde `Invalid parameter: redirect_uri`. La dirección `http://localhost:4200/auth/callback` no coincide con las *Valid redirect URIs* del cliente `pagatu-frontend` del realm.

### 3.7 Mostrar Mis pedidos con consistencia eventual

**`src/app/features/ordenes/mis-pedidos.ts`**

```ts
import { Component, OnDestroy, OnInit, inject, signal } from '@angular/core';
import { OrdenService } from './orden-service';
import { Orden } from './orden.model';

@Component({
  selector: 'app-mis-pedidos',
  templateUrl: './mis-pedidos.html',
})
export class MisPedidos implements OnInit, OnDestroy {
  private readonly ordenService = inject(OrdenService);
  protected readonly ordenes = signal<Orden[]>([]);
  private intervalo?: ReturnType<typeof setInterval>;

  ngOnInit(): void {
    this.cargar();
    this.intervalo = setInterval(() => {
      if (this.ordenes().some((o) => o.estado === 'PENDIENTE_PAGO')) {
        this.cargar();
      }
    }, 3000);
  }

  ngOnDestroy(): void {
    clearInterval(this.intervalo);
  }

  private cargar(): void {
    this.ordenService.listar().subscribe((ordenes) => this.ordenes.set(ordenes));
  }

  protected etiqueta(estado: string): string {
    switch (estado) {
      case 'PENDIENTE_PAGO':
        return 'Procesando pago…';
      case 'PAGADA':
        return 'Pagado';
      case 'CANCELADA':
        return 'Pago rechazado';
      case 'CARRITO':
        return 'Precios sin confirmar, intenta otra vez';
      default:
        return estado;
    }
  }
}
```

**`src/app/features/ordenes/mis-pedidos.html`**

```html
<h2>Mis pedidos</h2>
<table>
  <tr><th>Orden</th><th>Fecha</th><th>Total</th><th>Estado</th></tr>
  @for (orden of ordenes(); track orden.id) {
    <tr>
      <td>#{{ orden.id }}</td>
      <td>{{ orden.fechaCreacion }}</td>
      <td>{{ orden.total ?? '—' }}</td>
      <td>{{ etiqueta(orden.estado) }}</td>
    </tr>
  } @empty {
    <tr><td colspan="4">Todavía no tienes pedidos.</td></tr>
  }
</table>
```

La lista ya llega filtrada por el servidor con el `sub` del token (S7): la aplicación no filtra nada.

**Producto del paso:** una orden nueva aparece como **Procesando pago…** y cambia sola a **Pagado** sin recargar la página. En la pestaña **Red**, las consultas periódicas se detienen cuando ya no hay pedidos en proceso.

### 3.8 Mostrar los pagos al administrador y probar de punta a punta

**`src/app/features/ordenes/pago-list.ts`**

```ts
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { environment } from '../../../environments/environment';

interface Pago {
  id: number;
  ordenId: number;
  monto: number;
  metodoPago: string;
  estado: string;
  fechaPago: string;
}

@Component({
  selector: 'app-pago-list',
  template: `
    <h2>Pagos</h2>
    <table>
      <tr><th>Orden</th><th>Monto</th><th>Método</th><th>Estado</th><th>Fecha</th></tr>
      @for (pago of pagos(); track pago.id) {
        <tr>
          <td>#{{ pago.ordenId }}</td><td>{{ pago.monto }}</td><td>{{ pago.metodoPago }}</td>
          <td>{{ pago.estado }}</td><td>{{ pago.fechaPago }}</td>
        </tr>
      }
    </table>
  `,
})
export class PagoList {
  protected readonly pagos = toSignal(
    inject(HttpClient).get<Pago[]>(`${environment.apiBaseUrl}/api/v1/pagos`),
    { initialValue: [] },
  );
}
```

Recorre el sistema completo desde el navegador:

1. Como `cliente1`, compra con **Yape**: **Procesando pago…** y luego **Pagado**.
2. Compra con **Tarjeta rechazada**: **Procesando pago…** y luego **Pago rechazado** (la compensación de S9).
3. Detén `pagatu-catalogo-ms` y compra: el mensaje dice que no se pudieron confirmar los precios (el Circuit Breaker de S6). Vuelve a levantarlo.
4. Cierra sesión y entra como `cliente2`: **Mis pedidos** está vacío.
5. Entra como `admin1`: aparece **Pagos** en el menú, con el pago validado y el rechazado. Como `cliente1`, escribe `/pagos` en la barra de direcciones: el *guard* te devuelve al inicio.
6. Copia el `X-Trace-ID` de una petición de compra desde la pestaña **Red** y búscalo en Loki (S10).

**Producto del paso:** los seis recorridos con su captura.

**Reto para quien termina antes** (no está resuelto en la guía): cuando el token vence a los 5 minutos, la siguiente acción redirige a Keycloak. Implementa la renovación con el *refresh token*, como en LP2, para que el usuario no lo note.

### 3.9 Documentar y subir el avance

Crea `clients/pagatu-frontend/README.md` con: requisitos, cómo ejecutarla, qué servicios deben estar levantados y los usuarios de prueba. Verifica que `node_modules/` esté en `.gitignore`.

```powershell
git add .
git commit -m "S11: cliente Angular integrado por el Gateway"
git tag s11
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con `clients/pagatu-frontend`, CORS en el Gateway y la etiqueta `s11`.

**Evidencia de aprendizaje:** petición previa CORS aceptada y rechazada según el origen, inicio de sesión por PKCE, compra pagada y compra rechazada que cambian solas de estado, compra con el catálogo caído, pedidos aislados por usuario, pantalla de pagos solo para `ADMIN` y una petición del navegador seguida en Loki.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Completa **los flujos frontend-backend del proyecto de tu equipo** con seguridad y consumo de APIs protegidas.

1. Integra el cliente web del proyecto con el Gateway propio, con CORS configurado solo para su origen.
2. Implementa el flujo principal de tu dominio desde la interfaz, con inicio de sesión y token en cada petición.
3. Muestra con honestidad un estado intermedio de un proceso asíncrono propio y actualízalo sin recargar.
4. Demuestra una pantalla o acción que cambia según el rol, y que el servidor rechaza la acción aunque se fuerce desde el navegador.

### 4.2 Propósito

Demostrar que el sistema distribuido propio se usa de punta a punta desde un cliente real, sin que el cliente conozca su organización interna.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S11_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué parte de tu interfaz depende de que el proceso sea asíncrono, y cómo evitaste que el usuario crea que algo falló?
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
- El cliente web solo conoce la dirección del Gateway y la del servidor de identidad.
- CORS está configurado en el Gateway, con evidencia de un origen aceptado y uno rechazado.
- El flujo principal del dominio se completa desde la interfaz con una sesión real.
- Un estado intermedio asíncrono se muestra y se actualiza sin recargar.
- Hay evidencia de una diferencia por rol en la interfaz y del rechazo del servidor al forzarla.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué el navegador envía una petición `OPTIONS` antes del `POST`?
2. ¿Por qué CORS se configura en el Gateway y no en cada servicio?
3. ¿Por qué ocultar un botón no protege una acción?
4. ¿Por qué la pantalla de compra no dice "pagado"?
5. ¿Cuándo deja de consultar Mis pedidos, y por qué importa?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Cliente integrado mediante el Gateway* | 25 | Solo usa el Gateway, con CORS aceptado y rechazado demostrados. | Usa el Gateway sin evidencia de CORS. | Llama directo a algún servicio. | No integra el cliente. | |
| 2. Consumo de APIs protegidas* | 25 | Inicio de sesión real, token en cada petición y diferencia por rol verificada en cliente y servidor. | Sesión y token sin diferencia por rol. | Sesión incompleta o token manual. | Sin seguridad. | |
| 3. Flujo de negocio y consistencia eventual en la interfaz* | 25 | Flujo completo con estado intermedio honesto que se actualiza solo. | Flujo completo con actualización manual. | Flujo parcial. | Sin flujo. | |
| 4. Comprensión de la integración frontend* | 25 | Explica origen, CORS, token, roles y consistencia eventual con precisión. | Explica con detalles menores. | Explicación superficial. | No explica su aporte. | |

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

**Resumen breve:** la aplicación web solo conoce el Gateway y Keycloak; el Gateway autoriza su origen y su token, y la interfaz muestra con honestidad un pago que se resuelve después.

**Dinámica participativa:** el docente cambia el origen permitido o detiene un servicio y el grupo predice qué verá el usuario y qué verá la pestaña **Red**.

**Metacognición:** ¿qué te costó más: CORS, el inicio de sesión o mostrar un estado que todavía no es final?

**Proyección:** el sistema robusto de la unidad está completo. En la siguiente sesión lo presentarás y sustentarás en la evaluación de la Unidad II.

## Bibliografía

- Angular. (s. f.). *Angular documentation*. https://angular.dev/
- MDN Web Docs. (s. f.). *Cross-Origin Resource Sharing (CORS)*. Mozilla. https://developer.mozilla.org/es/docs/Web/HTTP/CORS
- Sakimura, N., Bradley, J., & Agarwal, N. (2015). *Proof Key for Code Exchange by OAuth public clients* (RFC 7636). IETF. https://www.rfc-editor.org/rfc/rfc7636
- Spring. (s. f.). *Spring Security reference: CORS*. https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html
