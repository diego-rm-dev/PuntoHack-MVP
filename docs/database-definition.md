# Documento de Modelo de Datos – PuntoHack MVP Pro

## 1. Introducción

Este documento describe el **modelo de datos relacional** del MVP Pro de PuntoHack, basado en PostgreSQL.

El objetivo es:

- Definir claramente cada tabla, sus campos y relaciones.
- Alinear el modelo con los flujos funcionales de:
    - Participante (Hacker)
    - Juez
    - Organizador / Admin
    - Sponsor / Empresa
- Proveer un **ERM en formato Eraser** como fuente de verdad visual para el diseño y la implementación (Prisma, migraciones, etc.).

El modelo está organizado en tres grandes dominios:

1. **Core de hackathon y participación**
2. **Evaluación y jueces**
3. **Sponsors, organizaciones y challenges**

---

## 2. Descripción de tablas

### 2.1. `perfiles`

**Propósito**
Representa la identidad interna de los usuarios en PuntoHack. Es el puente entre el sistema de autenticación (Clerk) y el dominio de negocio (hackathones, equipos, jueces, sponsors).

**Campos**

- `id string pk`
Identificador interno único del perfil (cuid/uuid). Es el valor referenciado desde la mayoría de las relaciones.
- `user_id string`
ID del usuario en Clerk. Permite vincular la sesión autenticada con el perfil interno.
- `nombre string`
Nombre del usuario mostrado en la plataforma.
- `rol string`
Rol global de la cuenta: `PARTICIPANT`, `JUDGE`, `ORGANIZER`, `ADMIN`, `SPONSOR`.
Este rol alimenta las decisiones de RBAC (qué paneles y acciones tiene disponibles).
- `creado_en timestamp`
Fecha y hora de creación del perfil.

**Relaciones**

- Referenciado por:
    - `participaciones_hackathon.perfil_id`
    - `miembros_equipo.perfil_id`
    - `puntuaciones.juez_id`
    - `jueces_hackathon.perfil_id`
    - `asignaciones_juez_submission.juez_id`
    - `miembros_organizacion.perfil_id`
    - `shortlists_sponsor.perfil_id`

**Uso típico**

- Al loguearse con Clerk, se busca/crea un registro en `perfiles`.
- Como origen de verdad para el rol del usuario en la app.
- Para asociar acciones de usuario a entidades del dominio (equipos, puntuaciones, organizaciones, etc.).

---

### 2.2. `hackathones`

**Propósito**
Modela cada hackathon gestionado en la plataforma, con su configuración básica, estado y ventanas de tiempo.

**Campos**

- `id string pk`
Identificador único del hackathon.
- `nombre string`
Nombre del evento (ej. “PuntoHack LATAM 2025”).
- `slug string`
Identificador legible para URLs (`/hackathons/puntohack-latam-2025`). Debe ser único.
- `descripcion string`
Descripción general, reglas, contexto del evento.
- `estado string`
Estado del ciclo de vida del hackathon:
`DRAFT`, `REGISTRATION`, `RUNNING`, `JUDGING`, `FINISHED`.
- Ventanas de tiempo:
    - `inicia_en timestamp`
    - `termina_en timestamp`
    - `registro_abre_en timestamp`
    - `registro_cierra_en timestamp`
    - `evaluacion_inicia_en timestamp`
    - `evaluacion_finaliza_en timestamp`
- `creado_en timestamp`
Fecha de creación del registro.

**Relaciones**

- Referenciado por:
    - `participaciones_hackathon.hackathon_id`
    - `equipos.hackathon_id`
    - `submissions.hackathon_id`
    - `criterios.hackathon_id`
    - `puntuaciones.hackathon_id`
    - `jueces_hackathon.hackathon_id`
    - `patrocinios.hackathon_id`
    - `challenges.hackathon_id`

**Uso típico**

- Pantalla de lista de hackathones en `/dashboard`.
- Control de permisos por estado:
    - `REGISTRATION` → permite inscripción.
    - `RUNNING` → permite crear/editar submissions.
    - `JUDGING` → permite a jueces puntuar.
    - `FINISHED` → todo en modo solo lectura.
- Búsquedas por `slug` para construir rutas amigables.

---

### 2.3. `participaciones_hackathon`

**Propósito**
Registra que un perfil está inscrito formalmente en un hackathon, independientemente de si ya pertenece o no a un equipo.

**Campos**

- `id string pk`
- `hackathon_id string` – FK a `hackathones.id`.
- `perfil_id string` – FK a `perfiles.id`.
- `creado_en timestamp`

**Relaciones**

- `participaciones_hackathon.hackathon_id > hackathones.id`
- `participaciones_hackathon.perfil_id > perfiles.id`

**Uso típico**

- Cuando un participante hace “Unirme a este hackathon”.
- Para validar:
    - Que solo usuarios inscritos puedan crear equipo o unirse a uno en ese hackathon.
- Para estadísticas:
    - Número de participantes por hackathon.

---

### 2.4. `equipos`

**Propósito**
Representa un equipo dentro de un hackathon específico.

**Campos**

- `id string pk`
- `hackathon_id string`
Hackathon al que pertenece el equipo.
- `nombre string`
Nombre del equipo.
- `codigo string`
Código único de invitación que se puede compartir entre participantes para unirse al equipo.
- `creado_en timestamp`

**Relaciones**

- `equipos.hackathon_id > hackathones.id`
- Referenciado por:
    - `miembros_equipo.equipo_id`
    - `submissions.equipo_id`

**Uso típico**

- Pantalla `/teams/:id` para ver los datos de un equipo.
- Flujo “Unirse a equipo por código”.
- Validar que un equipo pertenece al mismo hackathon que el participante/submission.

---

### 2.5. `miembros_equipo`

**Propósito**
Define la relación entre perfiles y equipos, es decir, qué miembros pertenecen a qué equipo.

**Campos**

- `id string pk`
- `equipo_id string` – FK a `equipos.id`.
- `perfil_id string` – FK a `perfiles.id`.
- `creado_en timestamp`

**Relaciones**

- `miembros_equipo.equipo_id > equipos.id`
- `miembros_equipo.perfil_id > perfiles.id`

**Uso típico**

- Generar la lista de miembros en `/teams/:id`.
- Validar que el usuario que edita un submission pertenece al equipo dueño de ese submission.
- Aplicar reglas de negocio:
    - Un perfil no debería estar en más de un equipo por hackathon (regla a nivel servicio/índice).

---

### 2.6. `submissions`

**Propósito**
Almacena los proyectos enviados por los equipos para un hackathon concreto.

**Campos**

- `id string pk`
- `hackathon_id string` – FK a `hackathones.id`.
- `equipo_id string` – FK a `equipos.id`.
- `titulo string`
- `descripcion string`
- `url_repositorio string`
- `url_demo string`
- `enlaces_extra string`
Texto o JSON (ej. links adicionales, documentación).
- `challenge_id string` – FK opcional a `challenges.id`
Indica a qué challenge de un sponsor aplica el proyecto.
- `creado_en timestamp`

**Relaciones**

- `submissions.hackathon_id > hackathones.id`
- `submissions.equipo_id > equipos.id`
- `submissions.challenge_id > challenges.id`
- Referenciado por:
    - `puntuaciones.submission_id`
    - `asignaciones_juez_submission.submission_id`
    - `shortlists_sponsor.submission_id`

**Uso típico**

- Vista de detalle `/submission/:id`.
- Listado de submissions para jueces.
- Cálculo de leaderboard.
- Filtrado de submissions por challenge desde el panel de sponsor.

---

### 2.7. `criterios`

**Propósito**
Define los criterios de evaluación que se aplican en un hackathon (ej. Innovación, Impacto, Ejecución técnica).

**Campos**

- `id string pk`
- `hackathon_id string`
- `nombre string`
- `descripcion string`
- `peso int`
Peso relativo de este criterio dentro del total (por ejemplo suma 100 entre todos).
- `creado_en timestamp`

**Relaciones**

- `criterios.hackathon_id > hackathones.id`
- Referenciado por:
    - `puntuaciones.criterio_id`

**Uso típico**

- Pestaña “Criterios” en `/admin/hackathons/:id`.
- Formulario de evaluación del juez:
    - Lista de criterios y sus pesos.
- Lógica de cálculo de score final del submission.

---

### 2.8. `puntuaciones`

**Propósito**
Almacena las calificaciones que un juez da a un submission para un criterio específico.

**Campos**

- `id string pk`
- `submission_id string`
- `juez_id string` – FK a `perfiles.id`.
- `criterio_id string`
- `hackathon_id string`
Redundante pero útil para filtrado y realtime.
- `valor int`
Puntuación numérica (p.ej. 0–10).
- `comentario string`
Comentario opcional.
- `creado_en timestamp`
- `actualizado_en timestamp`

**Relaciones**

- `puntuaciones.submission_id > submissions.id`
- `puntuaciones.juez_id > perfiles.id`
- `puntuaciones.criterio_id > criterios.id`
- `puntuaciones.hackathon_id > hackathones.id`

**Uso típico**

- Pantalla de juez para crear/editar calificaciones.
- Cálculo de scores agregados por submission.
- Fuente de eventos para Supabase Realtime:
    - Cada cambio en `puntuaciones` actualiza el leaderboard en vivo.

---

### 2.9. `jueces_hackathon`

**Propósito**
Modela qué perfiles actúan como jueces en un hackathon específico.

**Campos**

- `id string pk`
- `hackathon_id string`
- `perfil_id string` – juez.
- `creado_en timestamp`

**Relaciones**

- `jueces_hackathon.hackathon_id > hackathones.id`
- `jueces_hackathon.perfil_id > perfiles.id`

**Uso típico**

- En `/judge`:
    - “Traer todos los hackathones donde este perfil es juez”.
- Pestaña “Jueces” en `/admin/hackathons/:id`:
    - Gestionar la lista de jueces asignados.
- Validación:
    - Solo perfiles asignados como jueces pueden crear `puntuaciones` para un hackathon.

---

### 2.10. `asignaciones_juez_submission`

**Propósito**
Permite definir qué submissions específicos debe evaluar cada juez (para no obligar a que todos vean todo).

**Campos**

- `id string pk`
- `submission_id string`
- `juez_id string`
- `creado_en timestamp`

**Relaciones**

- `asignaciones_juez_submission.submission_id > submissions.id`
- `asignaciones_juez_submission.juez_id > perfiles.id`

**Uso típico**

- En `/judge`:
    - “Consultar submissions asignados a este juez en este hackathon”.
- Validación adicional en backend:
    - Antes de crear una `puntuacion`, comprobar si el juez tiene asignación sobre ese submission (si la política lo exige).

---

### 2.11. `organizaciones`

**Propósito**
Representa entidades como empresas, sponsors u organizaciones asociadas a la plataforma.

**Campos**

- `id string pk`
- `nombre string`
- `descripcion string`
- `logo_url string`
- `industria string`
- `tipo string`
Ejemplo: `SPONSOR`, `ORGANIZER`, `OTHER`.
- `creado_en timestamp`

**Relaciones**

- Referenciada por:
    - `miembros_organizacion.organizacion_id`
    - `patrocinios.organizacion_id`

**Uso típico**

- Como base para sponsors:
    - Organización sponsor que participa en hackathones.
- Como organizador:
    - Para hackathones organizados por una entidad concreta.

---

### 2.12. `miembros_organizacion`

**Propósito**
Define qué perfiles pueden operar en nombre de una organización, incluyendo roles internos.

**Campos**

- `id string pk`
- `organizacion_id string`
- `perfil_id string`
- `rol string`
Ejemplo: `OWNER`, `MANAGER`, `VIEWER`.
- `creado_en timestamp`

**Relaciones**

- `miembros_organizacion.organizacion_id > organizaciones.id`
- `miembros_organizacion.perfil_id > perfiles.id`

**Uso típico**

- Panel de sponsor (`/sponsor`):
    - Determinar qué usuarios tienen acceso a la organización.
- Control de permisos:
    - Solo `OWNER/MANAGER` pueden crear challenges, manejar patrocinios, etc.

---

### 2.13. `patrocinios`

**Propósito**
Modela la relación entre una organización sponsor y un hackathon concreto, incluyendo su nivel de patrocinio.

**Campos**

- `id string pk`
- `organizacion_id string`
- `hackathon_id string`
- `tier string`
Ejemplo: `DIAMANTE`, `PLATINO`, `ORO`, `OTRO`.
- `creado_en timestamp`

**Relaciones**

- `patrocinios.organizacion_id > organizaciones.id`
- `patrocinios.hackathon_id > hackathones.id`
- Referenciado por:
    - `challenges.patrocinio_id`

**Uso típico**

- Pestaña “Sponsors” en `/admin/hackathons/:id`:
    - Listar sponsors y tiers.
- En la UI pública del hackathon:
    - Mostrar logos y nivel de patrocinio.
- Panel sponsor:
    - Listar hackathones patrocinados por su organización.

---

### 2.14. `challenges`

**Propósito**
Definir los challenges (retos) que un sponsor lanza dentro de un hackathon determinado.

**Campos**

- `id string pk`
- `hackathon_id string`
- `patrocinio_id string`
- `titulo string`
- `descripcion string`
- `tags string`
Representación de tags (JSON o CSV) que categorizan el challenge.
- `creado_en timestamp`
- `actualizado_en timestamp`

**Relaciones**

- `challenges.hackathon_id > hackathones.id`
- `challenges.patrocinio_id > patrocinios.id`
- Referenciado por:
    - `submissions.challenge_id`

**Uso típico**

- Detalle de hackathon:
    - Mostrar lista de challenges disponibles.
- Panel sponsor:
    - Crear/editar/eliminar challenges asociados a su patrocinio en ese hackathon.
- Submissions:
    - Permitir que un equipo elija a qué challenge se está postulando.

---

### 2.15. `shortlists_sponsor`

**Propósito**
Almacena el shortlist (favoritos) de un sponsor (o representante) sobre submissions de un hackathon.

**Campos**

- `id string pk`
- `perfil_id string`
- `submission_id string`
- `creado_en timestamp`

**Relaciones**

- `shortlists_sponsor.perfil_id > perfiles.id`
- `shortlists_sponsor.submission_id > submissions.id`

**Uso típico**

- Pestaña “Shortlist” en panel sponsor:
    - Mostrar todos los submissions marcados como favoritos por un sponsor.
- Permitir togglear:
    - “Agregar / quitar de shortlist”.
- Servir de base para posteriores procesos:
    - Contacto post-evento.
    - Premios adicionales.
    - Reportes específicos para sponsors.

---

## 3. Resumen de relaciones clave

- Un `perfil` puede:
    - Participar en muchos `hackathones` a través de `participaciones_hackathon`.
    - Formar parte de varios `equipos` (uno por hackathon según regla de negocio).
    - Evaluar muchos `submissions` como juez a través de `puntuaciones`.
    - Ser juez en varios hackathones (`jueces_hackathon`).
    - Estar asignado a evaluar submissions concretos (`asignaciones_juez_submission`).
    - Ser miembro de varias `organizaciones` (`miembros_organizacion`).
    - Marcar muchos `submissions` en su shortlist (`shortlists_sponsor`).
- Un `hackathon` agrupa:
    - `equipos`, `participaciones_hackathon`, `submissions`, `criterios`, `puntuaciones`, `jueces_hackathon`, `patrocinios`, `challenges`.
- Un `patrocinio` une:
    - `organizacion` + `hackathon`, y sirve como base de los `challenges`.
- Los `challenges` conectan:
    - Sponsors ↔︎ hackathones ↔︎ submissions.

---

## 4. ERM completo (Eraser.io)

Este es el ERM final, listo para pegar en Eraser:

```
direction right
colorMode pastel
styleMode shadow
typeface clean

perfiles [icon: user, color: blue] {
  id string pk
  user_id string        // ID del usuario en Clerk (único a nivel aplicación)
  nombre string
  rol string            // enum: PARTICIPANT, JUDGE, ORGANIZER, ADMIN, SPONSOR
  creado_en timestamp
}

hackathones [icon: calendar, color: blue] {
  id string pk
  nombre string
  slug string           // único
  descripcion string
  estado string         // enum: DRAFT, REGISTRATION, RUNNING, JUDGING, FINISHED
  inicia_en timestamp
  termina_en timestamp
  registro_abre_en timestamp
  registro_cierra_en timestamp
  evaluacion_inicia_en timestamp
  evaluacion_finaliza_en timestamp
  creado_en timestamp
}

participaciones_hackathon [icon: user, color: blue] {
  id string pk
  hackathon_id string
  perfil_id string
  creado_en timestamp
}

equipos [icon: users, color: blue] {
  id string pk
  hackathon_id string
  nombre string
  codigo string         // código de invitación único
  creado_en timestamp
}

miembros_equipo [icon: user-plus, color: blue] {
  id string pk
  equipo_id string
  perfil_id string
  creado_en timestamp
}

submissions [icon: file-text, color: green] {
  id string pk
  hackathon_id string
  equipo_id string
  titulo string
  descripcion string
  url_repositorio string
  url_demo string
  enlaces_extra string    // texto o JSON
  challenge_id string     // opcional
  creado_en timestamp
}

criterios [icon: list, color: purple] {
  id string pk
  hackathon_id string
  nombre string
  descripcion string
  peso int                // peso relativo (ej: suma total 100)
  creado_en timestamp
}

puntuaciones [icon: star, color: purple] {
  id string pk
  submission_id string
  juez_id string          // referencia a perfiles.id (rol JUDGE)
  criterio_id string
  hackathon_id string
  valor int
  comentario string
  creado_en timestamp
  actualizado_en timestamp
}

jueces_hackathon [icon: user-check, color: purple] {
  id string pk
  hackathon_id string
  perfil_id string        // perfil con rol JUDGE
  creado_en timestamp
}

asignaciones_juez_submission [icon: gavel, color: purple] {
  id string pk
  submission_id string
  juez_id string          // referencia a perfiles.id (rol JUDGE)
  creado_en timestamp
}

organizaciones [icon: building, color: orange] {
  id string pk
  nombre string
  descripcion string
  logo_url string
  industria string
  tipo string             // enum: SPONSOR, ORGANIZER, OTHER
  creado_en timestamp
}

miembros_organizacion [icon: user-check, color: orange] {
  id string pk
  organizacion_id string
  perfil_id string
  rol string              // enum: OWNER, MANAGER, VIEWER
  creado_en timestamp
}

patrocinios [icon: handshake, color: orange] {
  id string pk
  organizacion_id string
  hackathon_id string
  tier string             // enum: DIAMANTE, PLATINO, ORO, OTRO
  creado_en timestamp
}

challenges [icon: target, color: orange] {
  id string pk
  hackathon_id string
  patrocinio_id string
  titulo string
  descripcion string
  tags string             // JSON o CSV de tags
  creado_en timestamp
  actualizado_en timestamp
}

shortlists_sponsor [icon: star, color: teal] {
  id string pk
  perfil_id string
  submission_id string
  creado_en timestamp
}

%% RELACIONES PRINCIPALES

participaciones_hackathon.hackathon_id > hackathones.id
participaciones_hackathon.perfil_id > perfiles.id

equipos.hackathon_id > hackathones.id
miembros_equipo.equipo_id > equipos.id
miembros_equipo.perfil_id > perfiles.id

submissions.hackathon_id > hackathones.id
submissions.equipo_id > equipos.id
submissions.challenge_id > challenges.id

criterios.hackathon_id > hackathones.id

puntuaciones.submission_id > submissions.id
puntuaciones.juez_id > perfiles.id
puntuaciones.criterio_id > criterios.id
puntuaciones.hackathon_id > hackathones.id

jueces_hackathon.hackathon_id > hackathones.id
jueces_hackathon.perfil_id > perfiles.id

asignaciones_juez_submission.submission_id > submissions.id
asignaciones_juez_submission.juez_id > perfiles.id

miembros_organizacion.organizacion_id > organizaciones.id
miembros_organizacion.perfil_id > perfiles.id

patrocinios.organizacion_id > organizaciones.id
patrocinios.hackathon_id > hackathones.id

challenges.hackathon_id > hackathones.id
challenges.patrocinio_id > patrocinios.id

shortlists_sponsor.perfil_id > perfiles.id
shortlists_sponsor.submission_id > submissions.id
```