# S14 - Revisión técnica y estabilización del producto

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un sistema que solo funciona en el equipo de quien lo construyó no es un producto: es una demostración que depende de una persona. Quien recibe el repositorio necesita levantarlo siguiendo solo lo escrito, saber que cada pieza está sana y saber qué hacer cuando algo falla. En esta sesión pruebas el proyecto como si lo vieras por primera vez, corriges la documentación contra el código y preparas la demostración y la explicación técnica de la defensa.

### 1.2 Índice

1. Estabilizar: de "funciona" a "se puede reproducir".
2. Documentación verificada contra el código.
3. Manual de ejecución y problemas conocidos.
4. Guion de demostración y evidencias.
5. Repositorio final y decisiones de arquitectura.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Estabilizar y documentar** el producto para que otra persona lo ejecute, lo verifique y lo demuestre sin ayuda del autor.

### 1.4 Producto de sesión

`README.md` raíz verificado sobre un clon limpio, `docs/manual-ejecucion.md` con orden de arranque, verificación por componente y problemas conocidos, la matriz de S13 en verde sobre el clon limpio, `docs/guion-demostracion.md` con tiempos y plan alternativo, la lista de comprobación del repositorio final y `docs/decisiones-arquitectura.md` con cada decisión y su costo.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Leer el `README.md` raíz como alguien que nunca vio el proyecto y anotar cada comando, ruta y puerto que cita, sin ejecutar nada. | `README.md` raíz, bitácora de S13 y esta guía. |
| Clase presencial | El docente muestra la prueba sobre un clon limpio; cada estudiante sigue el README al pie de la letra, registra cada punto donde tuvo que adivinar, corrige la documentación y prepara su guion. | Pasos 3.1 a 3.8 de esta guía. |
| Evaluación formativa | Revisión del README corregido, del manual y del guion ensayado. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: cinco copias de seguridad y ninguna probada

En enero de 2017, durante un incidente, un ingeniero de GitLab borró por error el directorio de datos de su base de datos principal de producción. Al intentar restaurar, el equipo descubrió que de sus cinco mecanismos de copia de seguridad ninguno funcionaba como se esperaba; terminaron recuperando desde una copia de seis horas antes y perdieron datos de proyectos, comentarios y usuarios de ese intervalo. Su informe público reconoce que nadie comprobaba con regularidad que esos mecanismos funcionaran: existían, pero no se probaban restaurando.

*Nota.* Adaptado de *Postmortem of database outage of January 31*, por GitLab, 2017 (https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/).

**Activación de conocimientos previos**

En S13 ejecutaste la matriz sobre el sistema que ya tenías levantado. ¿Qué cosas de tu equipo no están escritas en ningún lugar del repositorio?

**Comprensión**

¿Qué prueba demostraría que la documentación de tu proyecto sirve, en lugar de solo existir?

### 1.7 Ubicación en el curso

- Unidad: U3 - Validación y consolidación del producto del curso.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Producto de unidad: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente.
- Avance del producto en esta sesión: producto reproducible, documentado y con su demostración preparada.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Validación end-to-end"] --> B["S14: Revisión y estabilización"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del repositorio a la defensa**

```mermaid
flowchart TB
    R["Repositorio en GitHub"] -->|git clone en carpeta nueva| C["Clon limpio"]
    C -->|"seguir README y manual"| S["Sistema levantado"]
    S -->|"e2e-pagatu.ps1"| V["Matriz en verde"]
    V --> G["Guion de demostración ensayado"]
    G --> D["Defensa en S15"]
    C -.->|"lo que falló al seguirlo"| B["Bitácora y documentación corregida"]
    B -.-> R
```

Lectura del diagrama: la prueba parte del repositorio remoto, no de tu carpeta de trabajo. Lo que falle al seguir la documentación se corrige en el repositorio y se vuelve a probar. Solo con la matriz en verde sobre el clon limpio se prepara la demostración.

### 2.2 Estabilizar: de "funciona" a "se puede reproducir"

**Estabilizar** no es agregar funcionalidad: es reducir la dependencia del autor. Un producto está estabilizado cuando otra persona, con solo el repositorio y su documentación, obtiene el mismo resultado sin preguntar nada. La prueba es concreta: **seguir la documentación al pie de la letra en un entorno limpio y registrar cada punto donde hubo que adivinar**.

Un entorno con contenedores, volúmenes o dependencias ya descargadas oculta justamente lo que la documentación olvidó decir.

### 2.3 Documentación verificada contra el código

Cada afirmación de la documentación se escribe cuando es cierta y deja de serlo cuando el código cambia, sin que nada falle. Las que envejecen más rápido son las que nombran **rutas**, **puertos**, **comandos** y **estados** ("pendiente", "todavía no").

**Tabla 2. Qué envejece y cómo se comprueba**

| Tipo de afirmación | Ejemplo | Cómo se comprueba |
|---|---|---|
| Ruta | `cd services/pagatu-pago-ms` | `Test-Path` de esa ruta. |
| Puerto | "Eureka en `18761`" | Abrir la dirección. |
| Comando | `docker compose -f compose-dev.yml up -d` | Ejecutarlo en el clon limpio. |
| Estado | "Kafka (pendiente)" | La carpeta existe y el componente arranca. |

### 2.4 Manual de ejecución y problemas conocidos

El `README.md` responde qué es el proyecto. El **manual de ejecución** responde cómo levantarlo, cómo saber que funciona y qué hacer cuando no. Tiene cinco partes: requisitos, orden de arranque, verificación por componente, cómo detener, y **problemas conocidos**, cada uno con síntoma, causa y solución. Los problemas conocidos no se inventan: salen de lo que falló de verdad.

### 2.5 Guion de demostración y evidencias

Una demostración falla por mostrar demasiado, por un paso que depende de otro que no está listo o por no tener plan cuando algo falla en vivo. El **guion** asigna a cada paso su tiempo, su comando exacto, lo que debe verse y un **plan alternativo**: una captura o un video corto, con fecha, preparado antes.

### 2.6 Repositorio final y decisiones de arquitectura

El repositorio es lo único que otra persona recibe. Se revisa como un producto: una etiqueta por sesión de construcción, nada versionado que no deba estarlo (registros, dependencias, claves reales) y un historial de *commits* coherente con las fechas de las evidencias.

La **explicación técnica de la arquitectura** no repite qué hace cada componente; explica **qué se decidió, por qué y qué se pierde** con cada decisión. Una decisión sin su costo es una preferencia.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** revisión técnica guiada del producto sobre un clon limpio y preparación de su defensa (Producto de la sesión en 1.4).

**Propósito de la actividad:** que el producto se pueda levantar, verificar y demostrar sin depender de quien lo construyó.

**Orientaciones metodológicas:** primero se sigue la documentación sin corregir nada, solo anotando; después se corrige y se vuelve a probar. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Preparar un entorno limpio.
- **3.2** Seguir el README al pie de la letra.
- **3.3** Corregir la documentación y comprobar la deriva.
- **3.4** Redactar el manual de ejecución.
- **3.5** Aceptar el producto con la matriz de S13.
- **3.6** Preparar y ensayar el guion de demostración.
- **3.7** Revisar el repositorio final.
- **3.8** Redactar las decisiones de arquitectura y subir el avance.

### 3.1 Preparar un entorno limpio

Detén todo lo que tengas de `pagatu`: `Ctrl+C` en cada terminal de `mvnw` y los contenedores:

```powershell
docker stop (docker ps --filter "name=pagatu-" -q)
```

Clona el repositorio de tu equipo en una carpeta nueva:

```powershell
cd $HOME\Desktop
git clone https://github.com/<usuario>/<repositorio>.git revision-s14
cd revision-s14
java --version
docker version
node --version
```

**Producto del paso:** clon nuevo, sin nada ejecutado, y versiones de Java, Docker y Node anotadas.

**Error frecuente:** hacer la prueba en la carpeta de trabajo "porque ya estaba todo levantado". Esa carpeta tiene estado que la documentación no menciona y oculta lo que esta prueba busca.

### 3.2 Seguir el README al pie de la letra

Sigue el `README.md` raíz en orden, ejecutando cada bloque tal como está escrito, **sin corregir nada sobre la marcha**. Anota cada punto donde:

- un comando falla o una ruta no existe;
- tuviste que hacer algo que el README no dice (crear una carpeta, esperar, levantar algo antes);
- un puerto o una dirección no coincide;
- el README dice "pendiente" de algo que ya existe, o al revés.

**Tabla 3. Registro de la prueba (ejemplo de formato)**

| # | Paso del README | Qué pasó | Qué tuve que hacer |
|---|---|---|---|
| 1 | Levantar servicios | `pagatu-orden-ms` no encuentra su configuración. | Levantar antes `pagatu-config`, que el README menciona después. |
| 2 | ... | ... | ... |

**Producto del paso:** lista de cada punto donde hubo que adivinar. Una lista vacía también es un resultado, si se comprueba con la matriz de 3.5.

### 3.3 Corregir la documentación y comprobar la deriva

Corrige cada punto de 3.2 con el cambio mínimo que lo vuelve cierto. Luego comprueba con un método repetible que toda ruta citada existe:

```powershell
$rutas = "infra/pagatu-config", "infra/pagatu-eureka", "infra/pagatu-gateway",
         "services/pagatu-catalogo-ms", "services/pagatu-orden-ms", "services/pagatu-pago-ms",
         "kafka", "keycloak", "obs", "clients/pagatu-frontend", "e2e"
foreach ($ruta in $rutas) { "{0,-30} {1}" -f $ruta, (Test-Path $ruta) }
```

Y busca palabras que delatan un estado envejecido:

```powershell
git grep -n -i -E "pendiente|todavía no|aún no|próxima sesión" -- README.md docs/
```

Cada coincidencia no es un error, pero exige comprobar contra el código si sigue siendo cierta.

**Producto del paso:** README corregido, todas las rutas en `True` y cada coincidencia revisada.

### 3.4 Redactar el manual de ejecución

**`docs/manual-ejecucion.md`** (nuevo), con estas secciones:

1. **Requisitos:** Java 21, Docker Desktop, Node 22 y la memoria libre recomendada.
2. **Orden de arranque:** la Tabla 4 de S13, con el comando exacto de cada fila.
3. **Verificación por componente:**

**Tabla 4. Verificación por componente**

| Componente | Cómo verificarlo | Resultado esperado |
|---|---|---|
| `pagatu-config` | `http://localhost:18888/pagatu-catalogo-ms/dev` | JSON con sus propiedades. |
| `pagatu-eureka` | `http://localhost:18761` | Gateway, catálogo, orden y pago `UP`. |
| Servicios | `http://localhost:8080/actuator/health/readiness` (y `8082`, `8086`) | `{"status":"UP"}` |
| `pagatu-gateway` | `GET http://localhost:18080/api/v1/productos` | `200` |
| Keycloak | `http://localhost:18180/realms/pagatu/.well-known/openid-configuration` | JSON del realm. |
| Kafka | Kafka UI en `http://localhost:18085` | Clúster `pagatu-dev` con sus dos topics. |
| Observabilidad | Grafana en `http://localhost:13000` | Tablero `pagatu - diagnóstico` con datos. |
| Cliente web | `http://localhost:4200` | Lista de productos sin iniciar sesión. |

4. **Cómo detener:** `Ctrl+C` en cada servicio y `docker compose ... down` en cada carpeta, en orden inverso.
5. **Problemas conocidos:**

**Tabla 5. Problemas conocidos de `pagatu` en desarrollo**

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Un servicio arranca en el puerto `8080` en vez del suyo. | Arrancó antes que `pagatu-config` y usó sus valores por defecto. | Levantar `pagatu-config` primero y reiniciar el servicio. |
| Una petición con token que funcionaba responde `401`. | El token vence a los 5 minutos. | Pedir un token nuevo. |
| Una orden se queda en `PENDIENTE_PAGO`. | Kafka o `pagatu-pago-ms` no estaban arriba. | Revisar Kafka UI y el *lag* del grupo `pagatu-pago-ms`. |
| El realm no tiene un cambio hecho en `pagatu-realm.json`. | La importación ignora un realm que ya existe. | `docker compose -f compose-dev.yml down -v` en `keycloak/`. |
| Loki no muestra un servicio. | Su carpeta `logs` no existía cuando arrancó Promtail. | Reiniciar Promtail tras levantar el servicio. |

Agrega los que encontraste en 3.2. El README raíz enlaza al manual.

**Producto del paso:** manual de ejecución con las cinco secciones.

### 3.5 Aceptar el producto con la matriz de S13

Con el sistema levantado siguiendo solo el manual, en el clon limpio:

```powershell
.\e2e\e2e-pagatu.ps1
```

**Producto del paso:** los diez casos en `PASA` sobre el clon limpio. Es la prueba de que la documentación alcanza para obtener un sistema correcto.

**Error frecuente:** E2E-04 o E2E-05 quedan en `PENDIENTE_PAGO` solo en la primera ejecución. Los consumidores de Kafka tardan unos segundos en recibir sus particiones al arrancar; si la segunda ejecución pasa, agrégalo a los problemas conocidos con la espera recomendada.

### 3.6 Preparar y ensayar el guion de demostración

**`docs/guion-demostracion.md`** (nuevo), una fila por paso:

**Tabla 6. Guion de demostración (ejemplo de `pagatu`)**

| Min. | Qué se muestra | Cómo | Qué debe verse | Plan alternativo |
|---:|---|---|---|---|
| 0-1 | Sistema levantado | Panel de Eureka | Cuatro componentes `UP`. | Captura con fecha. |
| 1-3 | Compra completa | Cliente web: Nueva orden y Mis pedidos | **Procesando pago…** y luego **Pagado**, sin recargar. | Video corto del recorrido. |
| 3-4 | Compensación | Compra con Tarjeta rechazada | **Pago rechazado**. | Captura de Kafka UI con `pago.fallido`. |
| 4-5 | Resiliencia | Detener el catálogo y comprar | Orden sin precios confirmados, sin error. | Captura de `/actuator/circuitbreakers` en `OPEN`. |
| 5-6 | Seguridad | Entrar como `cliente2` y luego como `admin1` | Pedidos vacíos; menú **Pagos** solo para el administrador. | Ejecución de la matriz con E2E-06 a E2E-09. |
| 6-7 | Observabilidad | Tablero y búsqueda por traza en Loki | Instancias vivas y la traza en dos servicios. | Captura del tablero. |
| 7-8 | Calidad | `e2e-pagatu.ps1` | Diez casos `PASA`. | Captura con fecha de la ejecución de 3.5. |

Ensaya el guion completo con cronómetro y recorta lo que no entre. Todo plan alternativo debe existir **antes** de la demostración.

**Producto del paso:** guion ensayado, con sus planes alternativos guardados en `docs/evidencias/`.

### 3.7 Revisar el repositorio final

**Tabla 7. Lista de comprobación del repositorio final**

| Punto | Cómo comprobarlo |
|---|---|
| Una etiqueta por sesión de construcción | `git tag`: `s01` a `s04`, `s06` a `s11`, `s13`, `s14`. |
| Nada versionado que no deba | `git status --short` limpio tras ejecutar el sistema; `target/`, `logs/`, `node_modules/` y `.env` en `.gitignore`. |
| Sin secretos reales | `git grep -n -i -E "password\|secret"`: cada coincidencia es un valor de laboratorio documentado como tal. |
| Responsabilidades declaradas | Cada servicio tiene en su `README.md` su responsabilidad y lo que no hace. |
| Historial coherente con las evidencias | Las fechas de las capturas no son anteriores a los *commits* que respaldan. |
| Documentación publicada | El sitio del repositorio muestra el producto de las tres unidades. |

**Producto del paso:** lista completada, con cada punto comprobado.

### 3.8 Redactar las decisiones de arquitectura y subir el avance

**`docs/decisiones-arquitectura.md`** (nuevo), una fila por decisión:

**Tabla 8. Decisiones de arquitectura de `pagatu` y su costo**

| Decisión | Por qué | Qué se pierde |
|---|---|---|
| Una base de datos por servicio. | Cada servicio es dueño de sus datos y se despliega solo (S1). | No hay consultas que unan datos de dos servicios; la orden copia el precio. |
| Un solo punto de entrada. | Los clientes no cambian cuando cambian los servicios (S4). | Si el Gateway cae, todo el sistema queda sin entrada. |
| Circuit Breaker con respuesta de negocio. | La caída del catálogo no detiene las ventas (S6). | Algunas órdenes quedan sin precio confirmado. |
| Identidad emitida por Keycloak, `idCliente` igual a `sub`. | El usuario no puede cambiar su identidad (S7). | Los datos de órdenes dependen del identificador de otro sistema. |
| Orden y pago coordinados por eventos. | Cada uno funciona aunque el otro esté detenido (S8). | La consistencia es eventual: hay un tiempo en `PENDIENTE_PAGO`. |
| Compensación en vez de transacción distribuida. | No se bloquean servicios esperando a otros (S9). | Sin Outbox, un evento puede perderse si un servicio cae entre guardar y publicar. |
| Cada servicio verifica el rol de sus datos. | Defensa en profundidad (S13). | La regla se repite en el Gateway y en el servicio. |

```powershell
git add .
git commit -m "S14: manual, guion y decisiones de arquitectura"
git tag s14
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con la documentación de estabilización y la etiqueta `s14`.

**Evidencia de aprendizaje:** registro de la prueba sobre el clon limpio, README corregido y verificado, manual de ejecución, matriz en verde sobre el clon limpio, guion ensayado con sus planes alternativos, lista del repositorio final completada y decisiones de arquitectura con su costo.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Deja **el producto de tu equipo** listo para su defensa.

1. Pide a un compañero de otro equipo que levante tu producto con solo tu README y tu manual, y registra cada pregunta que te hizo.
2. Corrige la documentación hasta que esa persona lo levante sin preguntar, y ejecute tu matriz en verde.
3. Refina el manual de ejecución y el guion de demostración, con sus planes alternativos.
4. Completa la explicación técnica con al menos cuatro decisiones propias y su costo.

### 4.2 Propósito

Demostrar que el producto propio se puede reproducir, verificar y explicar sin la presencia de quien lo construyó.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de curso del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S14_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué pregunta te hizo quien levantó tu producto que tu documentación no respondía, y por qué no la habías visto?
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
- Hay evidencia de que otra persona levantó el producto con solo la documentación, y de las preguntas que hizo.
- El manual incluye orden de arranque, verificación por componente y problemas conocidos reales.
- La matriz de pruebas pasa sobre un clon limpio.
- El guion tiene tiempos, comandos y planes alternativos ya preparados.
- La explicación técnica tiene al menos cuatro decisiones propias con su costo.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre el README y el manual de ejecución de tu producto?
2. ¿Cómo comprobaste que tu documentación sigue siendo cierta?
3. ¿Qué problema conocido de tu producto puede vivir quien lo levante, y cómo lo resuelve?
4. ¿Qué harás en la defensa si un paso de la demostración falla?
5. ¿Qué pierde tu producto con la decisión de arquitectura que más defiendes?

### 4.6 Rúbrica de evaluación

**Tabla 9. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Despliegue local reproducible* | 25 | Otra persona lo levanta con la documentación y la matriz pasa en un clon limpio. | Se levanta con preguntas menores. | Se levanta solo con ayuda del autor. | No se levanta. | |
| 2. Documentación y manual de ejecución* | 25 | README verificado y manual completo con problemas conocidos reales. | Manual con secciones incompletas. | Solo README. | Documentación desactualizada. | |
| 3. Guion de demostración y evidencias* | 25 | Guion ensayado con tiempos y planes alternativos preparados. | Guion sin planes alternativos. | Lista de pasos sin tiempos. | Sin guion. | |
| 4. Explicación técnica de la arquitectura* | 25 | Cuatro o más decisiones propias con su porqué y su costo. | Decisiones sin costo explícito. | Descripción de componentes en vez de decisiones. | Sin explicación. | |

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

**Resumen breve:** el producto se probó como lo recibiría otra persona: desde un clon limpio, siguiendo solo lo escrito, con la matriz como criterio de aceptación; la documentación quedó verificada y la defensa preparada.

**Dinámica participativa:** los equipos intercambian su manual y cada uno intenta levantar el producto del otro durante diez minutos.

**Metacognición:** ¿qué sabías de tu producto que no estaba escrito en ningún lugar?

**Proyección:** en la siguiente sesión presentarás y sustentarás el producto final en la evaluación de la Unidad III.

## Bibliografía

- GitLab. (2017, 10 de febrero). *Postmortem of database outage of January 31*. https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
- Nygard, M. T. (2018). *Release it! Design and deploy production-ready software* (2.ª ed.). Pragmatic Bookshelf.
