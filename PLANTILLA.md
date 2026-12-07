# Guía de la plantilla

Para docentes y grupos. El [README](README.md) es la presentación del proyecto que entrega cada grupo: se completa con el proyecto propio y no lleva instrucciones.

Antes de entregar, en el `README.md`: reemplaza todos los marcadores `{{ }}`, agrega logo y capturas, y cambia `upeu271/271siglacurso-corp-proyecto` por tu repositorio en la insignia, el enlace **Documentación** y el `git clone`. En **Demo** va la dirección de la demo en producción (`{{URL_PRODUCCION}}`).

## Ejemplos de presentación

Proyectos de referencia para ver cómo se presenta un README terminado:

- [Kampu](https://github.com/soforee/kampu-app)
- [PolloGordo](https://github.com/babela12/PolloGordo)

Úsalos como guía de presentación; el contenido de tu README debe ser el de tu proyecto.

## Nombre de los repositorios

```text
Docente:  <periodo><ciclo o sigla>-corp-<proyecto>
Alumno:   <periodo><ciclo o sigla>-<campus>-<proyecto>
```

| Parte | Qué es | Ejemplos |
|---|---|---|
| `<periodo>` | Año con 2 dígitos y semestre | `271` = 2027-1 |
| `<ciclo o sigla>` | `ciclo3` o `ciclo4` si es proyecto integrador; la sigla del curso si es proyecto sello | `ciclo4`, `dist` |
| `corp` / `<campus>` | El segundo tramo dice de quién es: `corp` (corporativo) es el repo del docente: un solo material para Lima, Juliaca y Tarapoto, que sirve de plantilla; el campus (`lim`, `jul`, `tpp`) es de un grupo | `corp`, `jul`, `lim`, `tpp` |
| `<proyecto>` | Nombre del proyecto, en minúsculas | `bomerp`, `kerp` |

| Tipo de proyecto | Docente (uno para los 3 campus) | Alumno Lima | Alumno Juliaca | Alumno Tarapoto |
|---|---|---|---|---|
| Integrador, ciclo 3 | `271ciclo3-corp-bomstart` | `271ciclo3-lim-kerp` | `271ciclo3-jul-kerp` | `271ciclo3-tpp-kerp` |
| Integrador, ciclo 4 | `271ciclo4-corp-bomerp` | `271ciclo4-lim-kerp` | `271ciclo4-jul-kerp` | `271ciclo4-tpp-kerp` |
| Sello (un curso) | `271dist-corp-pagatu` | `271dist-lim-kerp` | `271dist-jul-kerp` | `271dist-tpp-kerp` |

La organización del periodo es `upeu<periodo>` (`upeu271`). La sección y el número de grupo van en los topics del repositorio (`seccion-g1`, `grupo-<numero>-<nombre-proyecto>`).

## De dónde nace cada repositorio

Cada repositorio nace del anterior con **Use this template**; no se crea vacío ni se copian carpetas a mano.

```mermaid
flowchart TB
    S["271siglacurso-corp-proyecto<br/>(plantilla sello)"] -->|el docente del curso| C["271dist-corp-pagatu<br/>(docente, los 3 campus)"]
    C -->|Use this template| L["271dist-lim-kerp"]
    C -->|Use this template| J["271dist-jul-kerp"]
    C -->|Use this template| T["271dist-tpp-kerp"]
```

La copia es independiente: lo que se cambie después en el repositorio de origen no llega solo a los ya creados.

## Docente

El repositorio `corp` es un solo material para Lima, Juliaca y Tarapoto, y es la plantilla de los grupos.

1. En la organización `upeu271`, el repositorio se llama `271<sigla>-corp-<proyecto>` (ejemplo: `271dist-corp-pagatu`).
2. En *Settings → General*, marca **Template repository**.
3. En `mkdocs.yml`, revisa `site_name`, `site_url` y `repo_url`.
4. Da acceso a los docentes de las sedes con un equipo de la organización; cada cambio entra por *pull request*.

## Estudiante

Un repositorio por grupo.

1. Abre el repositorio `corp` del docente y elige **Use this template → Create a new repository**.
2. Ponle de nombre `271<sigla>-<campus>-<proyecto>` (ejemplo: `271dist-jul-kerp`). Campus: `lim`, `jul` o `tpp`. El proyecto va en minúsculas y sin espacios.
3. Créalo en la cuenta de un integrante del grupo, como público, y agrega a los demás en *Settings → Collaborators*.
4. En `mkdocs.yml`, cambia `site_name` por el nombre de tu proyecto, y `site_url` y `repo_url` por los de tu repositorio:

    ```yaml
    site_name: "KERP"
    site_url: "https://<usuario>.github.io/271dist-jul-kerp/"
    repo_url: "https://github.com/<usuario>/271dist-jul-kerp"
    ```

5. Agrega los topics del repositorio (en la portada, junto a *About*), con los datos de tu grupo:

    ```text
    campus-juliaca
    semestre-2027-1
    linea-software
    tipo-ps
    <sigla>
    seccion-g1
    grupo-<numero>-<nombre-proyecto>
    ```

6. Sube tus cambios a `main`. Cuando termine la acción en *Actions*, activa *Settings → Pages* sobre la rama `gh-pages`.
7. Entrega a tu docente el enlace del repositorio y el del sitio.

## Cómo usar la plantilla

1. Crea tu repositorio con **Use this template** y clónalo.
2. Busca `{{` en todo el proyecto y reemplaza cada marcador. Los que se repiten (curso, unidades, productos) se reemplazan con "reemplazar en todos los archivos".
3. Renombra los archivos `S0N_Tema.md` con el tema real y actualiza `mkdocs.yml`.
4. Borra los comentarios `<!-- ... -->` cuando ya no los necesites (no se ven en el sitio).
5. Prueba el sitio con `mkdocs serve`.

La evaluación de la Unidad I está en S5. Si tu sílabo la pone en S6, intercambia los archivos y ajusta `mkdocs.yml`.

## Sílabos

- `silabo_<sigla>_2026_2.md`: vigente y publicado.
- `silabo_<sigla>_2027_1.md`: borrador en revisión. Está en `.gitignore` y fuera del menú. Al aprobarse: quita el aviso del archivo, borra la línea del `.gitignore` y descomenta su entrada en `mkdocs.yml`.

## Repositorios del periodo 2027-1

| Repositorio | Cuándo usarlo |
|---|---|
| [`271siglacurso-corp-proyecto`](https://github.com/upeu271/271siglacurso-corp-proyecto) | Proyecto sello: un repositorio por curso. Cambia `siglacurso` por la sigla del curso (`271dist`). |
| [`271ciclo3-corp-bomstart`](https://github.com/upeu271/271ciclo3-corp-bomstart) | Proyecto integrador: REQ + BD1 + LP1 en un solo repositorio. |
| [`271ciclo4-corp-bomerp`](https://github.com/upeu271/271ciclo4-corp-bomerp) | Proyecto integrador: ADS + BD2 + LP2 en un solo repositorio. |
