# Documento de Diseño Técnico – MVP Pro PuntoHack

## 0. Contexto y Objetivo

PuntoHack es una plataforma web para gestionar hackathones de forma centralizada, con foco en:

* Operación completa del evento: inscripción, equipos, submissions, jueces, evaluación.
* Leaderboard en tiempo real.
* Base sólida para métricas avanzadas y features futuras (IA, reportes, sponsors, integraciones externas).

Este documento define el **MVP Pro** de PuntoHack, es decir:

* Un producto **usable en un hackatón real** de 1–3 días.
* Implementado de forma **profesional y escalable**.
* Con **Supabase Realtime, RBAC, Zod y Sentry** ya integrados.
* En un **monolito Next.js** bien estructurado, listo para crecer a un ecosistema (microapps, Turborepo, apps adicionales) sin reescribir el core.

En esta versión ampliada, el MVP Pro considera **cuatro actores principales**:

* Participant / Hacker
* Judge
* Organizer / Admin
* Sponsor / Empresa

Los sponsors en el MVP Pro tienen un alcance acotado pero funcional:

* Se vinculan como organizaciones.
* Definen challenges en hackathones donde tienen sponsorship.
* Pueden explorar submissions y construir una shortlist.

Las features de sponsor más avanzadas (reportes, métricas profundas, IA, pagos) quedan en la sección de futuras extensiones.

---

## 1. Alcance del MVP

### 1.1 Roles soportados

Roles mínimos incluidos en el MVP Pro:

* **Participant / Hacker**
  Persona que participa en el hackatón, crea o se une a equipos, sube proyectos (submissions).

* **Judge**
  Evalúa submissions asignados según criterios parametrizables por hackathon.

* **Organizer / Admin**
  Configura hackathones, criterios de evaluación, asigna jueces, revisa equipos/submissions y ve el leaderboard.

* **Sponsor / Empresa**
  Representa una organización patrocinadora del hackathon. Puede gestionar su perfil de empresa, definir challenges en hackathones donde tiene sponsorship, navegar proyectos asociados y marcar favoritos (shortlist).

> Nota: aunque el documento original consideraba sponsors “fuera de alcance” para el primer MVP, en este **MVP Pro** se incluyen con un alcance inicial operativo pero no avanzado (sin reportes complejos ni pagos todavía).

---

### 1.2 Flujos funcionales por rol

#### 1.2.1 Participant / Hacker

El participante debe poder:

1. **Autenticarse**

   * Registro / login mediante Clerk.
   * Creación/carga de **Profile** asociado al `userId` de Clerk.
   * Completar su perfil con:

     * Nombre.
     * Stack principal (opcional).
     * Rol técnico preferido (frontend, backend, data, etc., opcional).

2. **Ver hackathones disponibles**

   * Ruta `/dashboard`:

     * Mostrar lista de hackathones abiertos para inscripción (`status = REGISTRATION`).
     * Mostrar hackathones en los que ya participa (cualquier estado).
   * Cada hackathon debe mostrar:

     * Nombre, descripción corta.
     * Fechas clave.
     * Estado actual.
     * Sponsors visibles y sus challenges (informativo).

3. **Participar en un hackathon**

   * Desde el detalle del hackathon (`/hackathons/[hackathonId]`):

     * Ver detalles completos: reglas, fechas, sponsors, criterios generales.
     * Unirse como participante:

       * Crear registro de participación (implícito vía `TeamMember`/inscripción o entidad específica).
   * El sistema debe validar:

     * Que el hackathon esté en estado `REGISTRATION` (o configuración que lo permita).
     * Que el usuario tenga `Profile` creado.

4. **Gestión de equipo**

   * Crear equipo:

     * Campos: nombre, descripción opcional.
     * Asociación obligatoria al hackathon.
     * Generación de un código único de invitación (`code`).
     * Creación automática de un `TeamMember` para el creador.
   * Unirse a un equipo existente:

     * Ingresando código de equipo.
     * Validando:

       * Que el equipo pertenezca al hackathon.
       * Que el hackathon permita nuevos miembros (estado).
       * Que no haya superado un límite de miembros (si se define).
   * Ver miembros del equipo.
   * Compartir código/invitación.
   * MVP:

     * No se implementa expulsión de miembros.
     * No hay roles internos complejos (propietario y miembros sin jerarquía de permisos interna).

5. **Subir submission**

   * Un submission final por equipo por hackathon (invariante del MVP).
   * Campos mínimos:

     * Título del proyecto.
     * Descripción corta.
     * URL del repositorio (GitHub, etc.).
     * URL de demo (si aplica).
     * Links adicionales opcionales.
     * `challengeId` opcional, para indicar a qué reto de Sponsor responde el proyecto.
   * Validaciones:

     * El usuario debe ser miembro del equipo.
     * El equipo debe pertenecer al hackathon.
     * El hackathon debe estar en `RUNNING`.
     * Debe estar dentro de la ventana de envío (antes de `judgingStartsAt`).
   * Comportamiento:

     * Si el equipo no tiene submission, se crea.
     * Si ya existe, puede editar el submission mientras el hackathon esté en `RUNNING`.
     * No permitir nuevos submissions ni ediciones si el hackathon está en `JUDGING` o `FINISHED`.

6. **Ver leaderboard**

   * Ver posición de su equipo en el ranking en `/hackathons/[hackathonId]/leaderboard`.
   * Ver ranking global de equipos con puntajes:

     * Puntaje total (sumatoria ponderada de criterios).
   * Leaderboard actualizado en tiempo real:

     * Cada `Score` nuevo o actualizado por un juez debe reflejarse en < 1s en la vista del participante.

---

#### 1.2.2 Judge

El juez debe poder:

1. **Acceder a su panel de juez**

   * Ruta `/judge`:

     * Lista de hackathones donde ese `Profile` tiene rol `JUDGE` o está asignado como juez.
     * Mostrar estado del hackathon (RUNNING, JUDGING, FINISHED).
   * Seleccionar hackathon para ver proyectos a evaluar (normalmente activo en `JUDGING`).

2. **Evaluar submissions**

   * Lista de submissions asignados (modo simple MVP: todos los submissions del hackathon; modo avanzado opcional: `JudgeAssignment`).
   * Para cada submission:

     * Ver detalle:

       * Datos del equipo (nombre, miembros).
       * Datos del proyecto (título, descripción, URLs).
       * Challenge asociado (si aplica).
     * Ver criterios de evaluación del hackathon:

       * Ejemplos: Innovación, Impacto, Ejecución técnica.
       * Cada criterio tiene un peso (1–100) definido por el organizador.
     * Ingresar puntaje por criterio:

       * Valor entero (ej. 0–10).
       * Definido por la plataforma; se valida el rango.

3. **Guardar calificación**

   * Al enviar calificaciones:

     * Persistencia:

       * Se hace `upsert` de `Score` para cada `(submissionId, judgeId, criterionId)`.
     * Recalcular score total:

       * El sistema debe poder consultar el puntaje total del submission como sumatoria ponderada de los criterios.
       * Puede ser cálculo en query o pre-agregación si se optimiza más adelante.
     * Disparar actualización en leaderboard:

       * Supabase Realtime:

         * Evento `postgres_changes` sobre tabla `Score`.
         * Clientes suscritos (leaderboard participante, organizer, sponsor) re-fetch de datos.

4. **Editar calificación (opcional en MVP)**

   * Se permite actualizar calificaciones mientras el hackathon está en estado `JUDGING`.
   * Restricción:

     * No se pueden modificar scores si el hackathon está `FINISHED`.
   * Cada cambio debe también disparar actualizaciones en leaderboard.

---

#### 1.2.3 Organizer / Admin

El organizador debe poder:

1. **Autenticarse con rol de admin/organizer**

   * Asignación de rol:

     * Se puede hacer inicialmente por seeds o un panel simple interno.
   * Autenticación vía Clerk.
   * `Profile.role` en `{ORGANIZER, ADMIN}`.

2. **Crear y gestionar hackathones**

   * Crear hackathon:

     * Nombre.
     * Slug (único).
     * Descripción.
     * Fechas clave:

       * Inicio inscripción (`registrationOpensAt`).
       * Fin inscripción (`registrationClosesAt`).
       * Inicio hackathon (`startsAt` o `runningStartsAt`).
       * Fin hackathon (`endsAt` o `runningEndsAt`).
       * Inicio de evaluación (`judgingStartsAt`).
       * Fin de evaluación (`judgingEndsAt`).
     * Estado inicial: `DRAFT`.
   * Cambiar estado del hackathon siguiendo reglas simples:

     * `DRAFT` → `REGISTRATION` → `RUNNING` → `JUDGING` → `FINISHED`.
   * Validaciones:

     * No permitir pasar a `RUNNING` si no hay criterios mínimos definidos.
     * No permitir pasar a `JUDGING` si no hay al menos un juez asignado (regla recomendable).
     * Validar coherencia de fechas (registration antes de running, running antes de judging, etc.).

3. **Criterios de evaluación**

   * Definir criterios para un hackathon:

     * Nombre.
     * Descripción corta.
     * Peso (1–100).
   * Operaciones:

     * Crear criterio.
     * Editar criterio.
     * Eliminar criterio si no hay scores asociados (o usar soft-delete si se prefiere).
   * Validaciones:

     * Peso > 0.
     * Opcional: validar que la suma de pesos sea 100 (recomendado pero no obligatorio en MVP; se puede usar como warning UI).

4. **Gestión de jueces**

   * Ver lista de usuarios con rol `JUDGE`.
   * Asignar jueces a un hackathon:

     * Guardar relación entre `Profile` (JUDGE) y `Hackathon`.
   * Asignar jueces a submissions (modo opcional/futuro):

     * Mínimo en MVP: todos los jueces evalúan todos los submissions.
     * Extensión futura: tabla `JudgeAssignment` (juez-submission).

5. **Visibilidad de equipos y submissions**

   * Ver listado de equipos por hackathon:

     * Nombre del equipo.
     * Cantidad de miembros.
   * Ver miembros de cada equipo.
   * Ver submissions de cada equipo:

     * Datos básicos.
     * Challenge asociado (si lo hay).
     * Puntuaciones agregadas:

       * Puntaje total.
       * Promedio por criterio, si se desea.

6. **Leaderboard y resultados**

   * Ver leaderboard global del hackathon.
   * Ordenar por puntaje total.
   * Una primera iteración puede mostrar:

     * Nombre del equipo.
     * Puntaje total.
   * Extensiones internas:

     * Ver breakdown por criterios y/o por juez.
   * Exportación:

     * En MVP estricto se puede postergar export a CSV/JSON, pero el diseño debe dejar claro que es relativamente fácil añadirlo.

---

#### 1.2.4 Sponsor / Empresa (nuevo en MVP Pro)

El sponsor debe poder:

1. **Autenticarse y vincularse a una organización**

   * Login con Clerk.
   * `Profile.role = SPONSOR`.
   * Asociado a una `Organization` de tipo `SPONSOR` vía `OrganizationMember`.
   * Puede haber varios usuarios sponsor por organización.

2. **Gestionar perfil de empresa**

   * Editar datos de `Organization`:

     * Nombre.
     * Descripción.
     * Logo (URL).
     * Industria/sector.
   * Estos datos podrán mostrarse:

     * En el detalle del hackathon como “sponsor oficial”.
     * En la vista sponsor.

3. **Ver hackathones patrocinados**

   * Ruta `/sponsor/hackathons`:

     * Listar hackathones asociados a `Sponsorship` para la `Organization`.
     * Mostrar tier (Diamante, Platino, Oro, etc.).
     * Estado del evento.
   * Solo se puede acceder al detalle de hackathones con `Sponsorship` activo.

4. **Crear y gestionar challenges**

   * Dentro de un hackathon con sponsorship:

     * Crear challenges:

       * Título.
       * Descripción detallada del reto.
       * Tags (tecnologías, áreas de interés).
     * Editar challenges.
     * Eliminar challenges siempre que esté permitido:

       * Están habilitados mientras el hackathon esté en `DRAFT` o `REGISTRATION`.
   * Los challenges son “marcadores” que los equipos pueden seleccionar al registrar su submission.

5. **Explorar proyectos**

   * Ver lista de submissions del hackathon.
   * Filtrar:

     * Solo submissions asociados a challenges de su organización.
     * Por challenge específico.
   * Ver detalle de submission:

     * Información de proyecto.
     * Equipo.
     * Stack (si se incluye en el perfil de participantes).
     * Puntaje total cuando haya calificaciones (a partir de `JUDGING`).

6. **Shortlist de favoritos**

   * Marcar submissions como favoritos:

     * Creación de registros en `SponsorShortlist` por `profileId`.
   * Ver lista de favoritos:

     * Filtro específico en la vista de submissions para mostrar solo shortlist.
   * En MVP, la shortlist es personal por usuario; en una fase posterior se podrán consolidar favoritos a nivel de `Organization`.

7. **Leaderboard para sponsors**

   * Ver el leaderboard del hackathon:

     * Misma fuente que la vista pública/interna.
   * Filtros UI:

     * Ver solo equipos asociados a sus challenges.
   * Beneficio:

     * Sponsors ven rápidamente qué equipos destacados responden a sus retos.

---

### 1.3 Requisitos no funcionales del MVP

Se mantienen y refuerzan los requisitos del documento original:

1. **Performance**

   * Leaderboard:

     * Recalcular (vía query) y mostrar cambios en < 1s tras un `score_update` desde la perspectiva del cliente.
     * Los cálculos de agregación deben estar optimizados con índices adecuados y consultas específicas.
   * Escenarios previstos:

     * Hasta ~500 participantes.
     * ~100 equipos.
     * ~300–400 submissions.

2. **Escalabilidad**

   * Diseño orientado a:

     * Separar dominio (services/repositories) de framework (Next.js).
     * Facilitar crecimiento a múltiples hackathones simultáneos.
   * Uso de Prisma + Postgres para permitir:

     * Migraciones controladas.
     * Optimización de queries con índices.

3. **Seguridad**

   * Autenticación con Clerk (sesiones, JWT, etc.).
   * Autorización con RBAC centralizado (`core/rbac.ts`).
   * Validación estricta con Zod en todas las entradas externas:

     * Actions de Next.
     * Route Handlers.
   * No exponer acciones críticas (crear hackathon, scores, challenges, shortlist) sin:

     * Usuario autenticado.
     * Verificación explícita de rol y ownership (entidad asociada).

4. **Observabilidad**

   * Integración con Sentry:

     * Captura de errores en acciones y servicios.
     * Tags por `hackathon_id`, `user_id`, `role`, `organization_id` cuando aplique.
   * Logs básicos por consola a nivel aplicación para debugging durante dev/staging.

5. **Mantenibilidad**

   * Código modular por dominio (`modules/*`).
   * Capas claras:

     * `actions` → `services` → `repositories`.
   * Esquema Prisma:

     * Se considera la **fuente de verdad** del modelo de datos.
     * Toda modificación estructural pasa por migraciones.

---

## 2. Arquitectura Técnica

### 2.1 Visión General

La arquitectura del MVP Pro es un **monolito Next.js (App Router, RSC-first)**:

* **Frontend y backend interno** en el mismo repo.
* UI construida con React:

  * Server Components para vistas de lectura intensiva (detalle de hackathon, leaderboard, etc.).
  * Client Components cuando se requiera interacción (formularios, realtime).
* Backend implementado con:

  * Server Actions en componentes.
  * Route Handlers (`app/api/*`) para endpoints específicos (ej. `GET /api/leaderboard`).

Componentes principales:

* **Next.js** como capa web.
* **PostgreSQL en Supabase** como base de datos.
* **Prisma** como ORM, gestor de migraciones y cliente tipado.
* **Supabase Realtime** escuchando cambios en la tabla `Score` (y opcionalmente vistas derivadas).
* **Clerk** como servicio de autenticación.
* **RBAC** en `core/rbac.ts`.
* **Zod** para validar inputs en todas las acciones críticas.
* **Sentry** para observabilidad y seguimiento de errores.

---

### 2.2 Estructura del repositorio (MVP)

Se mantiene la estructura base del documento original, extendida con módulos para sponsors:

```txt
puntohack/
  package.json
  prisma/
    schema.prisma
    migrations/
    seeds/
  src/
    app/
      layout.tsx
      page.tsx                # landing / bienvenida

      dashboard/
        page.tsx

      hackathons/
        [hackathonId]/
          page.tsx            # detalle del hackathon
          leaderboard/
            page.tsx          # leaderboard (server + client)

      admin/
        layout.tsx
        page.tsx              # resumen admin
        hackathons/
          page.tsx            # listar hackathones
          create/
            page.tsx
          [hackathonId]/
            page.tsx          # gestionar hackathon (config, criterios, jueces, resultados)

      judge/
        page.tsx              # hackathones/submissions asignados
        submissions/
          [submissionId]/
            page.tsx          # calificar submission

      sponsor/
        page.tsx              # overview sponsor (org + hackathons)
        organization/
          edit/
            page.tsx          # editar perfil de empresa
        hackathons/
          page.tsx            # listar hackathones patrocinados
          [hackathonId]/
            page.tsx          # overview (tabs: challenges, submissions, shortlist)

      api/
        leaderboard/
          route.ts            # GET leaderboard JSON
        # otras APIs si se necesitan

    core/
      db.ts                   # Prisma client
      auth.ts                 # Clerk + Profile resolver
      rbac.ts                 # helpers de permisos, including SPONSOR
      realtime.ts             # cliente Supabase Realtime (browser)
      errors.ts               # helpers de error + Sentry
      config.ts               # manejo de env vars, constantes

    modules/
      users/
        schemas.ts
        repository.ts
        service.ts

      hackathons/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      teams/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      submissions/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      judging/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      leaderboard/
        queries.ts            # operaciones de lectura optimizadas
        service.ts            # lógica de cálculo / agregación

      organizations/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      sponsorships/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      challenges/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

      sponsorShortlist/
        schemas.ts
        repository.ts
        service.ts
        actions.ts

    lib/
      ui/                     # componentes UI (botones, tablas, layouts, etc.)
      utils/
        dates.ts
        formatting.ts
        types.ts
```

---

### 2.3 Patrones de diseño internos

Se conserva el patrón de capas por módulo descrito en el documento original:

#### 2.3.1 Capas por módulo

Cada módulo de dominio sigue esta estructura:

* `schemas.ts`

  * Esquemas Zod para inputs/outputs:

    * DTOs de creación/actualización.
    * Filtros de búsqueda.
* `repository.ts`

  * Funciones puras que usan Prisma:

    * Sin lógica de permisos.
    * Sin conocimiento de Next ni HTTP.
* `service.ts`

  * Orquestación:

    * Validación Zod (si no se hizo en la capa anterior).
    * Llamadas a `repository`.
    * Lógica de negocio (fechas, límites, estados, reglas de RBAC).
    * Uso de `core/rbac` para verificar permisos.
    * Caching / invalidación (revalidateTag) cuando aplique.
* `actions.ts`

  * Server Actions (o API handlers) que exponen la funcionalidad al UI:

    * Reciben `FormData` o input tipado.
    * Llaman a los servicios.
    * Transforman errores en respuestas para UI.

Beneficios:

* Los `services` se pueden reutilizar desde actions, route handlers y, a futuro, desde otros procesos (workers, microservicios).
* El dominio está desacoplado del framework, facilitando migraciones futuras si se decide extraer un backend separado.

---

## 3. Modelo de Datos (Prisma / Postgres)

### 3.1 Entidades clave (originales)

Se mantienen las entidades del documento anterior:

* `Profile` – usuario interno con rol y metadata.
* `Hackathon` – evento central.
* `Team` – equipo dentro de un hackathon.
* `TeamMember` – relación usuario-equipo.
* `Submission` – proyecto entregado por un equipo.
* `Criterion` – criterio de evaluación.
* `Score` – calificación por criterio y juez.

Además, en el MVP Pro se agregan entidades relacionadas con sponsors.

### 3.2 Definición Prisma base (actualizada con SPONSOR)

```prisma
enum HackathonStatus {
  DRAFT
  REGISTRATION
  RUNNING
  JUDGING
  FINISHED
}

enum Role {
  PARTICIPANT
  JUDGE
  ORGANIZER
  ADMIN
  SPONSOR
}

model Profile {
  id          String   @id @default(cuid())
  userId      String   @unique           // Clerk user id
  name        String
  role        Role     @default(PARTICIPANT)
  createdAt   DateTime @default(now())

  teams       TeamMember[]
  scores      Score[]

  orgMemberships OrganizationMember[]
  sponsorShortlist SponsorShortlist[]
}

model Hackathon {
  id          String   @id @default(cuid())
  name        String
  slug        String   @unique
  description String?
  status      HackathonStatus @default(DRAFT)

  startsAt    DateTime
  endsAt      DateTime
  registrationOpensAt DateTime
  registrationClosesAt DateTime
  judgingStartsAt DateTime
  judgingEndsAt   DateTime

  createdAt   DateTime @default(now())

  teams       Team[]
  submissions Submission[]
  criteria    Criterion[]
  sponsorships Sponsorship[]
}

model Team {
  id          String   @id @default(cuid())
  hackathon   Hackathon @relation(fields: [hackathonId], references: [id])
  hackathonId String
  name        String
  code        String   @unique
  createdAt   DateTime @default(now())

  members     TeamMember[]
  submissions Submission[]
}

model TeamMember {
  id          String   @id @default(cuid())
  team        Team     @relation(fields: [teamId], references: [id])
  teamId      String
  profile     Profile  @relation(fields: [profileId], references: [id])
  profileId   String
  createdAt   DateTime @default(now())

  @@unique([teamId, profileId])
}

model Submission {
  id          String   @id @default(cuid())
  hackathon   Hackathon @relation(fields: [hackathonId], references: [id])
  hackathonId String
  team        Team      @relation(fields: [teamId], references: [id])
  teamId      String
  title       String
  description String?
  repoUrl     String?
  demoUrl     String?
  extraLinks  String?   // JSON string o texto simple
  createdAt   DateTime  @default(now())

  scores      Score[]

  challenge   Challenge? @relation("ChallengeSubmissions", fields: [challengeId], references: [id])
  challengeId String?
}

model Criterion {
  id          String   @id @default(cuid())
  hackathon   Hackathon @relation(fields: [hackathonId], references: [id])
  hackathonId String
  name        String
  description String?
  weight      Int      // peso relativo
  createdAt   DateTime @default(now())

  scores      Score[]
}

model Score {
  id            String     @id @default(cuid())
  submission    Submission  @relation(fields: [submissionId], references: [id])
  submissionId  String
  judge         Profile     @relation(fields: [judgeId], references: [id])
  judgeId       String
  criterion     Criterion   @relation(fields: [criterionId], references: [id])
  criterionId   String
  value         Int
  comment       String?
  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt

  hackathonId   String

  @@unique([submissionId, judgeId, criterionId])
}
```

### 3.3 Entidades para Sponsor

```prisma
enum OrganizationType {
  SPONSOR
  ORGANIZER
  OTHER
}

model Organization {
  id          String            @id @default(cuid())
  name        String
  description String?
  logoUrl     String?
  industry    String?
  type        OrganizationType  @default(SPONSOR)
  createdAt   DateTime          @default(now())

  members      OrganizationMember[]
  sponsorships Sponsorship[]
}

enum OrgMemberRole {
  OWNER
  MANAGER
  VIEWER
}

model OrganizationMember {
  id             String       @id @default(cuid())
  organization   Organization @relation(fields: [organizationId], references: [id])
  organizationId String
  profile        Profile      @relation(fields: [profileId], references: [id])
  profileId      String
  role           OrgMemberRole @default(MANAGER)
  createdAt      DateTime     @default(now())

  @@unique([organizationId, profileId])
}

enum SponsorshipTier {
  DIAMOND
  PLATINUM
  GOLD
  OTHER
}

model Sponsorship {
  id             String         @id @default(cuid())
  organization   Organization   @relation(fields: [organizationId], references: [id])
  organizationId String
  hackathon      Hackathon      @relation(fields: [hackathonId], references: [id])
  hackathonId    String
  tier           SponsorshipTier
  createdAt      DateTime       @default(now())

  challenges     Challenge[]
}

model Challenge {
  id             String        @id @default(cuid())
  hackathon      Hackathon     @relation(fields: [hackathonId], references: [id])
  hackathonId    String
  sponsorship    Sponsorship   @relation(fields: [sponsorshipId], references: [id])
  sponsorshipId  String
  title          String
  description    String
  tags           String?       // JSON string o CSV de tags
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt

  submissions    Submission[]  @relation("ChallengeSubmissions")
}

model SponsorShortlist {
  id           String      @id @default(cuid())
  profile      Profile     @relation(fields: [profileId], references: [id])
  profileId    String
  submission   Submission  @relation(fields: [submissionId], references: [id])
  submissionId String
  createdAt    DateTime    @default(now())

  @@unique([profileId, submissionId])
}
```

### 3.4 Índices y consideraciones

Se mantienen los índices del documento original y se recomiendan algunos para las nuevas entidades:

* `Submission(hackathonId, teamId)`.
* `Score(submissionId)`.
* `Score(hackathonId)`.
* `TeamMember(teamId, profileId)`.
* `Hackathon(slug)`.
* `Sponsorship(organizationId, hackathonId)`.
* `Challenge(hackathonId, sponsorshipId)`.
* `SponsorShortlist(profileId, submissionId)` (ya garantizado por `@@unique`).

Invariantes:

* Un equipo solo puede tener **1 submission final** por hackathon:

  * `@@unique([hackathonId, teamId])` en `Submission` si se desea endurecer la restricción.
* Un `Profile` solo puede shortlist un submission una vez:

  * `@@unique([profileId, submissionId])` en `SponsorShortlist`.

---

## 4. Autenticación y Autorización (Auth & RBAC)

### 4.1 Auth con Clerk

Se mantiene el enfoque original:

* Clerk maneja:

  * Registro/login.
  * Sesiones (cookies seguras).
  * Email/password y social login.

En el backend:

```ts
// core/auth.ts
import { auth } from '@clerk/nextjs';
import { prisma } from '@/core/db';

export async function getCurrentUser() {
  const { userId } = auth();
  if (!userId) return null;

  const profile = await prisma.profile.findUnique({ where: { userId } });

  if (!profile) {
    return { userId, profile: null, role: null };
  }

  return {
    userId,
    profile,
    role: profile.role,
  };
}
```

Para sponsors:

* Se puede añadir un helper que cargue organización por defecto del usuario:

```ts
export async function getCurrentSponsorContext() {
  const user = await getCurrentUser();
  if (!user?.profile || user.profile.role !== 'SPONSOR') return null;

  const memberships = await prisma.organizationMember.findMany({
    where: { profileId: user.profile.id },
    include: { organization: true },
  });

  return { user, memberships };
}
```

### 4.2 RBAC

Roles:

* `PARTICIPANT`
* `JUDGE`
* `ORGANIZER`
* `ADMIN`
* `SPONSOR`

Helpers (ejemplo en `core/rbac.ts`):

```ts
export function assertRole(user: CurrentUser, allowed: Role[]) {
  if (!user?.profile || !allowed.includes(user.profile.role)) {
    throw new ForbiddenError('Not enough permissions');
  }
}

export function canManageHackathon(user: CurrentUser, hackathon: Hackathon): boolean {
  return user.profile.role === 'ADMIN' || user.profile.role === 'ORGANIZER';
}

export function canScoreSubmission(user: CurrentUser, submission: Submission): boolean {
  // MVP: cualquier JUDGE asignado al hackathon
  return user.profile.role === 'JUDGE';
}

export function canManageOrganization(user: CurrentUser, membership?: OrganizationMember | null) {
  if (!membership) return false;
  return membership.role === 'OWNER' || membership.role === 'MANAGER';
}

export function canManageChallenge(
  user: CurrentUser,
  membership: OrganizationMember | null,
  hackathon: Hackathon
): boolean {
  if (!membership) return false;
  if (user.profile.role !== 'SPONSOR') return false;
  if (hackathon.status !== 'DRAFT' && hackathon.status !== 'REGISTRATION') return false;
  return membership.role === 'OWNER' || membership.role === 'MANAGER';
}
```

Policies generales (se mantienen y se amplían):

* Solo `ORGANIZER` / `ADMIN`:

  * Crear hackathones.
  * Cambiar estado de hackathon.
  * Configurar criterios.
  * Definir sponsorships (conectar sponsor ↔ hackathon).

* Solo `JUDGE`:

  * Crear/editar `Score` sobre submissions que tiene asignados (por hackathon o por asignación explícita).

* Solo `PARTICIPANT`:

  * Crear equipos, unirse a equipos.
  * Crear/editar submissions del equipo al que pertenece.

* Solo `SPONSOR` (con membership válido):

  * Ver y editar su `Organization`.
  * Gestionar challenges sobre hackathones donde tiene `Sponsorship`.
  * Crear shortlists.

---

## 5. Validación con Zod

Se mantienen los ejemplos del documento original y se añaden algunos para sponsor:

### 5.1 Ejemplos de esquemas (hackathones y scoring)

```ts
// modules/hackathons/schemas.ts
import { z } from 'zod';

export const CreateHackathonSchema = z.object({
  name: z.string().min(3),
  slug: z.string().min(3).regex(/^[a-z0-9-]+$/),
  description: z.string().optional(),
  startsAt: z.coerce.date(),
  endsAt: z.coerce.date(),
  registrationOpensAt: z.coerce.date(),
  registrationClosesAt: z.coerce.date(),
  judgingStartsAt: z.coerce.date(),
  judgingEndsAt: z.coerce.date(),
});

export type CreateHackathonInput = z.infer<typeof CreateHackathonSchema>;
```

```ts
// modules/judging/schemas.ts
import { z } from 'zod';

export const SubmitScoreSchema = z.object({
  submissionId: z.string().min(1),
  criterionId: z.string().min(1),
  value: z.number().int().min(0).max(10),
  comment: z.string().max(1000).optional(),
});
```

### 5.2 Ejemplos de esquemas (sponsors)

```ts
// modules/organizations/schemas.ts
export const UpdateOrganizationSchema = z.object({
  name: z.string().min(3),
  description: z.string().max(1000).optional(),
  logoUrl: z.string().url().optional(),
  industry: z.string().max(255).optional(),
});
```

```ts
// modules/challenges/schemas.ts
export const CreateChallengeSchema = z.object({
  hackathonId: z.string().min(1),
  sponsorshipId: z.string().min(1),
  title: z.string().min(3),
  description: z.string().min(10),
  tags: z.array(z.string()).optional(),
});

export const UpdateChallengeSchema = CreateChallengeSchema.extend({
  id: z.string().min(1),
});
```

```ts
// modules/sponsorShortlist/schemas.ts
export const ToggleShortlistSchema = z.object({
  submissionId: z.string().min(1),
});
```

### 5.3 Uso en acciones y servicios

Ejemplo original (se conserva):

```ts
// modules/judging/actions.ts
'use server';

import { SubmitScoreSchema } from './schemas';
import { submitScore } from './service';
import { getCurrentUser } from '@/core/auth';

export async function submitScoreAction(rawInput: unknown) {
  const user = await getCurrentUser();
  if (!user) throw new Error('Unauthorized');

  const input = SubmitScoreSchema.parse(rawInput);
  return submitScore(input, user);
}
```

Ejemplo sponsor:

```ts
// modules/challenges/actions.ts
'use server';

import { CreateChallengeSchema } from './schemas';
import { createChallenge } from './service';
import { getCurrentUser } from '@/core/auth';

export async function createChallengeAction(rawInput: unknown) {
  const user = await getCurrentUser();
  if (!user) throw new Error('Unauthorized');

  const input = CreateChallengeSchema.parse(rawInput);
  return createChallenge(input, user);
}
```

---

## 6. Supabase Realtime – Diseño de Leaderboard Live

Se mantiene el diseño original, con pequeñas extensiones:

### 6.1 Objetivo

* Cada vez que un juez crea o actualiza un `Score`, **todas las vistas de leaderboard** conectadas al hackathon se actualizan en tiempo (casi) real:

  * Vista participante.
  * Vista organizador.
  * Vista sponsor.

### 6.2 Estrategia

* Usar **Postgres Changes** de Supabase Realtime sobre la tabla `Score`.
* Filtro por hackathon:

  * Añadir columna `hackathonId` en `Score` (denormalización controlada).
  * O crear una `VIEW` que exponga `hackathonId` derivada de `Submission`.

Para simplificar, el MVP Pro usa el enfoque de denormalización:

```prisma
model Score {
  // ...
  hackathonId String   // guardado en el momento de crear score
}
```

### 6.3 Cliente Realtime

```ts
// core/realtime.ts
'use client';

import { createClient } from '@supabase/supabase-js';

export function createBrowserSupabaseClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

```ts
// modules/leaderboard/useLeaderboardRealtime.ts
'use client';

import { useEffect } from 'react';
import { createBrowserSupabaseClient } from '@/core/realtime';

export function useLeaderboardRealtime(hackathonId: string, onChange: () => void) {
  useEffect(() => {
    const supabase = createBrowserSupabaseClient();

    const channel = supabase
      .channel(`hackathon:${hackathonId}:scores`)
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'Score',
          filter: `hackathonId=eq.${hackathonId}`,
        },
        () => {
          onChange();
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [hackathonId, onChange]);
}
```

### 6.4 Integración en el leaderboard

Se conserva exactamente el patrón del documento original:

* Página server:

```ts
// app/hackathons/[hackathonId]/leaderboard/page.tsx
import { getLeaderboard } from '@/modules/leaderboard/queries';
import LeaderboardClient from './LeaderboardClient';

export default async function LeaderboardPage({ params }: { params: { hackathonId: string } }) {
  const data = await getLeaderboard(params.hackathonId);
  return <LeaderboardClient hackathonId={params.hackathonId} initialData={data} />;
}
```

* Componente client:

```ts
// app/hackathons/[hackathonId]/leaderboard/LeaderboardClient.tsx
'use client';

import { useState, useCallback } from 'react';
import { useLeaderboardRealtime } from '@/modules/leaderboard/useLeaderboardRealtime';

export default function LeaderboardClient({ hackathonId, initialData }) {
  const [data, setData] = useState(initialData);

  const refresh = useCallback(async () => {
    const res = await fetch(`/api/leaderboard?h=${hackathonId}`);
    const json = await res.json();
    setData(json);
  }, [hackathonId]);

  useLeaderboardRealtime(hackathonId, refresh);

  return (
    <div>
      {/* Render de la tabla con data */}
    </div>
  );
}
```

* API simple:

```ts
// app/api/leaderboard/route.ts
import { NextResponse } from 'next/server';
import { getLeaderboard } from '@/modules/leaderboard/queries';

export async function GET(req: Request) {
  const { searchParams } = new URL(req.url);
  const hackathonId = searchParams.get('h');
  if (!hackathonId) {
    return NextResponse.json({ error: 'Missing hackathonId' }, { status: 400 });
  }

  const data = await getLeaderboard(hackathonId);
  return NextResponse.json(data);
}
```

Sponsors usan el mismo endpoint y realtime, agregando filtros client-side por `challengeId` y shortlist cuando corresponda.

---

## 7. Observabilidad y Manejo de Errores

### 7.1 Sentry

Se mantiene la estrategia original:

* Integración con Sentry en:

  * `next.config.mjs`.
  * Inicialización global (según SDK).
* Convención:

  * Capturar errores en actions y services con contexto:

    * `hackathon_id`
    * `user_id`
    * `role`
    * `organization_id` (cuando aplique, para sponsors)

```ts
// core/errors.ts
import * as Sentry from '@sentry/nextjs';

export function captureError(error: unknown, context?: Record<string, any>) {
  Sentry.captureException(error, {
    extra: context,
  });
}
```

### 7.2 Estrategia de errores

* En `services`:

  * Lanzar errores de dominio como `ForbiddenError`, `ValidationError`, `NotFoundError`.
* En `actions`:

  * Capturar errores y:

    * Mapear a errores de formulario (ej. `formState.errors`).
    * Reportar a Sentry en background.
    * Evitar exponer detalles internos al usuario final.

---

## 8. Configuración y Entornos

### 8.1 Variables de entorno

Se mantiene la organización original:

* `.env.local` (no se versiona).
* `.env.example` como plantilla.

Variables críticas:

* `DATABASE_URL` – conexión a Postgres (Supabase).
* `NEXT_PUBLIC_SUPABASE_URL`
* `NEXT_PUBLIC_SUPABASE_ANON_KEY`
* `CLERK_PUBLISHABLE_KEY`
* `CLERK_SECRET_KEY`
* `SENTRY_DSN`

### 8.2 Entornos

* `development`:

  * Supabase proyecto dev.
  * Clerk dev.
  * Sentry desactivado o DSN de prueba.
* `staging` (opcional pero recomendable).
* `production`:

  * Supabase prod.
  * Clerk prod.
  * Sentry prod.

---

## 9. Roadmap Técnico del MVP

Se mantiene la estructura de fases del documento original, adaptando Fase 2 para incluir sponsors.

### Fase 0 – Setup

* Crear proyecto Next.js con App Router.
* Conectar Prisma a Supabase.
* Configurar Clerk.
* Configurar Sentry.
* Crear estructura base de carpetas (`core/`, `modules/`, `app/`).

### Fase 1 – Dominio principal (Participant, Judge, Organizer)

* Implementar modelos Prisma mínimos:

  * Profile, Hackathon, Team, TeamMember, Submission, Criterion, Score.
* Implementar seeds:

  * 1 hackathon demo.
  * ~10 equipos.
  * ~20 usuarios (con roles PARTICIPANT/JUDGE/ORGANIZER).
* Implementar flujos base:

  * Crear hackathon (admin).
  * Crear equipo + unirse (participant).
  * Crear submission.
  * Crear criterios.
  * Calificar submission (judge).
  * Leaderboard simple (sin realtime aún).

### Fase 2 – Realtime + Sponsor

1. **Realtime**

   * Configurar Supabase Realtime sobre `Score`.
   * Implementar `useLeaderboardRealtime`.
   * Integrarlo en la página de leaderboard.

2. **Sponsor**

   * Añadir entidades:

     * Organization, OrganizationMember, Sponsorship, Challenge, SponsorShortlist.
   * Flujos:

     * Sponsor:

       * Edición de organización.
       * Ver hackathones patrocinados.
       * Crear/editar challenges.
       * Ver submissions filtrados por challenges.
       * Marcar favoritos (shortlist).
     * Organizer:

       * Crear sponsorships y asociarlos a hackathones.

### Fase 3 – Endurecimiento

* RBAC completo y validado en todos los servicios.
* Validación Zod en todos los flujos críticos.
* Mensajes de error amigables y consistentes.
* Revisión de índices en DB.
* Pruebas manuales tipo E2E:

  * login → crear equipo → subir submission → calificar → ver leaderboard.
  * login sponsor → crear challenge → ver submissions asociados → shortlist.

---

## 10. Futuras Extensiones (fuera del MVP, pero previstas)

Se mantiene el espíritu original, ajustando sponsors a su nueva realidad:

* **Sponsors / Empresas (avanzado)**:

  * Reportes dedicados tipo `SponsorReport`:

    * Contactos, métricas específicas por challenge.
    * Export en PDF/CSV.
  * Integración con pagos para tiers de sponsorship (Diamante/Platino/Oro).

* **Métricas avanzadas**:

  * Tablas `ParticipantStats`, `TeamStats`, `HackathonInsights`.
  * Dashboards de analítica para organizers y sponsors.

* **IA & análisis avanzado**:

  * Análisis cualitativo de submissions.
  * Semántica de proyectos para matching con necesidades de sponsor.

* **Turborepo / Ecosistema**:

  * Dividir en `apps/web`, `apps/admin`, `apps/judge`, `apps/sponsor`.
  * Extraer `packages/db`, `packages/auth`, `packages/ui`, `packages/realtime`.

* **API pública**:

  * Endpoints REST/GraphQL para:

    * Listar hackathones, equipos, resultados.
    * Integrarse con otras plataformas.
