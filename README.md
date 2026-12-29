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

## 3. Stack Tecnológico e Integración con el Hub FIS-EPN

Este repositorio se acopla como submódulo oficial **`grupo-6`** dentro del **Sistema Unificado FIS-EPN (`epn-iccd512-sistema-integrado`)**:

- **Entorno y Backend:** `Node.js 24 LTS+` + `Express 5` (`"type": "module"`, montado en `/api/v1/grupo-6`)
- **Base de Datos:** `PostgreSQL 18` (`sga_fis_epn`, esquema aislado **`grupo6`** con referencia a `core.usuarios`)
- **Autenticación y RBAC:** SSO JWT centralizado del Hub + roles globales (`ESTUDIANTE`, `DOCENTE`, `GESTOR`, `ADMIN`) y permiso `ENCARGADO_CANCHAS`
- **Frontend:** HTML5 + CSS3 + JavaScript puro acoplado al Shell compartido (`/shared/*` y `/modulos/grupo-6/`)
- **Documentación Técnica:** Quarto (`.qmd` → PDF) bajo normas `ISO/IEC/IEEE 12207`, `15289`, `29148`, `42010` y `29119`
- **Pruebas y QA (V&V):** Postman / Thunder Client + GitHub Actions CI (`pr-checks.yml` y `docs-check.yml`)
- **Prototipado UI/UX:** Figma / Stitch IA

---

## 4. Estructura del Repositorio

```text
epn-iccd512-grupo6-canchas/
├── .github/                  # Gobierno del repo, plantillas de Issues/PRs y CI
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   ├── pr-checks.yml     # Validación de ramas, Conventional Commits, seguridad y sintaxis JS
│   │   └── docs-check.yml    # Validación automática de documentos Quarto (.qmd -> PDF)
│   ├── CODEOWNERS
│   └── pull_request_template.md
├── docs/                     # Gestión Documental (Quarto .qmd — ISO/IEC/IEEE 12207 / 15289)
│   ├── semana-09/            # Hito Semana 9: Acta de Constitución y Alcance
│   ├── semana-11/            # Hito Semana 11: Cronograma WBS, Riesgos MMMR y ACS
│   ├── semana-12/            # Hito Semana 12: SRS (ISO/IEC/IEEE 29148) y Diseño de BD
│   ├── semana-14/            # Hito Semana 14: Arquitectura e Integración (ISO/IEC/IEEE 42010)
│   ├── semana-16/            # Hito Semana 16: Pruebas V&V y Manual (ISO/IEC/IEEE 29119)
│   └── evidencias/           # Capturas semanales de Git, PRs y Kanban (Anexo B)
├── database/                 # Esquema aislado PostgreSQL 18 (grupo6 en sga_fis_epn)
│   ├── 01_schema.sql         # DDL idempotente del esquema grupo6 (referencia core.usuarios)
│   ├── 02_seed.sql           # Datos iniciales idempotentes del módulo
│   └── backups/              # Scripts de respaldo y restauración (Mitigación R-03)
├── backend/                  # Módulo API REST MVC (Express 5 + ES Modules)
│   ├── package.json          # Configuración ESM ("type": "module") para ejecución standalone
│   ├── .env.example          # Variables de entorno de referencia (solo standalone)
│   └── src/
│       ├── routes/
│       │   └── index.js      # Punto único de montaje para el Hub: createModuleRouter({ pool, auth })
│       ├── controllers/      # Recepción HTTP req/res, lectura de req.user y respuestas JSON
│       ├── services/         # Lógica de negocio (cruces, duplicidad, aforo, transiciones -> 409)
│       ├── models/           # Consultas SQL parametrizadas sobre grupo6.* y transacciones ACID
│       ├── config/           # Configuración auxiliar solo para pruebas standalone
│       ├── app.js            # Wrapper Express solo para pruebas standalone
│       └── server.js         # Entrada HTTP solo para pruebas standalone
├── frontend/                 # Capa de Presentación acoplada al Shell Compartido FIS-EPN
│   ├── module.meta.json      # Manifiesto de navegación y enlaces por rol para el Hub
│   ├── views/                # Vistas HTML5 que consumen /shared/css/epn_fis.css y /shared/js/*
│   ├── styles/
│   │   └── module.css        # Estilos propios encapsulados bajo .mod-grupo6
│   └── scripts/              # Consumo de /api/v1/grupo-6 mediante AuthClient.apiFetch
├── tests/                    # Verificación y Validación (QA - Semana 16)
│   ├── postman/              # Colección y entorno Postman/Thunder Client
│   └── evidencias-vv/        # Evidencias de la Matriz de Casos de Prueba
├── scripts/                  # Automatización de entorno local
├── .gitignore
├── CONTRIBUTING.md
└── README.md
```

---

## 5. Cronograma de Hitos y Líneas Base (ISO/IEC/IEEE 12207 — Cláusula 7.2.2)

| Semana | Hito | Entregable Principal | Etiqueta de Línea Base |
| :---: | :--- | :--- | :---: |
| **S9** | Definición del proyecto | Acta de constitución firmada, alcance y roles | `docs/semana-09` |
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
| 4 | Derek Cahuate | `feature/setup-frontend-ui` | `frontend/views/index.html`, `base.css`/`layout.css` y `frontend/js/config.js` | `feat(frontend): crear estructura base html, estilos globales y config api` | Joel Velez |
| 5 | Joel Velez | `develop` → `main` | Esqueleto `tests/postman/`, consolidación de PRs y etiqueta `v0.9-s11` | `test(qa): agregar estructura inicial postman y cerrar linea base v0.9-s11` | Joseph Cruz |

---

## 7. Normas de Colaboración

Antes de empezar a trabajar en cualquier tarea, revisa **[CONTRIBUTING.md](./CONTRIBUTING.md)** para seguir las reglas obligatorias de ramas, *Conventional Commits*, Pull Requests y uso transparente de IA.
