# Guía de Contribución y Gestión de la Configuración — Grupo 6

Este documento define las reglas obligatorias de colaboración del equipo alineadas con la norma **ISO/IEC/IEEE 12207:2008** (Cláusulas **7.2.2 Gestión de la Configuración**, **7.2.3 Aseguramiento de la Calidad** y **7.2.6 Revisión del Software**).

---

## 1. Estrategia de Ramas

- **`main`**: Versiones estables y etiquetadas por hito (`v0.9-s11`, `v1.0-s12`, `v1.3-s14`, `v1.4-s15`, `v2.0-final`). **Nunca se sube código directo a `main`.**
- **`develop`**: Rama de integración continua del equipo. Todo trabajo nuevo sale desde `develop` y se integra mediante **Pull Request (PR)** aprobado.
- **Ramas de trabajo:**
  - `feature/<modulo>-<rol>` — Nuevas funcionalidades o configuraciones (ej. `feature/setup-backend-bd`, `feature/reservas-backend`, `feature/dashboard-frontend`).
  - `fix/<incidencia>` — Corrección de defectos o incidencias de QA (ej. `fix/cruce-horarios-concurrencia`).
  - `docs/<hito>` — Documentación técnica y evidencias (ej. `docs/s11-plan-riesgos`, `docs/s12-srs`).

---

## 2. Flujo de Trabajo Paso a Paso (Para cada integrante)

1. **Revisa tu Issue asignado** en el Tablero Kanban (muévelo a `En progreso`).
2. **Actualiza `develop` localmente:**
   ```bash
   git checkout develop
   git pull origin develop
   ```
3. **Crea tu rama de trabajo desde `develop`:**
   ```bash
   git checkout -b feature/<modulo>-<rol>
   ```
4. **Realiza cambios pequeños y atómicos**, usando *Conventional Commits*:
   ```bash
   git status
   git add <archivos>
   git commit -m "feat(reservas): validar cruce de horarios en transaccion"
   ```
5. **Sube tu rama al repositorio remoto:**
   ```bash
   git push -u origin feature/<modulo>-<rol>
   ```
6. **Abre un Pull Request hacia `develop`:**
   - Completa obligatoriamente la plantilla de PR.
   - Vincula el Issue correspondiente usando `Closes #<numero>`.
   - Asigna al menos **1 revisor par** y mueve la tarjeta a `En revisión/QA`.
7. **Fusión:** Una vez pasen las verificaciones automáticas (CI) y el revisor apruebe el PR, se fusiona a `develop` y la tarjeta pasa a `Completado`.

---

## 3. Convención de Commits (*Conventional Commits*)

Formato obligatorio:

```text
tipo(ámbito): descripción breve en minúsculas y en imperativo
```

### Tipos permitidos
| Tipo | Uso | Ejemplo |
| :--- | :--- | :--- |
| `feat` | Nueva funcionalidad o vista | `feat(frontend): crear vista de disponibilidad de canchas` |
| `fix` | Corrección de errores | `fix(reservas): evitar doble reserva en solicitudes simultaneas` |
| `docs` | Documentación (SRS, acta, manual, README) | `docs(srs): agregar requerimientos funcionales y casos de uso` |
| `test` | Pruebas, colecciones Postman, evidencias V&V | `test(qa): agregar pruebas de casos limite de aforo` |
| `refactor` | Reestructuración sin cambiar comportamiento | `refactor(backend): separar validaciones en services` |
| `chore` | Configuración, dependencias, estructura Git | `chore(backend): configurar express y variables de entorno` |

---

## 4. Tablero Kanban y Gestión de Issues

El proyecto utiliza un tablero Kanban con 5 columnas obligatorias:
1. `Backlog`
2. `Por hacer`
3. `En progreso`
4. `En revisión/QA`
5. `Completado`

Todo Issue debe tener:
- **Etiqueta de rol:** `rol:lider-qa`, `rol:analista`, `rol:backend`, `rol:frontend`
- **Etiqueta de tipo:** `feature`, `bug`, `docs`, `qa`, `chore`
- **Hito (Milestone):** `Semana 11`, `Semana 12`, `Semana 14`, `Semana 15`, `Semana 16`
- **Responsable asignado** y **ID de EDT (`T-01` a `T-13`)** en la descripción.

---

## 5. Control de Calidad y Seguridad

- **Cero secretos en Git:** Nunca subir archivos `.env`, contraseñas ni llaves privadas. Usar únicamente `.env.example`.
- **Revisión semanal de equidad:** El Líder de Proyecto audita semanalmente la participación con `git shortlog -sn` y respalda evidencias en `docs/evidencias/`.
- **Respaldo cruzado (Mitigación R-05):** Parejas de respaldo definidas: Joel ↔ Kevin y Joseph ↔ Derek.
- **Uso transparente de IA (Mitigación R-10 y normativa del sílabo):** Se permite el apoyo de herramientas de IA para generar datos de prueba, redactar borradores o depurar código, pero **es obligatorio declararlo en el PR** y **comprender al 100 % el código o diseño entregado** para sustentarlo en la defensa oral sin asistencia externa.
