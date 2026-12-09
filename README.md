<div align="center">
  <img src="./docs/logo.svg" alt="Logo de SkillUp Campus" width="110" />

  <h1>SkillUp Campus</h1>

  <p>
    Plataforma de e-learning para inscribirte a cursos, avanzar clase a clase y seguir tu progreso.
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
    <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5" />
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Node.js-24-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js 24" />
  </p>

  <img src="./docs/screenshots/home.webp" alt="Landing de SkillUp Campus" width="900" />
</div>

## Sobre el proyecto

SkillUp Campus es una plataforma de e-learning donde los estudiantes pueden inscribirse a cursos, avanzar por sus módulos clase a clase y seguir su progreso. Un proyecto **MVP de 8 semanas**.

## Tipos de usuario

La plataforma tiene 3 tipos de usuario y cada uno tiene su propio panel:

| Rol            | Qué puede hacer                                                                                                                                                       | Acceso                                     |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **Estudiante** | Se inscribe a un curso, que está dividido en módulos, y marca cada clase como completada para seguir su progreso.                                                     | Registro público, `/login`                 |
| **Docente**    | Administra sus cursos asignados, pudiendo agregar o quitar módulos y clases, y sigue el avance de sus estudiantes.                                                    | `/login`                                   |
| **Admin**      | Gestiona el contenido general de la plataforma y ve estadísticas como docentes y estudiantes, ingresos, estudiantes activos, cursos más vendidos, etc.                 | `/admin/login`, sin registro ni Google     |

El estudiante es el único rol que se puede crear desde el registro público. El acceso del admin es interno.

## Capturas

### Sitio público

| Catálogo                                                     | Detalle del curso                                                     |
| ------------------------------------------------------------ | --------------------------------------------------------------------- |
| ![Catálogo de cursos](./docs/screenshots/catalog.webp)       | ![Detalle de un curso](./docs/screenshots/course-detail.webp)         |

### Estudiante

| Mi panel                                                              | Vista de clases                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| ![Panel del estudiante](./docs/screenshots/student-dashboard.webp)    | ![Vista de clases](./docs/screenshots/student-lesson.webp)            |

### Docente y admin

| Panel del docente                                                     | Panel del admin                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| ![Panel del docente](./docs/screenshots/teacher-dashboard.webp)       | ![Panel del admin](./docs/screenshots/admin-dashboard.webp)           |

## Alcance

- Panel del estudiante.
- Panel del docente.
- Panel del admin.
- Reportes básicos.

## Stack

| Parte                       | Tecnologías                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------ |
| [`frontend/`](./frontend)   | React 19, React Router, Vite, TypeScript, Zustand, Recharts                          |
| [`backend/`](./backend)     | Node.js 24, Express 5, PostgreSQL, Drizzle ORM, Zod, OpenAPI con Swagger UI          |

Las dos partes usan [pnpm](https://pnpm.io/es) como manejador de paquetes. Cada una tiene su propio README con el detalle de su arquitectura y herramientas.

## Cómo empezar

1. Levantá el backend siguiendo [`backend/README.md`](./backend/README.md).
2. Levantá el frontend siguiendo [`frontend/README.md`](./frontend/README.md).
3. Abrí <http://localhost:5173>.
