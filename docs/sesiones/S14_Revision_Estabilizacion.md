# S14 - Revisión técnica y estabilización del producto

*Por: Angel Sullon Macalupu @asullom - 2027*

<!-- Guía de redacción: tuteo (Perú); cada sigla se expande la primera vez; la sesión es autocontenida
(no reemplaces figuras ni tablas por enlaces); toda figura y tabla lleva "**Figura N.** / **Tabla N.**" (APA 7)
con numeración continua; contenido adaptado de terceros lleva "*Nota.* Adaptado de...". -->

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

<!-- El problema que motiva la sesión, sin nombrar tecnologías específicas. -->
{{PRESENTACION}}

### 1.2 Índice

<!-- Breve y copiable al sílabo. Cada 2.N debe calzar casi literal con su ítem. -->
1. {{CONCEPTO_1}}.
2. {{CONCEPTO_2}}.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **{{VERBOS}}** {{PROPOSITO}}.

### 1.4 Producto de sesión

<!-- Aquí sí se nombran componentes y tecnologías concretas, con backticks. -->
{{PRODUCTO_DE_SESION}}

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | {{ANTES_DE_CLASE}} | {{MATERIAL}} |
| Clase presencial | {{EN_CLASE}} | Pasos 3.1 a 3.{{N}} de esta guía. |
| Evaluación formativa | {{REVISION}} | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: {{TITULO_DEL_CASO}}

<!-- Si el caso es real, verifica la fuente antes de afirmar hechos. -->
{{CASO}}

**Preguntas de análisis**

**Activación de conocimientos previos**

1. {{PREGUNTA}}

**Comprensión**

1. {{PREGUNTA}}
2. {{PREGUNTA}}

### 1.7 Ubicación en el curso

- Unidad: U3 - Validación y consolidación del producto del curso.
- Producto del curso: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente..
- Producto de unidad: Sistema distribuido de microservicios end-to-end, validado, documentado, estabilizado y defendido técnicamente..
- Avance del producto en esta sesión: {{AVANCE}}.

**Figura 1. Roadmap del producto de la unidad**

<!-- El mismo diagrama en todas las sesiones de la unidad; solo cambian los colores. Vertical (TB). -->
```mermaid
flowchart TB
    A["{{HECHO}}"] --> B["{{HOY}}"] --> C["{{FUTURO}}"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

<!-- Solo los componentes del proyecto que se usan para el producto de hoy. -->
**Figura 2. {{TITULO}}**

```mermaid
flowchart TB
    X["{{COMPONENTE}}"] --> Y["{{COMPONENTE}}"]
```

Lectura del diagrama: {{LECTURA}}

### 2.2 {{CONCEPTO_1}}

<!-- Primero la definición general; después el ejemplo del proyecto. -->
{{DEFINICION}}

{{EJEMPLO_DEL_PROYECTO}}

### 2.3 {{CONCEPTO_2}}

{{DEFINICION}}

{{EJEMPLO_DEL_PROYECTO}}

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** {{ACTIVIDAD_GUIADA}} (Producto de la sesión en 1.4).

**Propósito de la actividad:** {{PARA_QUE}}.

**Orientaciones metodológicas:** {{COMO_SE_TRABAJA}}.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** {{PASO}}.
- **3.3** {{PASO}}.

### 3.1 Verificar el punto de partida

**Producto del paso:** {{PRODUCTO_DEL_PASO}}.

### 3.2 {{PASO}}

**Producto del paso:** {{PRODUCTO_DEL_PASO}}.

<!-- "Error frecuente" solo si es un síntoma que el estudiante puede ver en pantalla. -->
**Error frecuente:** {{SINTOMA_Y_CAUSA}}.

### 3.3 {{PASO}}

**Producto del paso:** {{PRODUCTO_DEL_PASO}}.

**Evidencia de aprendizaje:** {{EVIDENCIA}} (refleja el 1.4).

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

<!-- Siempre sobre el proyecto real del equipo, nunca un ejercicio genérico. -->

### 4.1 Actividad

{{EXTENSION_AUTONOMA}}

1. {{TAREA}}
2. {{TAREA}}

### 4.2 Propósito

{{PROPOSITO}}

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
{{PREGUNTA_DE_REFLEXION}}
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

<!-- Describen lo que se replica de forma autónoma, no las entidades del ejemplo de clase. -->
- El archivo respeta el nombre solicitado.
- {{CRITERIO}}
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. {{PREGUNTA}}
2. {{PREGUNTA}}

### 4.6 Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. {{CRITERIO}}* | 25 | {{A}} | {{B}} | {{C}} | {{D}} | |
| 2. {{CRITERIO}}* | 25 | {{A}} | {{B}} | {{C}} | {{D}} | |
| 3. {{CRITERIO}}* | 25 | {{A}} | {{B}} | {{C}} | {{D}} | |
| 4. Comprensión{{DE_QUE}}* | 25 | {{A}} | {{B}} | {{C}} | {{D}} | |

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

**Resumen breve:** {{RESUMEN}}

**Dinámica participativa:** {{DINAMICA}}

**Metacognición:** {{PREGUNTA}}

**Proyección:** {{SIGUIENTE_SESION}}

## Bibliografía

<!-- APA 7, solo documentos realmente usados. -->
- {{REFERENCIA}}
