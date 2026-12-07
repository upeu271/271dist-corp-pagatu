# Brief Técnico del Proyecto

Hito de **S2**: el equipo declara por escrito qué sistema distribuido va a construir ([guía](index.md)). Se publica en el repositorio del equipo y se actualiza solo si el alcance cambia.

## 1. Datos del equipo

- Nombre del equipo:
- Sección:
- Repositorio (URL):
- Topics configurados (sí/no):

| Integrante | Rol o énfasis |
|---|---|
| | |
| | |
| | |

## 2. Dominio del proyecto

- Nombre del proyecto (definido en S1; en minúsculas, sin espacios):
- Package base (`pe.edu.upeu.<proyecto>`):
- Problema o necesidad (2-4 líneas):
- Rubro de comercio electrónico y flujo de extremo a extremo (catálogo → orden → pago):
- Usuarios principales:
- Servicio o sistema externo real que integra (de preferencia, una pasarela de pagos con ambiente de pruebas):
- ¿Continúa un proyecto de un ciclo anterior?:

## 3. Alcance por integrante

Cada integrante tiene dos microservicios; al menos uno transaccional (cabecera-detalle y una regla de negocio). El componente de seguridad no cuenta como transaccional.

| Integrante | Componente transaccional | Componente no transaccional |
|---|---|---|
| | | |
| | | |
| | | |

**Por cada microservicio**, completa:

| Campo | Respuesta |
|---|---|
| Nombre y responsable | |
| Responsabilidad única (una frase) | |
| Qué no hace (pertenece a otro servicio) | |
| Entidad principal o cabecera-detalle | |
| Endpoints iniciales (mínimo 2, método y ruta) | |
| Cómo se comunica con otros (REST, evento o por definir) | |
| Rutas protegidas y roles | |
| Tres requisitos ("el sistema debe...") | |

- Qué sí cubre el proyecto:
- Qué queda fuera de alcance:
