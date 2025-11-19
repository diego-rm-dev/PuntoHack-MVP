<div align="center">

# 📐 Technical Design Document
## PuntoHack MVP Pro

**Version:** 1.0  
**Last Updated:** November 2025  
**Status:** Active Development

[Overview](#1-context--objectives) • [Scope](#2-mvp-scope) • [Architecture](#3-technical-architecture) • [Data Model](#4-data-model) • [Auth & RBAC](#5-authentication--authorization)

</div>

---

## Table of Contents

1. [Context & Objectives](#1-context--objectives)
2. [MVP Scope](#2-mvp-scope)
   - [Supported Roles](#21-supported-roles)
   - [Functional Flows](#22-functional-flows-by-role)
   - [Non-Functional Requirements](#23-non-functional-requirements)
3. [Technical Architecture](#3-technical-architecture)
4. [Data Model](#4-data-model)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Validation Layer](#6-validation-layer)
7. [Real-time Infrastructure](#7-real-time-infrastructure)
8. [Observability & Error Handling](#8-observability--error-handling)
9. [Configuration & Environments](#9-configuration--environments)
10. [Technical Roadmap](#10-technical-roadmap)
11. [Future Extensions](#11-future-extensions)

---

## 1. Context & Objectives

### 1.1 Overview

**PuntoHack** is a comprehensive web platform designed to centralize hackathon management with focus on:

- ✅ **Complete event operations:** Registration, teams, submissions, judges, evaluation
- ✅ **Real-time leaderboard:** Live rankings updated in <1 second
- ✅ **Solid foundation:** Built for advanced metrics and future features (AI, reports, sponsors, external integrations)

### 1.2 MVP Pro Definition

This document defines the **MVP Pro** of PuntoHack:

| Characteristic | Description |
|----------------|-------------|
| **Usability** | Production-ready for real 1-3 day hackathons |
| **Implementation** | Professional and scalable architecture |
| **Technology Stack** | Supabase Realtime, RBAC, Zod, Sentry integrated from day one |
| **Structure** | Well-structured Next.js monolith ready to evolve into ecosystem (microapps, Turborepo, additional apps) without core rewrite |

### 1.3 Core Actors

The MVP Pro considers **four primary actors**:

1. **🎮 Participant / Hacker** - Creates/joins teams, submits projects
2. **⚖️ Judge** - Evaluates submissions based on configurable criteria
3. **👔 Organizer / Admin** - Configures hackathons, manages judges, reviews results
4. **🏢 Sponsor / Company** - Defines challenges, explores projects, builds shortlist

> **Note:** Sponsors have focused but functional scope in MVP Pro. Advanced features (detailed reports, deep AI metrics, payment processing) are planned for future extensions.

---

## 2. MVP Scope

### 2.1 Supported Roles

#### 🎮 Participant / Hacker

**Person who participates in the hackathon, creates or joins teams, uploads projects (submissions).**

**Core Capabilities:**
- Authenticate via Clerk
- Complete profile with technical stack and preferred role
- Browse available hackathons
- Create or join teams using invitation codes
- Submit projects with repo/demo links
- View real-time leaderboard

---

#### ⚖️ Judge

**Evaluates assigned submissions according to hackathon-specific parameterizable criteria.**

**Core Capabilities:**
- Access judge panel
- View assigned submissions
- Evaluate projects using weighted criteria (0-10 scale)
- Submit scores with optional comments
- Trigger real-time leaderboard updates

---

#### 👔 Organizer / Admin

**Configures hackathons, evaluation criteria, assigns judges, reviews teams/submissions and views leaderboard.**

**Core Capabilities:**
- Create and configure hackathons
- Define evaluation criteria with weights
- Manage hackathon state transitions (DRAFT → REGISTRATION → RUNNING → JUDGING → FINISHED)
- Assign judges to hackathons/submissions
- Configure sponsorships
- View comprehensive results and leaderboards

---

#### 🏢 Sponsor / Company

**Represents a sponsoring organization of the hackathon. Can manage company profile, define challenges in hackathons where they have sponsorship, navigate associated projects and mark favorites (shortlist).**

**Core Capabilities:**
- Link to organization profile
- Manage company information (name, logo, industry)
- View sponsored hackathons with tier levels
- Create and manage challenges
- Browse submissions by challenge
- Build shortlist of promising projects
- View filtered leaderboard

> **Note:** Although the original document considered sponsors "out of scope" for the first MVP, this **MVP Pro** includes them with initial operational but not advanced scope (no complex reports or payments yet).

---

### 2.2 Functional Flows by Role

#### 2.2.1 Participant / Hacker Flow

##### **1. Authentication**

- **Registration / login via Clerk**
- Creation/loading of **Profile** associated with Clerk's `userId`
- Complete profile with:
  - Name
  - Primary tech stack (optional)
  - Preferred technical role (frontend, backend, data, etc., optional)

##### **2. View Available Hackathons**

- **Route:** `/dashboard`
  - Display list of hackathons open for registration (`status = REGISTRATION`)
  - Display hackathons already participating in (any state)
- Each hackathon should display:
  - Name, short description
  - Key dates
  - Current state
  - Visible sponsors and their challenges (informative)

##### **3. Participate in a Hackathon**

- From hackathon detail (`/hackathons/[hackathonId]`):
  - View complete details: rules, dates, sponsors, general criteria
  - Join as participant:
    - Create participation record (implicit via `TeamMember`/registration or specific entity)
- System must validate:
  - Hackathon is in `REGISTRATION` state (or configuration that allows it)
  - User has `Profile` created

##### **4. Team Management**

**Create Team:**
- Fields: name, optional description
- Mandatory association with hackathon
- Generation of unique invitation code (`code`)
- Automatic creation of `TeamMember` for creator

**Join Existing Team:**
- Enter team invitation code
- Validations:
  - Team belongs to hackathon
  - Hackathon allows new members (state)
  - Member limit not exceeded (if defined)
- View team members
- Share invitation code

**MVP Limitations:**
- Member removal not implemented
- No complex internal roles (owner and members without internal permission hierarchy)

##### **5. Submit Project**

- **One final submission per team per hackathon** (MVP invariant)
- **Minimum fields:**
  - Project title
  - Short description
  - Repository URL (GitHub, etc.)
  - Demo URL (if applicable)
  - Optional additional links
  - Optional `challengeId` to indicate which Sponsor challenge the project addresses

**Validations:**
- User must be team member
- Team must belong to hackathon
- Hackathon must be in `RUNNING` state
- Must be within submission window (before `judgingStartsAt`)

**Behavior:**
- If team has no submission, create one
- If already exists, can edit submission while hackathon is in `RUNNING`
- No new submissions or edits allowed if hackathon is in `JUDGING` or `FINISHED`

##### **6. View Leaderboard**

- View team position in ranking at `/hackathons/[hackathonId]/leaderboard`
- View global team rankings with scores:
  - Total score (weighted sum of criteria)
- **Real-time updated leaderboard:**
  - Each new or updated `Score` by a judge should be reflected in <1s in participant view

---

#### 2.2.2 Judge Flow

##### **1. Access Judge Panel**

- **Route:** `/judge`
  - List of hackathons where `Profile` has `JUDGE` role or is assigned as judge
  - Show hackathon state (RUNNING, JUDGING, FINISHED)
- Select hackathon to view projects for evaluation (normally active in `JUDGING`)

##### **2. Evaluate Submissions**

- List of assigned submissions (simple MVP mode: all hackathon submissions; advanced optional mode: `JudgeAssignment`)
- For each submission:
  - View detail:
    - Team data (name, members)
    - Project data (title, description, URLs)
    - Associated challenge (if applicable)
  - View hackathon evaluation criteria:
    - Examples: Innovation, Impact, Technical Execution
    - Each criterion has a weight (1-100) defined by organizer
  - Enter score per criterion:
    - Integer value (e.g., 0-10)
    - Defined by platform; range validated

##### **3. Save Score**

When submitting scores:

**Persistence:**
- Perform `upsert` of `Score` for each `(submissionId, judgeId, criterionId)`

**Recalculate total score:**
- System must be able to query submission's total score as weighted sum of criteria
- Can be query calculation or pre-aggregation if optimized later

**Trigger leaderboard update:**
- Supabase Realtime:
  - `postgres_changes` event on `Score` table
  - Subscribed clients (participant, organizer, sponsor leaderboards) re-fetch data

##### **4. Edit Score (Optional in MVP)**

- Allow updating scores while hackathon is in `JUDGING` state
- Restriction:
  - Cannot modify scores if hackathon is `FINISHED`
- Each change must also trigger leaderboard updates

---

#### 2.2.3 Organizer / Admin Flow

##### **1. Authenticate with Admin/Organizer Role**

- Role assignment:
  - Can be done initially via seeds or simple internal panel
- Authentication via Clerk
- `Profile.role` in `{ORGANIZER, ADMIN}`

##### **2. Create and Manage Hackathons**

**Create Hackathon:**
- Name
- Slug (unique)
- Description
- Key dates:
  - Registration opens (`registrationOpensAt`)
  - Registration closes (`registrationClosesAt`)
  - Hackathon starts (`startsAt` or `runningStartsAt`)
  - Hackathon ends (`endsAt` or `runningEndsAt`)
  - Judging starts (`judgingStartsAt`)
  - Judging ends (`judgingEndsAt`)
- Initial state: `DRAFT`

**Change Hackathon State:**
- Follow simple rules: `DRAFT` → `REGISTRATION` → `RUNNING` → `JUDGING` → `FINISHED`

**Validations:**
- Don't allow transition to `RUNNING` if minimum criteria not defined
- Don't allow transition to `JUDGING` if at least one judge not assigned (recommended rule)
- Validate date coherence (registration before running, running before judging, etc.)

##### **3. Evaluation Criteria**

Define criteria for a hackathon:
- Name
- Short description
- Weight (1-100)

**Operations:**
- Create criterion
- Edit criterion
- Delete criterion if no associated scores (or use soft-delete if preferred)

**Validations:**
- Weight > 0
- Optional: validate that sum of weights is 100 (recommended but not mandatory in MVP; can be used as UI warning)

##### **4. Judge Management**

- View list of users with `JUDGE` role
- Assign judges to a hackathon:
  - Save relationship between `Profile` (JUDGE) and `Hackathon`
- Assign judges to submissions (optional/future mode):
  - Minimum in MVP: all judges evaluate all submissions
  - Future extension: `JudgeAssignment` table (judge-submission)

##### **5. Teams and Submissions Visibility**

- View team listing by hackathon:
  - Team name
  - Number of members
- View team members
- View team submissions:
  - Basic data
  - Associated challenge (if any)
  - Aggregated scores:
    - Total score
    - Average per criterion, if desired

##### **6. Leaderboard and Results**

- View global hackathon leaderboard
- Sort by total score
- First iteration can show:
  - Team name
  - Total score
- Internal extensions:
  - View breakdown by criteria and/or by judge
- Export:
  - In strict MVP can postpone CSV/JSON export, but design should make clear it's relatively easy to add

---

#### 2.2.4 Sponsor / Company Flow

##### **1. Authenticate and Link to Organization**

- Login with Clerk
- `Profile.role = SPONSOR`
- Associated with `Organization` of type `SPONSOR` via `OrganizationMember`
- Multiple sponsor users per organization possible

##### **2. Manage Company Profile**

Edit `Organization` data:
- Name
- Description
- Logo (URL)
- Industry/sector

These data can be displayed:
- In hackathon detail as "official sponsor"
- In sponsor view

##### **3. View Sponsored Hackathons**

- **Route:** `/sponsor/hackathons`
  - List hackathons associated with `Sponsorship` for the `Organization`
  - Show tier (Diamond, Platinum, Gold, etc.)
  - Event state
- Only can access detail of hackathons with active `Sponsorship`

##### **4. Create and Manage Challenges**

Within a sponsored hackathon:

**Create Challenges:**
- Title
- Detailed challenge description
- Tags (technologies, areas of interest)

**Edit/Delete Challenges:**
- Enabled while hackathon is in `DRAFT` or `REGISTRATION`

Challenges are "markers" that teams can select when registering their submission.

##### **5. Explore Projects**

- View hackathon submissions list
- Filter:
  - Only submissions associated with organization's challenges
  - By specific challenge
- View submission detail:
  - Project information
  - Team
  - Stack (if included in participant profiles)
  - Total score when there are scores (from `JUDGING` onwards)

##### **6. Favorites Shortlist**

- Mark submissions as favorites:
  - Create records in `SponsorShortlist` by `profileId`
- View favorites list:
  - Specific filter in submissions view to show only shortlist
- In MVP, shortlist is personal per user; in later phase can consolidate favorites at `Organization` level

##### **7. Sponsor Leaderboard**

- View hackathon leaderboard:
  - Same source as public/internal view
- UI filters:
  - View only teams associated with their challenges
- Benefit:
  - Sponsors quickly see which top teams address their challenges

---

### 2.3 Non-Functional Requirements

#### 🚀 Performance

**Leaderboard:**
- Recalculate (via query) and show changes in <1s after a `score_update` from client perspective
- Aggregation calculations must be optimized with proper indexes and specific queries

**Expected Scenarios:**
- Up to ~500 participants
- ~100 teams
- ~300-400 submissions

#### 📈 Scalability

**Design oriented to:**
- Separate domain (services/repositories) from framework (Next.js)
- Facilitate growth to multiple simultaneous hackathons

**Use of Prisma + Postgres to allow:**
- Controlled migrations
- Query optimization with indexes

#### 🔒 Security

- **Authentication** with Clerk (sessions, JWT, etc.)
- **Authorization** with centralized RBAC (`core/rbac.ts`)
- **Strict validation** with Zod on all external inputs:
  - Next Actions
  - Route Handlers
- **Don't expose critical actions** (create hackathon, scores, challenges, shortlist) without:
  - Authenticated user
  - Explicit role and ownership verification (associated entity)

#### 📊 Observability

**Integration with Sentry:**
- Error capture in actions and services
- Tags by `hackathon_id`, `user_id`, `role`, `organization_id` when applicable

**Basic console logs** at application level for debugging during dev/staging

#### 🛠️ Maintainability

- **Modular code** by domain (`modules/*`)
- **Clear layers:**
  - `actions` → `services` → `repositories`
- **Prisma Schema:**
  - Considered **source of truth** of data model
  - All structural modifications go through migrations

---

## 3. Technical Architecture

### 3.1 Overview

The MVP Pro architecture is a **Next.js monolith (App Router, RSC-first)**:

**Frontend and internal backend** in the same repo:
- UI built with React:
  - Server Components for read-intensive views (hackathon detail, leaderboard, etc.)
  - Client Components when interaction required (forms, realtime)

**Backend implemented with:**
- Server Actions in components
- Route Handlers (`app/api/*`) for specific endpoints (e.g., `GET /api/leaderboard`)

**Main Components:**

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Web Layer** | Next.js 15 | App Router, RSC, Server Actions |
| **Database** | PostgreSQL (Supabase) | Relational data with Realtime |
| **ORM** | Prisma | Type-safe client, migrations manager |
| **Realtime** | Supabase Realtime | Listening to `Score` table changes |
| **Auth** | Clerk | Authentication service |
| **RBAC** | `core/rbac.ts` | Permission helpers |
| **Validation** | Zod | Validate inputs in all critical actions |
| **Monitoring** | Sentry | Observability and error tracking |

---

### 3.2 Repository Structure (MVP)

```txt
puntohack/
  package.json
  prisma/
    schema.prisma          # Database schema (source of truth)
    migrations/            # Database migrations
    seeds/                 # Seed data
  
  src/
    app/                   # Next.js App Router
      layout.tsx
      page.tsx             # Landing / welcome
      
      dashboard/
        page.tsx
      
      hackathons/
        [hackathonId]/
          page.tsx         # Hackathon detail
          leaderboard/
            page.tsx       # Leaderboard (server + client)
      
      admin/
        layout.tsx
        page.tsx           # Admin summary
        hackathons/
          page.tsx         # List hackathons
          create/
            page.tsx
          [hackathonId]/
            page.tsx       # Manage hackathon
      
      judge/
        page.tsx           # Assigned hackathons/submissions
        submissions/
          [submissionId]/
            page.tsx       # Score submission
      
      sponsor/
        page.tsx           # Sponsor overview
        organization/
          edit/
            page.tsx       # Edit company profile
        hackathons/
          page.tsx         # List sponsored hackathons
          [hackathonId]/
            page.tsx       # Overview (tabs: challenges, submissions, shortlist)
      
      api/
        leaderboard/
          route.ts         # GET leaderboard JSON
    
    core/                  # Core infrastructure
      db.ts                # Prisma client
      auth.ts              # Clerk + Profile resolver
      rbac.ts              # Permission helpers (including SPONSOR)
      realtime.ts          # Supabase Realtime client (browser)
      errors.ts            # Error helpers + Sentry
      config.ts            # Environment variable management
    
    modules/               # Domain modules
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
        queries.ts         # Optimized read operations
        service.ts         # Calculation/aggregation logic
      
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
      ui/                  # UI components (buttons, tables, layouts, etc.)
      utils/
        dates.ts
        formatting.ts
        types.ts
```

---

### 3.3 Internal Design Patterns

#### 3.3.1 Layers per Module

Each domain module follows this structure:

**`schemas.ts`**
- Zod schemas for inputs/outputs:
  - Creation/update DTOs
  - Search filters

**`repository.ts`**
- Pure functions using Prisma:
  - No permission logic
  - No knowledge of Next or HTTP

**`service.ts`**
- Orchestration:
  - Zod validation (if not done in previous layer)
  - Calls to `repository`
  - Business logic (dates, limits, states, RBAC rules)
  - Use of `core/rbac` to verify permissions
  - Caching / invalidation (revalidateTag) when applicable

**`actions.ts`**
- Server Actions (or API handlers) that expose functionality to UI:
  - Receive `FormData` or typed input
  - Call services
  - Transform errors into responses for UI

**Benefits:**
- `services` can be reused from actions, route handlers, and in future, from other processes (workers, microservices)
- Domain is decoupled from framework, facilitating future migrations if deciding to extract a separate backend

---

## 4. Data Model (Prisma / Postgres)

### 4.1 Key Entities

**Core Domain:**
- `Profile` – Internal user with role and metadata
- `Hackathon` – Central event
- `Team` – Team within a hackathon
- `TeamMember` – User-team relationship
- `Submission` – Project delivered by team
- `Criterion` – Evaluation criterion
- `Score` – Score by judge per criterion

**Sponsor Domain:**
- `Organization` – Sponsor company
- `OrganizationMember` – Organization user memberships
- `Sponsorship` – Organization-hackathon relationship with tier
- `Challenge` – Sponsor-defined challenge
- `SponsorShortlist` – Sponsor's favorite submissions

### 4.2 Base Prisma Definition (Updated with SPONSOR)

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
  extraLinks  String?   // JSON string or plain text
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
  weight      Int      // Relative weight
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

### 4.3 Sponsor Entities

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
  tags           String?       // JSON string or CSV tags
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

### 4.4 Indexes and Considerations

**Recommended Indexes:**
- `Submission(hackathonId, teamId)`
- `Score(submissionId)`
- `Score(hackathonId)`
- `TeamMember(teamId, profileId)`
- `Hackathon(slug)`
- `Sponsorship(organizationId, hackathonId)`
- `Challenge(hackathonId, sponsorshipId)`
- `SponsorShortlist(profileId, submissionId)` (already guaranteed by `@@unique`)

**Invariants:**
- A team can only have **1 final submission** per hackathon:
  - `@@unique([hackathonId, teamId])` in `Submission` if you want to harden the constraint
- A `Profile` can only shortlist a submission once:
  - `@@unique([profileId, submissionId])` in `SponsorShortlist`

---

## 5. Authentication & Authorization (Auth & RBAC)

### 5.1 Auth with Clerk

Clerk handles:
- Registration/login
- Sessions (secure cookies)
- Email/password and social login

**Backend Integration:**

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

**For Sponsors:**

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

### 5.2 RBAC

**Roles:**
- `PARTICIPANT`
- `JUDGE`
- `ORGANIZER`
- `ADMIN`
- `SPONSOR`

**Helper Examples (`core/rbac.ts`):**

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
  // MVP: any JUDGE assigned to hackathon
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

**General Policies:**

| Role | Permissions |
|------|-------------|
| **ORGANIZER/ADMIN** | Create hackathons, change state, configure criteria, define sponsorships |
| **JUDGE** | Create/edit `Score` on assigned submissions |
| **PARTICIPANT** | Create teams, join teams, create/edit team submissions |
| **SPONSOR** | Manage organization, create challenges, build shortlist |

---

## 6. Validation Layer

### 6.1 Schema Examples

**Hackathons:**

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

**Judging:**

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

**Sponsors:**

```ts
// modules/organizations/schemas.ts
export const UpdateOrganizationSchema = z.object({
  name: z.string().min(3),
  description: z.string().max(1000).optional(),
  logoUrl: z.string().url().optional(),
  industry: z.string().max(255).optional(),
});

// modules/challenges/schemas.ts
export const CreateChallengeSchema = z.object({
  hackathonId: z.string().min(1),
  sponsorshipId: z.string().min(1),
  title: z.string().min(3),
  description: z.string().min(10),
  tags: z.array(z.string()).optional(),
});

// modules/sponsorShortlist/schemas.ts
export const ToggleShortlistSchema = z.object({
  submissionId: z.string().min(1),
});
```

### 6.2 Usage in Actions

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

---

## 7. Real-time Infrastructure

### 7.1 Objective

Every time a judge creates or updates a `Score`, **all connected leaderboard views** update in near real-time (<1s):
- Participant view
- Organizer view
- Sponsor view

### 7.2 Strategy

Use **Supabase Realtime Postgres Changes** on `Score` table.

**Hackathon Filtering:**
- Add `hackathonId` column in `Score` (controlled denormalization)

```prisma
model Score {
  // ...
  hackathonId String   // Stored at score creation
}
```

### 7.3 Realtime Client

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

### 7.4 Leaderboard Integration

**Server Page:**

```ts
// app/hackathons/[hackathonId]/leaderboard/page.tsx
import { getLeaderboard } from '@/modules/leaderboard/queries';
import LeaderboardClient from './LeaderboardClient';

export default async function LeaderboardPage({ params }: { params: { hackathonId: string } }) {
  const data = await getLeaderboard(params.hackathonId);
  return <LeaderboardClient hackathonId={params.hackathonId} initialData={data} />;
}
```

**Client Component:**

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
      {/* Render leaderboard table */}
    </div>
  );
}
```

**API Endpoint:**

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

---

## 8. Observability & Error Handling

### 8.1 Sentry

**Integration:**
- `next.config.mjs`
- Global initialization

```ts
// core/errors.ts
import * as Sentry from '@sentry/nextjs';

export function captureError(error: unknown, context?: Record<string, any>) {
  Sentry.captureException(error, {
    extra: context,
  });
}
```

**Contextual Tags:**
- `hackathon_id`
- `user_id`
- `role`
- `organization_id` (for sponsors)

### 8.2 Error Strategy

**In `services`:**
- Throw domain errors: `ForbiddenError`, `ValidationError`, `NotFoundError`

**In `actions`:**
- Catch errors and:
  - Map to form errors (e.g., `formState.errors`)
  - Report to Sentry in background
  - Avoid exposing internal details to end user

---

## 9. Configuration & Environments

### 9.1 Environment Variables

**File Structure:**
- `.env.local` (not versioned)
- `.env.example` (template)

**Critical Variables:**
- `DATABASE_URL` – Postgres connection (Supabase)
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`
- `SENTRY_DSN`

### 9.2 Environments

| Environment | Database | Auth | Monitoring |
|-------------|----------|------|------------|
| **Development** | Supabase Dev | Clerk Dev | Sentry Dev/Off |
| **Staging** | Supabase Staging | Clerk Staging | Sentry Staging |
| **Production** | Supabase Prod | Clerk Prod | Sentry Prod |

---

## 10. Technical Roadmap

### Phase 0: Setup ✅
- [x] Create Next.js project with App Router
- [x] Connect Prisma to Supabase
- [x] Configure Clerk
- [x] Configure Sentry
- [x] Create base folder structure (`core/`, `modules/`, `app/`)

### Phase 1: Core Domain 🚧
- [ ] Implement minimal Prisma models
- [ ] Implement seeds
- [ ] Implement base flows:
  - [ ] Create hackathon (admin)
  - [ ] Create/join team (participant)
  - [ ] Create submission
  - [ ] Define criteria
  - [ ] Score submission (judge)
  - [ ] Simple leaderboard (no realtime yet)

### Phase 2: Realtime + Sponsors 📋
1. **Realtime:**
   - [ ] Configure Supabase Realtime on `Score`
   - [ ] Implement `useLeaderboardRealtime`
   - [ ] Integrate into leaderboard page

2. **Sponsor:**
   - [ ] Add entities: Organization, OrganizationMember, Sponsorship, Challenge, SponsorShortlist
   - [ ] Sponsor flows
   - [ ] Organizer flows for sponsorships

### Phase 3: Hardening 🔒
- [ ] Complete RBAC implementation
- [ ] Zod validation on all critical flows
- [ ] Friendly and consistent error messages
- [ ] Database index review
- [ ] Manual E2E testing

---

## 11. Future Extensions

### 🚀 Advanced Sponsor Features
- Dedicated reports: `SponsorReport` with contacts, challenge-specific metrics
- PDF/CSV export
- Payment integration for sponsorship tiers (Diamond/Platinum/Gold)

### 📊 Advanced Metrics
- Tables: `ParticipantStats`, `TeamStats`, `HackathonInsights`
- Analytics dashboards for organizers and sponsors

### 🤖 AI & Advanced Analysis
- Qualitative submission analysis
- Project semantics for sponsor-needs matching

### 🏗️ Turborepo / Ecosystem
- Split into: `apps/web`, `apps/admin`, `apps/judge`, `apps/sponsor`
- Extract: `packages/db`, `packages/auth`, `packages/ui`, `packages/realtime`

### 🌐 Public API
- REST/GraphQL endpoints for:
  - List hackathons, teams, results
  - External platform integrations

---

<div align="center">

**[⬆ Back to Top](#-technical-design-document)**

---

*Last Updated: November 2025*  
*Document Version: 1.0*  
*Status: Active Development*

</div>
