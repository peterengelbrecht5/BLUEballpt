# Overview

SecureBallot is a secure electronic voting platform built with React, Express.js, and PostgreSQL. The application provides comprehensive voting capabilities including election management, anonymous vote casting with cryptographic hashing, real-time results visualization, and security monitoring. It features role-based access control (admin/voter), Replit OAuth integration, and a responsive mobile-friendly interface.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The frontend uses **React with TypeScript** and **Vite** as the build tool. Key architectural decisions:

- **Routing**: Wouter provides lightweight client-side routing with role-based redirects (admin dashboard vs voter dashboard)
- **State Management**: TanStack Query (React Query) handles server state, caching, and API request management
- **UI Components**: Shadcn/ui component library built on Radix UI primitives with Tailwind CSS styling
- **Form Handling**: React Hook Form with Zod schema validation
- **Path Aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

The frontend is located in `SecureBallot/client/` with the entry point at `client/src/main.tsx`.

## Backend Architecture

The backend is an **Express.js server** with TypeScript, following a layered architecture:

- **API Layer**: RESTful endpoints in `server/routes.ts` organized by feature (auth, elections, voting, dashboard)
- **Storage Layer**: `server/storage.ts` provides a storage abstraction interface for all database operations
- **Database**: Drizzle ORM with PostgreSQL via Neon serverless driver (`@neondatabase/serverless`)
- **Schema**: Shared schema defined in `shared/schema.ts` using Drizzle's PostgreSQL dialect

Server entry point is `SecureBallot/server/index.ts`. Development uses `tsx` for TypeScript execution; production builds with `esbuild`.

## Authentication & Authorization

The application uses **Replit OpenID Connect (OIDC)** authentication:

- **Session Store**: PostgreSQL-backed sessions using `connect-pg-simple` with a `sessions` table
- **Auth Flow**: Passport.js with openid-client Strategy, configured in `server/replit_integrations/auth/`
- **User Management**: Automatic user creation/upsert from OIDC claims, stored in `users` table
- **Role-Based Access**: Users have `admin` or `voter` roles; `isAuthenticated` middleware protects API endpoints
- **Session Settings**: 7-day TTL, HTTP-only secure cookies

## Database Schema

Key tables defined in `shared/schema.ts`:
- `users` - User accounts with role (admin/voter)
- `sessions` - Session storage for auth (required for Replit Auth)
- `elections` - Election records with status (draft/active/closed)
- `candidates` - Candidates linked to elections
- `votes` - Anonymous vote records with cryptographic hashing
- `voterEligibility` - Tracks which users can vote in which elections
- `auditLogs` / `securityEvents` - Security monitoring

Database migrations managed via Drizzle Kit (`db:push` command).

# External Dependencies

## Database
- **PostgreSQL** via Neon serverless (`@neondatabase/serverless`)
- **Drizzle ORM** for type-safe database queries
- Connection requires `DATABASE_URL` environment variable

## Authentication
- **Replit OIDC** - OpenID Connect provider at `https://replit.com/oidc`
- Requires `REPL_ID`, `REPLIT_DOMAINS`, and `SESSION_SECRET` environment variables

## Key NPM Packages
- `openid-client` / `passport` - Authentication
- `express-session` / `connect-pg-simple` - Session management
- `@tanstack/react-query` - Client-side data fetching
- `zod` / `drizzle-zod` - Schema validation
- Radix UI primitives - Accessible UI components
- `tailwindcss` - Utility-first CSS framework