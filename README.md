# TP DSW — Sistema de Gestión de Gimnasio (MyGymManager)

Repositorio central de documentación y seguimiento del Trabajo Práctico de la materia **Desarrollo de Software (DSW)**.

## Integrantes

- **53796** — Alodi, Milton (com 301)
- **54483** — Borda, Iael (com 301)
- **54449** — Martinez, Ramiro (com 301)
- **52665** — Mistraletti, Alejo (com 303)

---

## Documentación del proyecto

- [**Propuesta y modelo de datos** (`proposal.md`)](./proposal.md): descripción del sistema, diagrama de clases actualizado y alcance funcional.
- [**Minutas de reunión** (`minutas_reunion.md`)](./minutas_reunion.md): registro cronológico de reuniones, decisiones técnicas y avances del equipo.

---

## Repositorios de la aplicación

| Componente | Repositorio | Documentación | Pull Requests | Issues |
| --- | --- | --- | --- | --- |
| **Backend** (Node.js + Express + Prisma + MySQL) | [`AlejoMistra/Back-TP-DSW`](https://github.com/AlejoMistra/Back-TP-DSW) | [`docs/README.md`](https://github.com/AlejoMistra/Back-TP-DSW/blob/main/docs/README.md) · [`docs/API.md`](https://github.com/AlejoMistra/Back-TP-DSW/blob/main/docs/API.md) | [PRs Back](https://github.com/AlejoMistra/Back-TP-DSW/pulls) | [Issues Back](https://github.com/AlejoMistra/Back-TP-DSW/issues) |
| **Frontend** (React 19 + Vite + TypeScript + Tailwind) | [`AlejoMistra/Front-TP-DSW`](https://github.com/AlejoMistra/Front-TP-DSW) | [`docs/README.md`](https://github.com/AlejoMistra/Front-TP-DSW/blob/main/docs/README.md) | [PRs Front](https://github.com/AlejoMistra/Front-TP-DSW/pulls) | [Issues Front](https://github.com/AlejoMistra/Front-TP-DSW/issues) |

---

## Despliegue en producción

- **Frontend (Vercel)**: [https://tp-dsw-front.vercel.app](https://tp-dsw-front.vercel.app)
- **Backend (Render + TiDB Cloud)**: [https://back-tp-dsw-whzb.onrender.com](https://back-tp-dsw-whzb.onrender.com) (`GET /health`)

---

## Metodología de trabajo y seguimiento

El equipo organizó el desarrollo de forma iterativa mediante:

- **GitHub Projects e Issues**: planificación del backlog, asignación de tareas por integrante y seguimiento de avance en los repositorios [`Back-TP-DSW`](https://github.com/AlejoMistra/Back-TP-DSW/issues) y [`Front-TP-DSW`](https://github.com/AlejoMistra/Front-TP-DSW/issues).
- **Minutas de reunión**: relevamiento periódico de acuerdos y decisiones de diseño en [`minutas_reunion.md`](./minutas_reunion.md).
- **Pull Requests y revisión de código**: cada cambio se integra mediante PR vinculado al issue correspondiente.

### Convención de ramas

```markdown
main              → rama principal, siempre estable
develop           → rama de integración de funcionalidades
feature/<issue>   → nueva funcionalidad  (ej: feature/42-crud-socios)
fix/<issue>       → corrección de bug    (ej: fix/57-validacion-form)
```

Cada rama debe asociarse al número de issue correspondiente y mergearse mediante un Pull Request.
