<div align="center">

# 🚀 PuntoHack

**Professional Hackathon Management Platform**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org/)
[![Prisma](https://img.shields.io/badge/Prisma-5.0-2D3748)](https://www.prisma.io/)

[Features](#-features) • [Architecture](#-architecture) • [Getting Started](#-getting-started) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📋 Overview

**PuntoHack** is a comprehensive web platform designed to manage hackathons from end to end. Built with modern technologies and a scalable architecture, PuntoHack provides a complete solution for organizing, participating in, and judging hackathon events.

### The Problem

Traditional hackathon management involves juggling multiple tools: spreadsheets for teams, forms for submissions, separate platforms for judging, and manual leaderboard updates. This fragmented approach leads to:

- ❌ Poor participant experience
- ❌ Manual and error-prone judging processes
- ❌ Lack of real-time visibility into rankings
- ❌ Limited sponsor engagement capabilities
- ❌ Difficult data analysis post-event

### The Solution

PuntoHack centralizes the entire hackathon lifecycle into a single, professional platform with:

- ✅ **Real-time leaderboard** updates via Supabase Realtime
- ✅ **Role-based access control** for Participants, Judges, Organizers, and Sponsors
- ✅ **Automated scoring system** with customizable evaluation criteria
- ✅ **Sponsor challenge management** with project shortlisting capabilities
- ✅ **Professional architecture** ready to scale from 50 to 5,000+ participants

---

## ✨ Features

### For Participants (Hackers)

- 👥 **Team Management**: Create teams or join existing ones via invitation codes
- 📤 **Project Submissions**: Submit projects with repo links, demos, and documentation
- 🏆 **Live Leaderboard**: Track your team's ranking in real-time
- 🎯 **Challenge Selection**: Choose from sponsor-defined challenges to tackle

### For Judges

- 📊 **Structured Evaluation**: Score submissions using configurable criteria with weights
- 🔍 **Submission Review**: Access detailed project information and team profiles
- ⚡ **Real-time Impact**: See your scores immediately reflected in the leaderboard
- 📝 **Comment System**: Leave feedback for teams on each criterion

### For Organizers/Admins

- 🎪 **Event Configuration**: Create and manage hackathons with detailed timelines
- ⚙️ **Criteria Management**: Define and weight evaluation criteria
- 👨‍⚖️ **Judge Assignment**: Assign judges to hackathons and specific submissions
- 🤝 **Sponsor Management**: Configure sponsorships with tier levels
- 📈 **Results Dashboard**: View comprehensive leaderboards and analytics

### For Sponsors

- 🎯 **Challenge Creation**: Define technical challenges for participants
- 🔎 **Project Discovery**: Browse submissions related to your challenges
- ⭐ **Talent Shortlisting**: Mark promising projects for follow-up
- 📊 **Custom Leaderboard View**: Filter rankings by your challenges
- 🏢 **Organization Management**: Manage company profile and team members

---

## 🏗️ Architecture

PuntoHack follows a modern, modular monolith architecture designed for maintainability and future scalability.

### Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 15 (App Router) | React Server Components & Client Components |
| **Backend** | Next.js Server Actions | Type-safe server functions |
| **Database** | PostgreSQL (Supabase) | Relational data with Realtime capabilities |
| **ORM** | Prisma | Type-safe database client & migrations |
| **Auth** | Clerk | Authentication & session management |
| **Realtime** | Supabase Realtime | Live leaderboard updates |
| **Validation** | Zod | Runtime type validation |
| **Monitoring** | Sentry | Error tracking & performance monitoring |
| **Language** | TypeScript 5.0 | Type safety across the stack |

### Project Structure

```
puntohack/
├── prisma/
│   ├── schema.prisma          # Database schema (source of truth)
│   ├── migrations/            # Database migrations
│   └── seeds/                 # Seed data for development
│
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── dashboard/         # Participant dashboard
│   │   ├── hackathons/        # Hackathon detail & leaderboard
│   │   ├── admin/             # Organizer panel
│   │   ├── judge/             # Judge evaluation panel
│   │   ├── sponsor/           # Sponsor management panel
│   │   └── api/               # API routes
│   │
│   ├── core/                  # Core infrastructure
│   │   ├── db.ts              # Prisma client
│   │   ├── auth.ts            # Clerk integration
│   │   ├── rbac.ts            # Role-based access control
│   │   ├── realtime.ts        # Supabase Realtime client
│   │   └── errors.ts          # Error handling & Sentry
│   │
│   ├── modules/               # Domain modules
│   │   ├── users/
│   │   ├── hackathons/
│   │   ├── teams/
│   │   ├── submissions/
│   │   ├── judging/
│   │   ├── leaderboard/
│   │   ├── organizations/
│   │   ├── sponsorships/
│   │   └── challenges/
│   │
│   └── lib/                   # Shared utilities
│       ├── ui/                # Reusable UI components
│       └── utils/             # Helper functions
│
└── docs/                      # Comprehensive documentation
    ├── mvp-definition.md      # MVP scope & technical design
    ├── database-definition.md # Complete data model & ERM
    └── flows-definition.md    # Functional flows by role
```

### Design Principles

- **Layered Architecture**: `actions` → `services` → `repositories` for clean separation of concerns
- **Domain-Driven Design**: Each module encapsulates a specific domain area
- **Type Safety**: End-to-end TypeScript with Zod validation at boundaries
- **RBAC**: Centralized permission logic in `core/rbac.ts`
- **Observability**: Structured error handling with Sentry integration
- **Real-time First**: Leveraging Supabase Realtime for live updates

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/pnpm/yarn
- PostgreSQL database (Supabase recommended)
- Clerk account for authentication
- Sentry account for monitoring (optional but recommended)

### Environment Variables

Create a `.env.local` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://..."

# Supabase
NEXT_PUBLIC_SUPABASE_URL="https://xxx.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="eyJxxx..."

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_xxx"
CLERK_SECRET_KEY="sk_test_xxx"

# Sentry (optional)
SENTRY_DSN="https://xxx@xxx.ingest.sentry.io/xxx"
```

### Installation

```bash
# Clone the repository
git clone https://github.com/diego-rm-dev/PuntoHack-MVP.git
cd PuntoHack-MVP

# Install dependencies
npm install

# Set up the database
npx prisma generate
npx prisma db push

# Seed initial data (optional)
npx prisma db seed

# Start the development server
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see the application.

### Development Workflow

```bash
# Run development server with hot reload
npm run dev

# Run database migrations
npx prisma migrate dev

# Generate Prisma client after schema changes
npx prisma generate

# Open Prisma Studio to view data
npx prisma studio

# Build for production
npm run build

# Start production server
npm start
```

---

## 📚 Documentation

Comprehensive documentation is available in the `/docs` folder:

- **[MVP Definition](docs/mvp-definition.md)**: Complete technical design document including scope, architecture, non-functional requirements, and roadmap
- **[Database Definition](docs/database-definition.md)**: Detailed data model with all 15 entities, relationships, and ERM diagram
- **[Flows Definition](docs/flows-definition.md)**: Step-by-step functional flows for all four user roles with decision trees and error handling

### Key Concepts

#### Hackathon States

Hackathons progress through a defined lifecycle:

```
DRAFT → REGISTRATION → RUNNING → JUDGING → FINISHED
```

Each state enables different actions and enforces specific business rules.

#### Scoring System

Judges evaluate submissions based on configurable criteria (e.g., Innovation, Impact, Technical Execution). Each criterion has:
- A weight (relative importance)
- A score range (typically 0-10)
- Optional comments

Final scores are calculated as weighted sums, updated in real-time.

#### Real-time Leaderboard

Using Supabase Realtime's Postgres Changes feature:
1. Judge submits a score
2. `Score` table triggers a change event
3. Connected clients receive notification
4. Leaderboard re-fetches and updates (<1s latency)

---

## 🗄️ Database Schema

PuntoHack uses 15 core entities organized into three domains:

### Core Domain
- `perfiles` (Profiles) - Internal user identity linked to Clerk
- `hackathones` (Hackathons) - Event configuration and state
- `participaciones_hackathon` - Hackathon registrations
- `equipos` (Teams) - Teams with invitation codes
- `miembros_equipo` (Team Members) - Team membership
- `submissions` - Project submissions

### Evaluation Domain
- `criterios` (Criteria) - Evaluation criteria with weights
- `puntuaciones` (Scores) - Judge scores per criterion
- `jueces_hackathon` - Judge assignments to hackathons
- `asignaciones_juez_submission` - Judge assignments to submissions

### Sponsor Domain
- `organizaciones` (Organizations) - Sponsor companies
- `miembros_organizacion` - Organization members
- `patrocinios` (Sponsorships) - Organization-hackathon relationships
- `challenges` - Sponsor-defined challenges
- `shortlists_sponsor` - Sponsor favorites

See [database-definition.md](docs/database-definition.md) for the complete ERM diagram.

---

## 🛣️ Roadmap

### ✅ Phase 0: Setup (Current)
- [x] Project initialization
- [x] Core architecture design
- [x] Documentation

### 🚧 Phase 1: Core Domain (In Progress)
- [ ] Prisma schema implementation
- [ ] Authentication with Clerk
- [ ] Participant flows (teams, submissions)
- [ ] Basic leaderboard
- [ ] Judge evaluation system

### 📋 Phase 2: Realtime & Sponsors
- [ ] Supabase Realtime integration
- [ ] Live leaderboard updates
- [ ] Sponsor flows (challenges, shortlist)
- [ ] Organization management

### 🔒 Phase 3: Hardening
- [ ] Complete RBAC implementation
- [ ] Comprehensive Zod validation
- [ ] Error handling & Sentry integration
- [ ] Database indexing optimization
- [ ] E2E testing

### 🚀 Future Enhancements
- Advanced analytics and reporting
- AI-powered project analysis
- Payment integration for sponsorships
- Monorepo architecture (Turborepo)
- Public REST/GraphQL API
- Mobile applications

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork the repository** and create a feature branch
2. **Follow the architecture**: Respect the layered structure (actions → services → repositories)
3. **Validate inputs**: Use Zod schemas for all external inputs
4. **Type everything**: Maintain strict TypeScript compliance
5. **Test your changes**: Ensure existing functionality isn't broken
6. **Document**: Update relevant docs for significant changes

### Code Style

- Use TypeScript for all new code
- Follow the existing module structure
- Use Server Components by default, Client Components only when needed
- Validate with Zod at system boundaries
- Handle errors gracefully with proper logging

### Commit Convention

```
feat: Add sponsor shortlist functionality
fix: Correct leaderboard calculation bug
docs: Update database schema documentation
refactor: Simplify team creation service
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

- **Diego RM** - *Initial work* - [@diego-rm-dev](https://github.com/diego-rm-dev)

---

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- Database powered by [Supabase](https://supabase.com/)
- Authentication by [Clerk](https://clerk.com/)
- ORM by [Prisma](https://www.prisma.io/)
- Monitoring by [Sentry](https://sentry.io/)

---

<div align="center">

**[⬆ back to top](#-puntohack)**

Made with ❤️ for the hackathon community

</div>