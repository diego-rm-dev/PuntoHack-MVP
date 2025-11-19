<div align="center">

# 🔄 Functional Flows Document
## PuntoHack MVP Pro

**Version:** 1.0  
**Last Updated:** November 2025  
**Flow Type:** Detailed User Journeys with Decision Trees

[Introduction](#1-introduction) • [Participant](#2-participant-flow) • [Judge](#3-judge-flow) • [Organizer](#4-organizer-flow) • [Sponsor](#5-sponsor-flow)

</div>

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Participant Flow](#2-participant-flow)
3. [Judge Flow](#3-judge-flow)
4. [Organizer / Admin Flow](#4-organizer--admin-flow)
5. [Sponsor / Company Flow](#5-sponsor--company-flow)
6. [Cross-cutting Concerns](#6-cross-cutting-concerns)

---

## 1. Introduction

This document describes, in narrative and detailed form, the **functional flows** of the main actors in the PuntoHack MVP Pro system:

- 🎮 **Participant (Hacker)**
- ⚖️ **Judge**
- 👔 **Organizer / Admin**
- 🏢 **Sponsor / Company**

### Alignment

Each flow is aligned with:

- **Domain model:** Hackathon, Team, Submission, Criterion, Score, Organization, Sponsorship, Challenge, etc.
- **Technical architecture:** Next.js (App Router, RSC-first), Prisma + PostgreSQL (Supabase), Clerk, Supabase Realtime, Zod, RBAC, and Sentry
- **Visual flow diagrams** previously defined

### Purpose

This document serves as:

- ✅ Functional guide for UI/UX design
- ✅ Clear reference for backend and frontend
- ✅ Base for QA / E2E testing

---

## 2. Participant Flow

### 2.1 Authentication and Profile Loading

**Flow Start:** User accesses the application and initiates "Participant start" flow

1. **System evaluates:** Is authenticated?
   - **NO:**
     - Redirect to login screen (Clerk)
     - User enters credentials (email/password, social login, etc.)
     - On error (invalid credentials, blocked account, etc.):
       - Show error message
       - Allow retry
   - **YES:**
     - Continue with internal data loading

2. **Once Clerk confirms session, backend attempts to load/create an internal `Profile`** associated with Clerk's `userId`:
   - If `Profile` doesn't exist:
     - Create with default role `PARTICIPANT`
   - If DB error occurs:
     - Notify profile error
     - Prevent continuation

3. **After obtaining valid `Profile`, system asks user to complete profile** (if key data missing):
   - **Typical fields:** Name, tech stack, preferred role (frontend, backend, data, etc.)
   - **Validation:** Performed with Zod
   - **Persistence:** Data persisted with Prisma
   - **Errors:**
     - Validation errors shown to user
     - DB errors logged and returned as generic message

4. **When profile is correct:**
   - Participant redirected to **dashboard** (`/dashboard`)

---

### 2.2 Dashboard and Hackathon Exploration

1. In `/dashboard`, query database for list of **available hackathons**:
   - Hackathons in `REGISTRATION`, `RUNNING` state, or those already participating in

2. If error loading hackathons:
   - Show error message
   - Allow operation retry

3. In UI, display a **hackathon list** with key information:
   - Name, brief description
   - Key dates
   - Current state (registration, running, judging, finished)
   - Possible highlighted sponsor tags, challenges, etc.

4. User can:
   - Not select any hackathon (screen idle, awaits interaction)
   - Select specific hackathon to view detail

---

### 2.3 Hackathon Detail and State Validation

1. On selecting hackathon, user goes to `/hackathons/:id`

2. Backend loads:
   - Hackathon data (name, description, dates, state)
   - Basic info of associated sponsors (logos, names)
   - Relevant challenges associated with sponsors

3. If loading error:
   - Show message
   - Can return to hackathon list

4. Once data loaded, view renders with:
   - Game rules, dates, state
   - Sponsors and their tiers
   - Challenges available to participants

5. System evaluates if **state allows active participation**:
   - If state is, for example, `DRAFT`, `FINISHED`, or registration window closed:
     - User cannot register or create teams
     - Presented with option to go directly to **read-only leaderboard**
   - If state is `REGISTRATION` or `RUNNING`:
     - Registration and team management actions enabled

---

### 2.4 Participant Registration in Hackathon

1. System verifies if user's `Profile` already has participation relationship with that hackathon:
   - **NOT registered:**
     - Execute "Register participant in hackathon" action
     - Creates relationship in DB (e.g., `HackathonParticipant` or similar)
     - On error (constraint, DB issues):
       - Show error message
       - Allow retry
   - **IS registered:**
     - Continue to next stage

---

### 2.5 Team Management

1. Once registered in hackathon, system checks if participant **already belongs to a team** in that hackathon:
   - Resolved by DB with something like `TeamMember` + `Team.hackathonId`

2. If user **has no team:**
   - Shows decision: **create team or join existing one**
   
   **Create Team:**
   - User sees form defining team name and description
   - Data validated with Zod (e.g., minimum character name)
   - If valid:
     - Create `Team` and `TeamMember` with user as member
   - On DB error:
     - Show message
     - Allow retry
   
   **Join Team:**
   - User enters team **invitation code**
   - Validates: team exists, belongs to same hackathon, hackathon state allows joining, member limit not exceeded
   - If valid:
     - Create `TeamMember`
   - If fails (invalid code, full team, etc.):
     - Show error
     - Invite to retry

3. If user **already has team:**
   - Directly redirected to team page `/teams/:id`

4. On team page, participant can:
   - View team information and member list
   - Copy invitation code to share with other participants

---

### 2.6 Time Windows and State for Submissions

1. From team page, system reviews **hackathon state**:
   - If hackathon **not in RUNNING**, participant can only view their submission (if exists) in **read-only** mode
   - If hackathon is in `RUNNING`, submission creation/editing flow enabled

2. System also verifies if team **already has submission** associated with that hackathon:
   - If no submission:
     - Show option to create new submission
   - If submission exists:
     - Allow editing existing submission (if MVP design allows) while submission window open

---

### 2.7 Submission Creation and Editing

1. When creating or editing submission, participant accesses form with:
   - Project title
   - Short or extended description
   - Repository URL (GitHub, GitLab, etc.)
   - Demo URL (if applicable)
   - Additional links (documentation, video, etc.)
   - **Challenge** selection (optional or required, per hackathon configuration)

2. Submitted data validated with Zod:
   - URL format
   - Minimum title/description length
   - User belongs to team owning submission

3. Once data validation passed, system checks if submission is **within allowed window**:
   - Compare current date/time with hackathon configuration (e.g., `hackathon.endsAt` or specific submission window)
   - If deadline expired:
     - Show "Submission deadline expired" message
     - Redirect user to team or hackathon view

4. If deadline valid:
   - If team **has no previous submission**, create new `Submission` in database
   - If team **already had submission**, update existing one (per MVP design)
   - Any DB error communicated to user and allows retry

5. After creating or updating submission, user redirected to `/submission/:id`, where:
   - Data reloaded from DB
   - Show project detail, associated challenge, and team information

---

### 2.8 Leaderboard and Realtime

1. From hackathon detail, submission, or team, participant can access **leaderboard**: `/hackathons/:id/leaderboard`

2. On entry:
   - System queries current leaderboard state for that hackathon (optimized query, possibly aggregating Scores per submission)
   - On error:
     - Show message
     - Stop flow

3. Leaderboard displays:
   - Team or submission ranking
   - Aggregated total scores (per criteria)
   - Project and team information

4. In client (browser), **Supabase Realtime client** initialized:
   - Subscribe to changes in `Score` table filtering by `hackathonId`
   - Each time relevant change detected (insert/update/delete):
     - Trigger leaderboard re-fetch via API endpoint or server action
     - UI replaces current data with new, showing position changes nearly real-time

5. User can remain on this screen observing ranking until event ends or decides to exit

---

## 3. Judge Flow

### 3.1 Authentication and Role

**Flow Start:** Judge accesses application and "Judge start" flow triggered

1. **Verify if authenticated via Clerk:**
   - **NO:**
     - Redirect to login screen
     - User enters credentials
     - Login errors shown and allow retry
   - **YES:**
     - Continue with `Profile` loading

2. **Backend loads `Profile` from database:**
   - If load fails:
     - Show error
     - Flow ends
   - If loads correctly, verify **role**:
     - Must be `JUDGE` (or other role including judge capabilities per RBAC)
     - If role not valid:
       - Show "no judge permissions" error
       - Flow ends for judge actor

---

### 3.2 Hackathon Selection for Evaluation

1. **Judge with valid role sent to `/judge`** (judge panel)

2. System queries **hackathons where judge has assignment**:
   - May come from intermediate table (e.g., `HackathonJudge`) or defined policies
   - If DB error:
     - Notify and stop flow

3. Judge sees list of hackathons where they have evaluation role

4. **Behavior:**
   - If none selected, remains on screen
   - If selects hackathon, assigned submissions loading activated

---

### 3.3 Assigned Submissions Loading

1. **On selecting hackathon, system:**
   - Queries DB which `Submission` are **assigned to that judge**:
     - Can be "all hackathon submissions" or subset defined by `JudgeAssignment`
   - If error:
     - Show and offer to go back or reload

2. Display **list of submissions to evaluate** with minimal info:
   - Project title
   - Team
   - Associated challenge
   - Evaluation state (pending, partial, completed)

3. Judge can:
   - Not select any, remaining in list
   - Select specific submission to evaluate it

---

### 3.4 Submission Detail to Evaluate

1. **On selecting submission, judge taken to `/judge/submissions/:id`**

2. Backend loads:
   - `Submission` (title, description, URLs)
   - Associated `Team` and its members
   - Hackathon it belongs to
   - List of **evaluation criteria** defined for that hackathon
   - Challenge associated with submission, if any

3. If error loading detail:
   - Show message
   - Return to assigned submissions list

4. In UI, judge sees:
   - All project context
   - Criteria list (e.g., Innovation, Impact, Technical Execution), possibly with weights

---

### 3.5 Entering Scores

1. **Judge initiates evaluation cycle on criteria:**
   - For each criterion defines value (e.g., 0-10 integer) and optionally additional comments

2. Entered data validated with Zod:
   - Allowed value range
   - Submission, criterion, judge IDs

3. If format or validation error:
   - Return friendly messages in form
   - Judge can correct and resubmit

---

### 3.6 Hackathon State and Permission Verification

1. **Before persisting scores, backend verifies hackathon is in `JUDGING` state:**
   - If hackathon already passed to `FINISHED` or not in evaluation window:
     - Show "Evaluation window closed" message
     - Return judge to submissions list or block new changes

2. Also check judge has **permission to score that submission:**
   - Per business rules: judge must be assigned to that hackathon and, if explicitly modeled, to that submission
   - If no permissions:
     - Show "Judge not assigned to this submission" message
     - Withdraw from save flow

---

### 3.7 Score Persistence and Leaderboard Effect

1. **If data format correct, hackathon in evaluation state, and judge has permissions:**
   - Execute **upsert** operation on `Score` table:
     - If previous scores exist from this judge on this submission and criterion, update
     - If not exist, create new rows
   - Any DB error logged as save score error and failure message shown, allowing retry

2. **If save successful:**
   - Show "Scores saved successfully" confirmation
   - Trigger cache invalidation or backend leaderboard recalculation
   - Via Supabase Realtime (Postgres changes on `Score`), connected leaderboard views receive update events and reload data

3. Judge sees option to:
   - Return to submissions list
   - Finish evaluation session

---

## 4. Organizer / Admin Flow

### 4.1 Authentication and Role

**Flow Start:** User enters "Organizer start" flow

1. **Verify authentication via Clerk:**
   - If not logged in, send to login
   - On login error, notify and can retry

2. **Backend loads `Profile`:**
   - If fails, show error and end flow

3. **Review role:**
   - Must be `ORGANIZER` or `ADMIN`
   - If doesn't meet, user sees "No organizer permissions" message and access to /admin area blocked

---

### 4.2 Admin Panel and Hackathon Listing

1. **Valid organizer taken to `/admin`**

2. System queries list of **existing hackathons**:
   - Can be filtered by permissions or context (e.g., only hackathons they administer)
   - If DB error, show and flow stops

3. UI displays list with:
   - Hackathon name
   - State (DRAFT, REGISTRATION, RUNNING, JUDGING, FINISHED)
   - Key dates

4. Organizer can:
   - Create new hackathon
   - Select existing one to manage it

---

### 4.3 Hackathon Creation

1. **If organizer selects "Create new", goes to `/admin/hackathons/create`**

2. Show hackathon creation form:
   - Name, slug
   - Description
   - Event start/end dates
   - Registration opening/closing dates
   - Evaluation start/end dates

3. Form data validated with Zod:
   - Slug format
   - Date consistency (e.g., registration opens before closes, event starts after registration closes, etc.)

4. If validation errors:
   - Show in form

5. If data valid:
   - Create `Hackathon` record in DB with initial `DRAFT` state
   - If DB error, show message and allow retry

6. After successful creation, organizer returns to hackathon list or directly to new hackathon detail per UX design

---

### 4.4 Managing Existing Hackathon

1. **If organizer chooses existing hackathon from list:**
   - System navigates to `/admin/hackathons/:id`

2. Backend loads:
   - Hackathon data
   - Teams
   - Submissions
   - Criteria
   - Associated sponsors and sponsorships

3. On load error, show message and return to main list

4. Interface presents main **tabs**:
   - Configuration
   - Criteria
   - Judges
   - Sponsors
   - Results

---

### 4.5 Configuration Tab

1. **In "Configuration", organizer can:**
   - Edit description and dates (depending on hackathon state)
   - View and change **hackathon state**

2. **State change:**
   - Present option to change to valid states: `DRAFT`, `REGISTRATION`, `RUNNING`, `JUDGING`, `FINISHED`
   - Apply transition validation logic:
     - E.g., can't go from `DRAFT` directly to `JUDGING`
     - Dates must be coherent with new state (not put `RUNNING` after end date, etc.)
   - If transition invalid:
     - Show transition error message
   - If transition valid:
     - Update hackathon state in DB

---

### 4.6 Criteria Tab

1. **Organizer can manage hackathon's evaluation criteria**

2. System loads existing criteria list:
   - On DB error, show error and return to tab selector

3. UI shows each criterion with:
   - Name
   - Description
   - Weight (e.g., integer that can sum 100 with others)

4. **Possible actions:**
   - Add new criterion
   - Edit existing criterion
   - Delete criterion (if doesn't break integrity or per system rules)

5. **On add or edit:**
   - Show form with name, weight, and description
   - Zod validates data
   - On save, update or create record in DB
   - If validation or DB error, notify

6. **On delete:**
   - Request confirmation
   - If confirmed, delete criterion as long as doesn't violate integrity rules
   - If error, show message

---

### 4.7 Judges Tab

1. **"Judges" tab allows:**
   - View list of users with `JUDGE` role
   - Assign judges to hackathon
   - (Optionally) Assign judges to specific submissions

2. System loads available judges list:
   - If error, show message and return to tabs menu

3. Organizer can:
   - Assign one or several judges to this hackathon (e.g., creating `HackathonJudge` records)
   - Load hackathon submissions list to assign them specific judges

4. **For submission assignment:**
   - Load submissions
   - Show UI listing submissions and allowing judge assignment
   - Any assignment error shown as assignment error

---

### 4.8 Sponsors Tab

1. **In this tab, organizer works with sponsor-type organizations**

2. System queries list of organizations marked as sponsor:
   - If error, inform and return to tab selector

3. Organizer can:
   - View available sponsors
   - Configure or edit Sponsorship relationships for hackathon:
     - E.g., assign sponsor as Gold, Silver, Partner, etc.

4. Show Sponsorship form:
   - Organization, tier (category), notes, etc.

5. Zod validates this data

6. Result saved in DB:
   - If error, show notification

---

### 4.9 Results Tab

1. **In "Results" tab, organizer:**
   - Queries current hackathon leaderboard
   - Sees team/submission ranking and their aggregated scores

2. System performs specialized query to build leaderboard:
   - Aggregating scores per submission and applying criteria weights
   - On error, show message and return to tab selection

3. Organizer can:
   - View leaderboard on screen
   - Optionally, select export options:
     - E.g., export to CSV or JSON
   - In MVP, advanced export can be marked "out of scope" and shown as not yet implemented option

---

## 5. Sponsor / Company Flow

### 5.1 Authentication and Sponsor Role

**Flow Start:** Sponsor initiates flow by entering as user to platform

1. **Verify authentication:**
   - If not logged in, asked to login with Clerk
   - Login errors shown and allow retry

2. **Load their `Profile` from DB:**
   - If fails, show error and end flow for this role

3. **Verify role:**
   - Must have role or link identifying them as **SPONSOR** (per rules defined in RBAC)
   - If doesn't meet, show message and block access to sponsor sections

4. **Once role validated, query list of organizations they're member of (OrganizationMember):**
   - If none, indicate sponsor has no associated organization and normally won't be allowed to advance (case to resolve administratively)
   - If has one or more organizations, must select which to manage

---

### 5.2 Sponsor Home and Overview

1. **On selecting organization, sponsor enters `/sponsor`**

2. Here sees overview:
   - Organization data: name, logo, description, industry
   - Summary list of hackathons where organization is sponsor (Sponsorship)

3. From this overview, sponsor can navigate to:
   - Sponsored hackathons section
   - Eventually, forms to edit certain organization data (if allowed)

---

### 5.3 Sponsored Hackathons

1. **In `/sponsor/hackathons`, system:**
   - Loads all hackathons where organization has Sponsorship
   - Shows errors if can't access DB or failure occurs

2. UI displays:
   - Hackathon name
   - Sponsorship tier (Gold, Silver, etc.)
   - Hackathon state

3. Sponsor selects one to view their detail as sponsor

---

### 5.4 Hackathon Detail as Sponsor

1. **On selecting hackathon, sponsor sent to `/sponsor/hackathons/:id`**

2. Backend loads:
   - Hackathon data
   - Specific `Sponsorship` relationship info (tier, agreements)
   - Challenges associated with that organization within that hackathon

3. On error, show message and return to listing

4. Interface presents several tabs:
   - Overview
   - Challenges
   - Submissions
   - Shortlist
   - Leaderboard

---

### 5.5 Overview Tab

1. **Overview tab displays:**
   - Hackathon summary
   - Sponsor tier
   - Possible basic participation metrics associated with their challenges (in future iterations)

2. Primarily informative view, without critical actions

---

### 5.6 Challenges Tab

1. **This tab allows sponsor to manage their challenges in hackathon:**
   - Create new challenges
   - Edit existing challenges
   - Delete challenges that no longer apply (under business rules)

2. System loads organization's challenge list for that hackathon:
   - If error, warn and return to tab selector

3. Each challenge contains:
   - Title
   - Description
   - Tags (tech areas, industries)
   - Optional info about prizes or preferred criteria

4. **Actions:**
   - **Add challenge:**
     - Show form with above fields
     - Validate data with Zod
     - Save in DB
   - **Edit challenge:**
     - Load current data in form
     - After validation, update record
   - **Delete challenge:**
     - Require confirmation
     - If confirmed, attempt to delete (per rules: if no associated submissions or as defined)
   - Validation or DB errors shown as clear messages

---

### 5.7 Submissions Tab

1. **In this tab, sponsor visualizes hackathon submissions**, focusing on those declaring work on their challenges

2. Backend:
   - Loads hackathon submissions list
   - Includes info about which challenge (and therefore which sponsor) each submission selected

3. UI:
   - Allows filtering by organization's challenge
   - Shows basic detail of each relevant submission

4. Sponsor can open submission detail view:
   - View title, description, links, team, etc.
   - Gives context for later shortlisting or follow-up decisions

---

### 5.8 Shortlist Tab

1. **Sponsor can mark submissions as favorites / shortlist for:**
   - Follow them more closely during event
   - Use as base for post-contacts, possible extra prizes, etc.

2. System:
   - Loads `SponsorShortlist` list associated with sponsor and hackathon
   - If error, shows and doesn't load list

3. UI displays:
   - Which submissions already marked
   - "Add/remove from shortlist" buttons

4. On toggling state:
   - Create or delete record in DB
   - If error, notify and revert change in UI

---

### 5.9 Leaderboard Tab (Sponsor View)

1. **In this tab, sponsor sees hackathon leaderboard:**
   - Global ranking, same as participant/organizer

2. Additionally, can filter or highlight:
   - Submissions participating in their challenges

3. System:
   - Loads current positions from same leaderboard logic used in other views
   - On error, show message and return to tab selector

4. Sponsor doesn't modify leaderboard (read-only), but:
   - Can use this info to make decisions about additional prizes, networking, etc.

---

## 6. Cross-cutting Concerns

### 6.1 RBAC

The four flows rely on **role-based access control** system:

| Role | Actions |
|------|---------|
| **Participant** | Actions on teams and submissions of their team |
| **Judge** | Read assigned submissions and create/edit Scores |
| **Organizer/Admin** | Manage hackathons, criteria, judges, sponsors, and results |
| **Sponsor** | Manage challenges and read data from sponsored hackathons |

---

### 6.2 Validation with Zod

All relevant forms (create hackathon, criterion, team, submission, challenge, sponsorship, etc.) go through Zod schemas in backend.

This guarantees:
- ✅ Correct types
- ✅ Basic business rules
- ✅ Consistency between front and back

---

### 6.3 Observability and Errors

**Critical errors reported to Sentry with context:**
- `hackathon_id`, `user_id`, `role`, etc.

**UI always tries to:**
- ✅ Show friendly messages
- ✅ Allow retries when makes sense
- ✅ Avoid exposing internal infrastructure details

---

### 6.4 Realtime

**Supabase Realtime use clearly integrated in:**
- Leaderboard update when Scores modified

**Any change in `Score` table for a hackathon triggers:**
- ✅ Notifications to subscribed clients
- ✅ Leaderboard re-fetch in UI

---

<div align="center">

**[⬆ Back to Top](#-functional-flows-document)**

---

### Flow Summary

| Actor | Key Flows | Decision Points |
|-------|-----------|-----------------|
| **🎮 Participant** | Auth → Register → Team → Submit → Leaderboard | 7 decision points, 8 validations |
| **⚖️ Judge** | Auth → Select Hackathon → Score → Save | 4 decision points, 5 validations |
| **👔 Organizer** | Auth → Create/Manage → Configure → Results | 9 decision points, 12 validations |
| **🏢 Sponsor** | Auth → Hackathon → Challenges → Shortlist → Leaderboard | 6 decision points, 8 validations |

**Total:** 26 decision points, 33 validation rules across all flows

---

*Last Updated: November 2025*  
*Document Version: 1.0*  
*Flow Coverage: Complete MVP Pro*

</div>
