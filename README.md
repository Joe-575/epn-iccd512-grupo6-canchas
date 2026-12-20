# Sistema de Gestión y Reserva de Canchas y Espacios Deportivos — EPN (Grupo 6)

> **Asignatura:** Ingeniería de Software I (`ICCD512`) — Paralelo `GR1CC` — Periodo `2026-B`  
> **Institución:** Escuela Politécnica Nacional (EPN) — Facultad de Ingeniería de Sistemas — Carrera de Computación (RRA20)  
> **Docente:** Ing. Marcos Raúl Córdova Bayas  
> **Estándar Base:** `ISO/IEC/IEEE 12207:2008` (Procesos del Ciclo de Vida del Software)

---

## 1. Descripción del Proyecto

Prototipo funcional web centralizado para la **reserva de canchas y espacios deportivos del campus politécnico por franjas horarias** para grupos estudiantiles registrados.

### Pilares obligatorios del MVP
1. **Gestión de Usuarios y Roles:** Registro e inicio de sesión seguro (JWT) con permisos diferenciados para `Administrador` y `Estudiante` (RBAC).
2. **Gestión de Catálogos y Disponibilidad:** CRUD de espacios deportivos (deporte, ubicación, estado y capacidad máxima) y franjas horarias predefinidas.
3. **Lógica de Negocio y Validaciones Críticas:**
   - Prevención automática de **cruces de horario** en la misma cancha, fecha y franja (validación transaccional en servidor + restricción en PostgreSQL).
   - Prevención de **reservas duplicadas o cruzadas** por un mismo usuario.
   - Control estricto de **aforo máximo** por espacio.
   - Control de transiciones válidas de estado (`Pendiente`, `Aprobada`, `Finalizada`, `Rechazada` / `Cancelada`).
4. **Historial y Reportes Básicos:** Consulta del estado de solicitudes por usuario y generación de reportes resumen de ocupación.

---

## 2. Equipo y Roles

| N.º | Integrante | GitHub | Rol Asignado | Responsabilidades Clave |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Joel Velez** | `@Joe-575` | Líder de Proyecto y Aseguramiento de Calidad (QA) | Cronograma, tablero Kanban, gestión de Git/PRs, matriz de riesgos MMMR, pruebas V&V y despliegue. |
| 2 | **Joseph Cruz** | `@cruzjosephvd` | Analista de Requerimientos y Documentación | Acta de constitución, alcance, SRS, casos de uso, matriz de trazabilidad, control documental y manual de usuario. |
| 3 | **Kevin Azaña** | `@kleft0009` | Arquitecto y Desarrollador Backend | Modelo relacional PostgreSQL, DDL/Seeds, arquitectura multicapa Express, API REST, validaciones transaccionales y reportes SQL. |
| 4 | **Derek Cahuate** | `@DRKca089` | Diseñador UI/UX y Desarrollador Frontend | Wireframes y mockups navegables (Figma/Stitch IA), vistas responsivas HTML5/CSS3/JS, consumo `fetch()` y usabilidad. |

> **Tablero Kanban Oficial:** [SGRC-EPN — Kanban Grupo 6](https://github.com/users/Joe-575/projects/5)

---

## 3. Stack Tecnológico

- **Frontend:** HTML5 + CSS3 + JavaScript (vanilla, responsivo)
- **Backend:** Node.js + Express (API REST versionada `/api/v1/...`)
- **Base de Datos:** PostgreSQL
- **Pruebas y QA (V&V):** Postman / Thunder Client
- **Prototipado UI/UX:** Figma / Stitch IA
- **Despliegue:** Render (Backend + Frontend estático)

---

## 4. Estructura del Repositorio

```text
epn-iccd512-grupo6-canchas/
├── .github/                  # Gobierno del repo, plantillas de Issues/PRs y CI
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   ├── CODEOWNERS
│   └── pull_request_template.md
├── docs/                     # Gestión Documental (ISO/IEC/IEEE 12207 - Cláusula 7.2.1)
│   ├── 01-acta-alcance/      # Hito Semana 9 (Acta firmada y alcance)
│   ├── 02-plan-riesgos/      # Hito Semana 11 (EDT, Riesgos MMMR y ACS)
│   ├── 03-srs-bd/            # Hito Semana 12 (SRS, DER y Diccionario de datos)
│   ├── 04-arquitectura-uiux/ # Hito Semana 14 (Arquitectura, Casos de Uso, Mockups)
│   ├── 05-pruebas-manual/    # Hito Semana 16 (Matriz V&V y Manual de Usuario)
│   └── evidencias/           # Capturas semanales de Git, PRs y Kanban (Anexo B)
├── database/                 # Persistencia e Integridad Relacional (PostgreSQL)
│   ├── schema/               # Scripts DDL, constraints, índices y vistas
│   ├── seeds/                # Datos semilla de desarrollo
│   └── backups/              # Scripts de respaldo y restauración (Mitigación R-03)
├── backend/                  # API REST Multicapa (Node.js + Express)
│   └── src/
│       ├── config/           # Pool PostgreSQL y configuración de entorno
│       ├── routes/           # Endpoints REST (/api/v1/...)
│       ├── middlewares/      # Autenticación JWT, RBAC y errores
│       ├── validators/       # Validación sintáctica de entrada
│       ├── controllers/      # Recepción HTTP req/res
│       ├── services/         # Lógica de negocio (cruces, duplicidad, aforo, estados)
│       ├── repositories/     # Consultas SQL parametrizadas y transacciones ACID
│       └── utils/            # Helpers de fechas, respuestas JSON y bcrypt
├── frontend/                 # Capa de Presentación Responsiva (HTML5 + CSS3 + JS)
│   ├── public/assets/        # Imágenes y hojas de estilo globales
│   ├── views/                # Vistas index, estudiante/ y admin/
│   └── js/                   # config.js, api/, components/ y pages/
├── tests/                    # Verificación y Validación (QA - Semana 16)
│   ├── postman/              # Colección y entorno Postman/Thunder Client
│   └── evidencias-vv/        # Evidencias de la Matriz de Casos de Prueba
├── scripts/                  # Automatización de entorno local (setup-db.sh)
├── .gitignore
├── CONTRIBUTING.md
└── README.md
```

---

## 5. Cronograma de Hitos y Líneas Base (ISO/IEC/IEEE 12207 — Cláusula 7.2.2)

| Semana | Hito | Entregable Principal | Etiqueta de Línea Base |
| :---: | :--- | :--- | :---: |
| **S9** | Definición del proyecto | Acta de constitución firmada, alcance y roles | `docs/01-acta-alcance` |
| **S11** | Avance del proyecto | Cronograma (EDT), Matriz de Riesgos MMMR, Repo Git | `v0.9-s11` |
| **S12** | Revisión de avance (Parcial) | Documento SRS completo y diseño lógico/físico BD | `v1.0-s12` |
| **S14** | Definición del prototipo | Mockups navegables y arquitectura revisada por pares | `v1.3-s14` |
| **S15** | Elaboración del prototipo | MVP funcional integrado con validaciones activas | `v1.4-s15` |
| **S16** | Revisión del prototipo final | Despliegue en Render, Matriz V&V, Manual y Defensa | `v2.0-final` |

> **Procesos ISO/IEC/IEEE 12207 asignados al Grupo 6 (Exposición S14):** Procesos de Apoyo al Software — Parte A: **7.2.1** Documentación, **7.2.2** Configuración, **7.2.3** Aseguramiento de la Calidad, **7.2.4** Verificación y **7.2.5** Validación.

---

## 6. Plan de Primeros Commits (Semana 11 — Línea Base `v0.9-s11`)

| Paso | Integrante | Rama | Entregable Inicial | Commit Convencional | Revisor PR |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Joel Velez | `main` → `develop` | Estructura base, `.gitignore`, `README.md`, `CONTRIBUTING.md`, `.github/` | `chore(repo): inicializar estructura base del proyecto y plantillas git` | Base inicial |
| 2 | Joseph Cruz | `docs/s11-plan-riesgos` | Entregables S9 (`docs/01-acta-alcance/`) e informe S11 (`docs/02-plan-riesgos/`) | `docs(plan): incorporar entregables de semana 9 y plan de riesgos s11` | Joel Velez |
| 3 | Kevin Azaña | `feature/setup-backend-bd` | `backend/package.json`, `.env.example`, `app.js`/`server.js` (`/api/v1/health`), `001_init_tables.sql` | `chore(backend): configurar estructura express, env y esquema inicial sql` | Joel Velez |
| 4 | Derek Cahuate | `feature/setup-frontend-ui` | `frontend/views/index.html`, `base.css`/`layout.css` y `frontend/js/config.js` | `feat(frontend): crear estructura base html, estilos globales y config api` | Kevin Azaña |
| 5 | Joel Velez | `develop` → `main` | Esqueleto `tests/postman/`, consolidación de PRs y etiqueta `v0.9-s11` | `test(qa): agregar estructura inicial postman y cerrar linea base v0.9-s11` | Joseph Cruz |

---

## 7. Normas de Colaboración

Antes de empezar a trabajar en cualquier tarea, revisa **[CONTRIBUTING.md](./CONTRIBUTING.md)** para seguir las reglas obligatorias de ramas, *Conventional Commits*, Pull Requests y uso transparente de IA.
