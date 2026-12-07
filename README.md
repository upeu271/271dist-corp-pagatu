<!-- Logo: guarda la imagen en docs/assets/logo.png y quita este comentario.
<p align="center">
  <img src="docs/assets/logo.png" alt="{{PROYECTO}}" width="300" />
</p>
-->

<h1 align="center">{{PROYECTO}}</h1>

<!-- Ejemplo: Plataforma distribuida de pedidos y pagos<br />para comercio electrónico -->
<h3 align="center">Plataforma de {{QUE_GESTIONA}}<br />para {{TIPO_DE_ORGANIZACION}}</h3>

<p align="center">Proyecto Sello del curso {{CURSO}}<br />Docente: {{DOCENTE}}</p>

<!-- Iconos de ejemplo: deja solo las tecnologías de tu proyecto (catálogo: https://devicon.dev). -->
<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/angular/angular-original.svg" alt="Angular" height="40" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/spring/spring-original.svg" alt="Spring Boot" height="40" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/java/java-original.svg" alt="Java" height="40" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" height="40" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/keycloak" alt="Keycloak" height="40" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" alt="Docker" height="40" />
</p>

<p align="center">
<!-- Ajusta nombre y versión a las tecnologías de tu proyecto (https://shields.io). -->
  <img src="https://img.shields.io/badge/Angular-22-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 22" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4.0" />
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
  <img src="https://img.shields.io/badge/Seguridad-Keycloak_26-1F2937?style=flat-square&logo=keycloak&logoColor=white" alt="Seguridad Keycloak 26" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <a href="https://github.com/upeu271/271siglacurso-corp-proyecto/actions/workflows/deploy.yml"><img src="https://github.com/upeu271/271siglacurso-corp-proyecto/actions/workflows/deploy.yml/badge.svg" alt="Publicación del sitio" /></a>
</p>

<p align="center">
  <a href="#descripción-general">Descripción</a> &nbsp;·&nbsp;
  <a href="#módulos-principales">Módulos</a> &nbsp;·&nbsp;
  <a href="#roles-y-permisos">Roles</a> &nbsp;·&nbsp;
  <a href="#arquitectura">Arquitectura</a> &nbsp;·&nbsp;
  <a href="#instalación">Instalación</a> &nbsp;·&nbsp;
  <a href="#entregables">Entregables</a> &nbsp;·&nbsp;
  <a href="#equipo">Equipo</a> &nbsp;·&nbsp;
  <a href="https://upeu271.github.io/271siglacurso-corp-proyecto/">Documentación</a> &nbsp;·&nbsp;
  <a href="{{URL_PRODUCCION}}">Demo</a>
</p>

---

## Descripción general

**{{PROYECTO}}** es {{QUE_ES_Y_PARA_QUIEN}}:

- **{{AREA_1}}:** {{QUE_RESUELVE_1}}.
- **{{AREA_2}}:** {{QUE_RESUELVE_2}}.
- **{{AREA_3}}:** {{QUE_RESUELVE_3}}.

<table>
  <tr>
    <td align="center" width="25%"><b>{{CIFRA_1}}</b><br /><sub>{{QUE_MIDE_1}}</sub></td>
    <td align="center" width="25%"><b>{{CIFRA_2}}</b><br /><sub>{{QUE_MIDE_2}}</sub></td>
    <td align="center" width="25%"><b>{{CIFRA_3}}</b><br /><sub>{{QUE_MIDE_3}}</sub></td>
    <td align="center" width="25%"><b>{{CIFRA_4}}</b><br /><sub>{{QUE_MIDE_4}}</sub></td>
  </tr>
</table>

---

## Módulos principales

| # | Módulo | Qué hace | Estado |
|:---:|---|---|:---:|
| 1 | **{{MODULO_1}}** | {{FUNCION_1}} | ⬜ |
| 2 | **{{MODULO_2}}** | {{FUNCION_2}} | ⬜ |
| 3 | **{{MODULO_3}}** | {{FUNCION_3}} | ⬜ |
| 4 | **Seguridad** | Inicio de sesión, roles y permisos | ⬜ |

<sub>⬜ Pendiente &nbsp;·&nbsp; 🟨 En desarrollo &nbsp;·&nbsp; ✅ Terminado</sub>

---

## Roles y permisos

| Rol | Usuario de prueba | Accede a |
|---|---|---|
| **{{ROL_1}}** | `{{USUARIO_PRUEBA_1}}` | {{PERMISOS_1}} |
| **{{ROL_2}}** | `{{USUARIO_PRUEBA_2}}` | {{PERMISOS_2}} |

> Clave de los usuarios de prueba: `{{CLAVE_DE_PRUEBA}}`. Nunca publiques claves reales ni datos de personas reales.

---

## Arquitectura

```mermaid
flowchart LR
    F["{{CLIENTE}}"] -->|HTTP + JWT| B["{{SERVICIO}}"]
    F -->|inicio de sesión| K["Keycloak"]
    B -->|valida el token| K
    K --> P[("PostgreSQL<br/>de Keycloak")]
    B --> D[("{{DATOS}}")]
```

{{ESTILO_DE_ARQUITECTURA}} con {{TECNOLOGIAS}}, con persistencia en {{BASE_DE_DATOS}}.

| Módulo | Responsable | Tipo | Transacción cabecera → detalle |
|---|---|:---:|---|
| `{{modulo_1}}` | {{RESPONSABLE_1}} | Transaccional | `{{Cabecera_1}}` → `{{Detalle_1}}` |
| `{{modulo_2}}` | {{RESPONSABLE_2}} | Transaccional | `{{Cabecera_2}}` → `{{Detalle_2}}` |
| `{{modulo_3}}` | {{RESPONSABLE_3}} | Transaccional | `{{Cabecera_3}}` → `{{Detalle_3}}` |
| `{{modulo_maestro}}` | Común | Maestro | `{{Entidad_A}}`, `{{Entidad_B}}` |

<details open>
<summary><b>Estructura del proyecto</b></summary>
<br />

```text
.
|-- .github/workflows/   publica el sitio en GitHub Pages
|-- docs/
|   |-- index.md         página principal del curso
|   |-- silabo_*.md      sílabos del curso
|   |-- proyecto-sello/  guía, brief, productos U1-U3 y matriz
|   `-- sesiones/        S1 a S16
|-- overrides/
`-- mkdocs.yml
```

</details>

<details>
<summary><b>Tecnologías</b></summary>
<br />

| Capa | Tecnología |
|---|---|
| {{CAPA_1}} | {{TECNOLOGIA_1}} |
| {{CAPA_2}} | {{TECNOLOGIA_2}} |
| Seguridad | Keycloak 26, con su propia base PostgreSQL 17 |

</details>

---

## Instalación

### Requisitos previos

- {{REQUISITO_1}}
- {{REQUISITO_2}}

> Orden de arranque: **base de datos → backend → frontend**.

### 1. Clonar el repositorio

```powershell
git clone https://github.com/upeu271/271siglacurso-corp-proyecto.git
cd 271siglacurso-corp-proyecto
```

### 2. Base de datos

<details>
<summary><b>Ver pasos de la base de datos</b></summary>
<br />

1. Levanta o conéctate a la base de datos: {{COMO_CONECTARSE}}.
2. Ejecuta el script `{{RUTA_SCRIPT}}`.
3. Comprueba: {{COMO_SE_VERIFICA}}.

> ⚠️ Indica aquí si el script borra datos al volver a ejecutarse.

</details>

### 3. Backend

<details>
<summary><b>Ver pasos del backend</b></summary>
<br />

```powershell
cd {{CARPETA_BACKEND}}
{{COMANDO_BACKEND}}
```

- Queda disponible en **{{URL_BACKEND}}**.

| Variable de entorno | Uso |
|---|---|
| `{{VARIABLE}}` | {{PARA_QUE_SIRVE}} |

</details>

### 4. Frontend

<details>
<summary><b>Ver pasos del frontend</b></summary>
<br />

```powershell
cd {{CARPETA_FRONTEND}}
{{COMANDO_FRONTEND}}
```

- Abre **{{URL_FRONTEND}}**.

</details>

---

## Capturas del sistema

<!-- Guarda las capturas en docs/assets/ y reemplaza las direcciones de las imágenes. -->

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://placehold.co/600x340?text=Captura+1" alt="{{PANTALLA_1}}" width="100%" /><br />
      <sub><b>{{PANTALLA_1}}</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://placehold.co/600x340?text=Captura+2" alt="{{PANTALLA_2}}" width="100%" /><br />
      <sub><b>{{PANTALLA_2}}</b></sub>
    </td>
  </tr>
</table>

**Video de demostración:** {{ENLACE_VIDEO}}

---

## Entregables

| Entregable | Descripción | Documento |
|---|---|---|
| Brief técnico | {{DESCRIPCION_BRIEF}} | [Ver documento](docs/proyecto-sello/brief.md) |
| Producto de la Unidad I | {{DESCRIPCION_U1}} | [Ver documento](docs/proyecto-sello/u1-producto.md) |
| Producto de la Unidad II | {{DESCRIPCION_U2}} | [Ver documento](docs/proyecto-sello/u2-producto.md) |
| Producto final (Unidad III) | {{DESCRIPCION_FINAL}} | [Ver documento](docs/proyecto-sello/u3-producto.md) |

---

## Equipo

### Equipo de desarrollo

<!-- Reemplaza "ghost" por el usuario de GitHub de cada integrante (foto y enlace). -->

<div align="center">
<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/ghost">
        <img src="https://github.com/ghost.png?size=100" width="90" alt="{{INTEGRANTE_1}}" /><br />
        <sub><b>{{INTEGRANTE_1}}</b></sub>
      </a><br />
      <sub>@{{USUARIO_1}}</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/ghost">
        <img src="https://github.com/ghost.png?size=100" width="90" alt="{{INTEGRANTE_2}}" /><br />
        <sub><b>{{INTEGRANTE_2}}</b></sub>
      </a><br />
      <sub>@{{USUARIO_2}}</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/ghost">
        <img src="https://github.com/ghost.png?size=100" width="90" alt="{{INTEGRANTE_3}}" /><br />
        <sub><b>{{INTEGRANTE_3}}</b></sub>
      </a><br />
      <sub>@{{USUARIO_3}}</sub>
    </td>
  </tr>
</table>
</div>

### Product Owner, patrocinador y stakeholders

| Rol | Nombre | Organización o cargo | Participación |
|---|---|---|---|
| **Product Owner** | {{PRODUCT_OWNER}} | {{ORGANIZACION}} | Prioriza las funciones y acepta los entregables |
| **Patrocinador** | {{PATROCINADOR}} | {{ORGANIZACION}} | Respalda el proyecto y aporta recursos |
| **Stakeholder: usuario final** | {{USUARIO_FINAL}} | {{ORGANIZACION}} | Usa el sistema y valida que resuelva su necesidad |
| **Stakeholder: {{OTRO_ROL}}** | {{OTRO_STAKEHOLDER}} | {{ORGANIZACION}} | {{SU_INTERES}} |

<sub>Publica nombres de personas externas solo con su autorización.</sub>

---

<p align="center"><sub>¿Vas a crear tu repositorio? Sigue la <a href="PLANTILLA.md">guía de la plantilla</a>.</sub></p>
