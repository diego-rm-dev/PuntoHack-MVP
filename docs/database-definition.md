<div align="center">

# 🗄️ Database Model Document
## PuntoHack MVP Pro

**Version:** 1.0  
**Last Updated:** November 2025  
**Database:** PostgreSQL (Supabase)  
**ORM:** Prisma

[Introduction](#1-introduction) • [Entity Descriptions](#2-entity-descriptions) • [Relationships](#3-relationships-summary) • [ERM Diagram](#4-complete-erm-diagram)

</div>

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Entity Descriptions](#2-entity-descriptions)
   - [Core Domain](#core-domain)
   - [Evaluation Domain](#evaluation-domain)
   - [Sponsor Domain](#sponsor-domain)
3. [Relationships Summary](#3-relationships-summary)
4. [Complete ERM Diagram](#4-complete-erm-diagram)

---

## 1. Introduction

This document describes the **relational data model** for PuntoHack MVP Pro, based on PostgreSQL.

### Objectives

- ✅ Clearly define each table, its fields, and relationships
- ✅ Align the model with functional flows for:
  - Participant (Hacker)
  - Judge
  - Organizer / Admin
  - Sponsor / Company
- ✅ Provide an **ERM in Eraser format** as visual source of truth for design and implementation (Prisma, migrations, etc.)

### Domain Organization

The model is organized into three major domains:

1. **🎮 Core: Hackathon and Participation**
2. **⚖️ Evaluation: Judges and Scoring**
3. **🏢 Sponsors: Organizations and Challenges**

---

## 2. Entity Descriptions

## Core Domain

### 2.1. `profiles`

**Purpose:**  
Represents the internal identity of users in PuntoHack. It's the bridge between the authentication system (Clerk) and the business domain (hackathons, teams, judges, sponsors).

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique internal profile identifier (cuid/uuid) |
| `user_id` | string | User ID in Clerk. Links authenticated session with internal profile |
| `name` | string | User's display name on the platform |
| `role` | string | Global account role: `PARTICIPANT`, `JUDGE`, `ORGANIZER`, `ADMIN`, `SPONSOR` |
| `created_at` | timestamp | Profile creation date and time |

**Referenced By:**
- `hackathon_participations.profile_id`
- `team_members.profile_id`
- `scores.judge_id`
- `hackathon_judges.profile_id`
- `judge_submission_assignments.judge_id`
- `organization_members.profile_id`
- `sponsor_shortlists.profile_id`

**Typical Usage:**
- On Clerk login, search/create a record in `profiles`
- Source of truth for user's role in the app
- Associate user actions with domain entities (teams, scores, organizations, etc.)

---

### 2.2. `hackathons`

**Purpose:**  
Models each hackathon managed on the platform, with its basic configuration, state, and time windows.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique hackathon identifier |
| `name` | string | Event name (e.g., "PuntoHack LATAM 2025") |
| `slug` | string (unique) | URL-friendly identifier (`/hackathons/puntohack-latam-2025`) |
| `description` | string | General description, rules, event context |
| `status` | string | Lifecycle state: `DRAFT`, `REGISTRATION`, `RUNNING`, `JUDGING`, `FINISHED` |
| `starts_at` | timestamp | Hackathon start date/time |
| `ends_at` | timestamp | Hackathon end date/time |
| `registration_opens_at` | timestamp | Registration opening date/time |
| `registration_closes_at` | timestamp | Registration closing date/time |
| `judging_starts_at` | timestamp | Evaluation start date/time |
| `judging_ends_at` | timestamp | Evaluation end date/time |
| `created_at` | timestamp | Record creation date |

**Referenced By:**
- `hackathon_participations.hackathon_id`
- `teams.hackathon_id`
- `submissions.hackathon_id`
- `criteria.hackathon_id`
- `scores.hackathon_id`
- `hackathon_judges.hackathon_id`
- `sponsorships.hackathon_id`
- `challenges.hackathon_id`

**Typical Usage:**
- Hackathon list screen at `/dashboard`
- Permission control by state:
  - `REGISTRATION` → allows registration
  - `RUNNING` → allows creating/editing submissions
  - `JUDGING` → allows judges to score
  - `FINISHED` → everything in read-only mode
- Searches by `slug` to build friendly routes

---

### 2.3. `hackathon_participations`

**Purpose:**  
Records that a profile is formally registered in a hackathon, regardless of whether they belong to a team yet.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `profile_id` | string (FK) | → `profiles.id` |
| `created_at` | timestamp | Registration date |

**Typical Usage:**
- When a participant clicks "Join this hackathon"
- To validate:
  - Only registered users can create team or join one in that hackathon
- For statistics:
  - Number of participants per hackathon

---

### 2.4. `teams`

**Purpose:**  
Represents a team within a specific hackathon.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique team identifier |
| `hackathon_id` | string (FK) | Hackathon the team belongs to |
| `name` | string | Team name |
| `code` | string (unique) | Unique invitation code to share among participants |
| `created_at` | timestamp | Creation date |

**Referenced By:**
- `team_members.team_id`
- `submissions.team_id`

**Typical Usage:**
- Screen `/teams/:id` to view team data
- "Join team by code" flow
- Validate that a team belongs to the same hackathon as participant/submission

---

### 2.5. `team_members`

**Purpose:**  
Defines the relationship between profiles and teams, i.e., which members belong to which team.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `team_id` | string (FK) | → `teams.id` |
| `profile_id` | string (FK) | → `profiles.id` |
| `created_at` | timestamp | Membership creation date |

**Typical Usage:**
- Generate member list in `/teams/:id`
- Validate that user editing a submission belongs to the team owning that submission
- Apply business rules:
  - A profile shouldn't be in more than one team per hackathon (service-level/index rule)

---

### 2.6. `submissions`

**Purpose:**  
Stores projects submitted by teams for a specific hackathon.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique submission identifier |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `team_id` | string (FK) | → `teams.id` |
| `title` | string | Project title |
| `description` | string | Project description |
| `repo_url` | string | Repository URL |
| `demo_url` | string | Demo URL |
| `extra_links` | string | Text or JSON (e.g., additional links, documentation) |
| `challenge_id` | string (FK) | → `challenges.id` (optional) |
| `created_at` | timestamp | Submission creation date |

**Referenced By:**
- `scores.submission_id`
- `judge_submission_assignments.submission_id`
- `sponsor_shortlists.submission_id`

**Typical Usage:**
- Detail view `/submission/:id`
- Submission listing for judges
- Leaderboard calculation
- Filter submissions by challenge from sponsor panel

---

## Evaluation Domain

### 2.7. `criteria`

**Purpose:**  
Defines the evaluation criteria that apply to a hackathon (e.g., Innovation, Impact, Technical Execution).

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique criterion identifier |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `name` | string | Criterion name |
| `description` | string | Criterion description |
| `weight` | int | Relative weight within total (e.g., sum 100 across all) |
| `created_at` | timestamp | Creation date |

**Referenced By:**
- `scores.criterion_id`

**Typical Usage:**
- "Criteria" tab in `/admin/hackathons/:id`
- Judge evaluation form:
  - List of criteria and their weights
- Final submission score calculation logic

---

### 2.8. `scores`

**Purpose:**  
Stores the scores that a judge gives to a submission for a specific criterion.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique score identifier |
| `submission_id` | string (FK) | → `submissions.id` |
| `judge_id` | string (FK) | → `profiles.id` |
| `criterion_id` | string (FK) | → `criteria.id` |
| `hackathon_id` | string | Redundant but useful for filtering and realtime |
| `value` | int | Numeric score (e.g., 0-10) |
| `comment` | string | Optional comment |
| `created_at` | timestamp | Creation date |
| `updated_at` | timestamp | Last update date |

**Unique Constraint:** `[submission_id, judge_id, criterion_id]`

**Typical Usage:**
- Judge screen to create/edit scores
- Aggregate score calculation per submission
- Source of events for Supabase Realtime:
  - Each change in `scores` updates the live leaderboard

---

### 2.9. `hackathon_judges`

**Purpose:**  
Models which profiles act as judges in a specific hackathon.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `profile_id` | string (FK) | → `profiles.id` (judge) |
| `created_at` | timestamp | Assignment date |

**Typical Usage:**
- In `/judge`:
  - "Fetch all hackathons where this profile is a judge"
- "Judges" tab in `/admin/hackathons/:id`:
  - Manage assigned judges list
- Validation:
  - Only profiles assigned as judges can create `scores` for a hackathon

---

### 2.10. `judge_submission_assignments`

**Purpose:**  
Allows defining which specific submissions each judge should evaluate (to avoid forcing all to see all).

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `submission_id` | string (FK) | → `submissions.id` |
| `judge_id` | string (FK) | → `profiles.id` |
| `created_at` | timestamp | Assignment date |

**Typical Usage:**
- In `/judge`:
  - "Query submissions assigned to this judge in this hackathon"
- Additional backend validation:
  - Before creating a `score`, check if judge has assignment over that submission (if policy requires it)

---

## Sponsor Domain

### 2.11. `organizations`

**Purpose:**  
Represents entities like companies, sponsors, or organizations associated with the platform.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique organization identifier |
| `name` | string | Organization name |
| `description` | string | Description |
| `logo_url` | string | Logo URL |
| `industry` | string | Industry/sector |
| `type` | string | Example: `SPONSOR`, `ORGANIZER`, `OTHER` |
| `created_at` | timestamp | Creation date |

**Referenced By:**
- `organization_members.organization_id`
- `sponsorships.organization_id`

**Typical Usage:**
- As base for sponsors:
  - Sponsor organization participating in hackathons
- As organizer:
  - For hackathons organized by a specific entity

---

### 2.12. `organization_members`

**Purpose:**  
Defines which profiles can operate on behalf of an organization, including internal roles.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `organization_id` | string (FK) | → `organizations.id` |
| `profile_id` | string (FK) | → `profiles.id` |
| `role` | string | Example: `OWNER`, `MANAGER`, `VIEWER` |
| `created_at` | timestamp | Membership date |

**Unique Constraint:** `[organization_id, profile_id]`

**Typical Usage:**
- Sponsor panel (`/sponsor`):
  - Determine which users have access to the organization
- Permission control:
  - Only `OWNER`/`MANAGER` can create challenges, manage sponsorships, etc.

---

### 2.13. `sponsorships`

**Purpose:**  
Models the relationship between a sponsor organization and a specific hackathon, including their sponsorship level.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `organization_id` | string (FK) | → `organizations.id` |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `tier` | string | Example: `DIAMOND`, `PLATINUM`, `GOLD`, `OTHER` |
| `created_at` | timestamp | Sponsorship date |

**Referenced By:**
- `challenges.sponsorship_id`

**Typical Usage:**
- "Sponsors" tab in `/admin/hackathons/:id`:
  - List sponsors and tiers
- In public hackathon UI:
  - Display logos and sponsorship level
- Sponsor panel:
  - List hackathons sponsored by their organization

---

### 2.14. `challenges`

**Purpose:**  
Define the challenges that a sponsor launches within a specific hackathon.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique challenge identifier |
| `hackathon_id` | string (FK) | → `hackathons.id` |
| `sponsorship_id` | string (FK) | → `sponsorships.id` |
| `title` | string | Challenge title |
| `description` | string | Detailed challenge description |
| `tags` | string | Tag representation (JSON or CSV) categorizing the challenge |
| `created_at` | timestamp | Creation date |
| `updated_at` | timestamp | Last update date |

**Referenced By:**
- `submissions.challenge_id`

**Typical Usage:**
- Hackathon detail:
  - Display list of available challenges
- Sponsor panel:
  - Create/edit/delete challenges associated with their sponsorship in that hackathon
- Submissions:
  - Allow team to choose which challenge they're applying to

---

### 2.15. `sponsor_shortlists`

**Purpose:**  
Stores a sponsor's (or representative's) shortlist (favorites) of submissions from a hackathon.

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique identifier |
| `profile_id` | string (FK) | → `profiles.id` |
| `submission_id` | string (FK) | → `submissions.id` |
| `created_at` | timestamp | Shortlist date |

**Unique Constraint:** `[profile_id, submission_id]`

**Typical Usage:**
- "Shortlist" tab in sponsor panel:
  - Display all submissions marked as favorites by a sponsor
- Allow toggling:
  - "Add / remove from shortlist"
- Serve as base for subsequent processes:
  - Post-event contact
  - Additional prizes
  - Specific reports for sponsors

---

## 3. Relationships Summary

### Profile Relationships

A `profile` can:
- ✅ Participate in many `hackathons` through `hackathon_participations`
- ✅ Be part of several `teams` (one per hackathon per business rule)
- ✅ Evaluate many `submissions` as judge through `scores`
- ✅ Be judge in several hackathons (`hackathon_judges`)
- ✅ Be assigned to evaluate specific submissions (`judge_submission_assignments`)
- ✅ Be member of several `organizations` (`organization_members`)
- ✅ Mark many `submissions` in their shortlist (`sponsor_shortlists`)

### Hackathon Relationships

A `hackathon` groups:
- `teams`, `hackathon_participations`, `submissions`, `criteria`, `scores`, `hackathon_judges`, `sponsorships`, `challenges`

### Sponsorship Relationships

A `sponsorship` unites:
- `organization` + `hackathon`, and serves as base for `challenges`

### Challenge Relationships

`challenges` connect:
- Sponsors ↔︎ hackathons ↔︎ submissions

---

## 4. Complete ERM Diagram

### Eraser.io Format

Ready to paste into Eraser for visual representation:

```
direction right
colorMode pastel
styleMode shadow
typeface clean

profiles [icon: user, color: blue] {
  id string pk
  user_id string        // Clerk user ID (unique at application level)
  name string
  role string           // enum: PARTICIPANT, JUDGE, ORGANIZER, ADMIN, SPONSOR
  created_at timestamp
}

hackathons [icon: calendar, color: blue] {
  id string pk
  name string
  slug string           // unique
  description string
  status string         // enum: DRAFT, REGISTRATION, RUNNING, JUDGING, FINISHED
  starts_at timestamp
  ends_at timestamp
  registration_opens_at timestamp
  registration_closes_at timestamp
  judging_starts_at timestamp
  judging_ends_at timestamp
  created_at timestamp
}

hackathon_participations [icon: user, color: blue] {
  id string pk
  hackathon_id string
  profile_id string
  created_at timestamp
}

teams [icon: users, color: blue] {
  id string pk
  hackathon_id string
  name string
  code string           // unique invitation code
  created_at timestamp
}

team_members [icon: user-plus, color: blue] {
  id string pk
  team_id string
  profile_id string
  created_at timestamp
}

submissions [icon: file-text, color: green] {
  id string pk
  hackathon_id string
  team_id string
  title string
  description string
  repo_url string
  demo_url string
  extra_links string    // text or JSON
  challenge_id string   // optional
  created_at timestamp
}

criteria [icon: list, color: purple] {
  id string pk
  hackathon_id string
  name string
  description string
  weight int            // relative weight (e.g., total sum 100)
  created_at timestamp
}

scores [icon: star, color: purple] {
  id string pk
  submission_id string
  judge_id string       // reference to profiles.id (JUDGE role)
  criterion_id string
  hackathon_id string
  value int
  comment string
  created_at timestamp
  updated_at timestamp
}

hackathon_judges [icon: user-check, color: purple] {
  id string pk
  hackathon_id string
  profile_id string     // profile with JUDGE role
  created_at timestamp
}

judge_submission_assignments [icon: gavel, color: purple] {
  id string pk
  submission_id string
  judge_id string       // reference to profiles.id (JUDGE role)
  created_at timestamp
}

organizations [icon: building, color: orange] {
  id string pk
  name string
  description string
  logo_url string
  industry string
  type string           // enum: SPONSOR, ORGANIZER, OTHER
  created_at timestamp
}

organization_members [icon: user-check, color: orange] {
  id string pk
  organization_id string
  profile_id string
  role string           // enum: OWNER, MANAGER, VIEWER
  created_at timestamp
}

sponsorships [icon: handshake, color: orange] {
  id string pk
  organization_id string
  hackathon_id string
  tier string           // enum: DIAMOND, PLATINUM, GOLD, OTHER
  created_at timestamp
}

challenges [icon: target, color: orange] {
  id string pk
  hackathon_id string
  sponsorship_id string
  title string
  description string
  tags string           // JSON or CSV tags
  created_at timestamp
  updated_at timestamp
}

sponsor_shortlists [icon: star, color: teal] {
  id string pk
  profile_id string
  submission_id string
  created_at timestamp
}

%% MAIN RELATIONSHIPS

hackathon_participations.hackathon_id > hackathons.id
hackathon_participations.profile_id > profiles.id

teams.hackathon_id > hackathons.id
team_members.team_id > teams.id
team_members.profile_id > profiles.id

submissions.hackathon_id > hackathons.id
submissions.team_id > teams.id
submissions.challenge_id > challenges.id

criteria.hackathon_id > hackathons.id

scores.submission_id > submissions.id
scores.judge_id > profiles.id
scores.criterion_id > criteria.id
scores.hackathon_id > hackathons.id

hackathon_judges.hackathon_id > hackathons.id
hackathon_judges.profile_id > profiles.id

judge_submission_assignments.submission_id > submissions.id
judge_submission_assignments.judge_id > profiles.id

organization_members.organization_id > organizations.id
organization_members.profile_id > profiles.id

sponsorships.organization_id > organizations.id
sponsorships.hackathon_id > hackathons.id

challenges.hackathon_id > hackathons.id
challenges.sponsorship_id > sponsorships.id

sponsor_shortlists.profile_id > profiles.id
sponsor_shortlists.submission_id > submissions.id
```

---

<div align="center">

**[⬆ Back to Top](#-database-model-document)**

---

### Entity Summary

| Domain | Entities | Purpose |
|--------|----------|---------|
| **🎮 Core** | 6 entities | Hackathons, teams, submissions, participations |
| **⚖️ Evaluation** | 5 entities | Criteria, scores, judges, assignments |
| **🏢 Sponsors** | 4 entities | Organizations, sponsorships, challenges, shortlists |

**Total:** 15 core entities forming the complete PuntoHack data model

---

*Last Updated: November 2025*  
*Document Version: 1.0*  
*Database Engine: PostgreSQL (Supabase)*

</div>
