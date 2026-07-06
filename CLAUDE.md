# CLAUDE.md

# Project: Customizable CRM/CMS Business Operating Platform

## Product Vision

This project is a reusable, multi-tenant CRM/CMS business operating platform.

The long-term goal is to create a customizable one-stop-shop system that helps nonprofits, small businesses, and organizations replace scattered tools for contacts, tasks, forms, content, workflows, communication, reporting, files, portals, websites, and AI-assisted operations.

The platform should be highly customizable while remaining simple and polished for non-technical users.

## Current Build Priority

The current priority is the V1 MVP.

Read and follow:

- `docs/INITIAL_MVP.md`

Use the long-term roadmap for architectural awareness only:

- `docs/LONG_TERM_ROADMAP.md`

Do not attempt to build the entire long-term roadmap during the MVP unless explicitly asked.

## Core MVP Principle

Build the platform spine first:

- Authentication
- Organizations/workspaces
- Users and roles
- Contacts
- Custom fields
- Tasks
- Notes
- Activity timeline
- Pipelines/Kanban
- Forms
- Resource library
- Files
- Settings
- Team management
- CSV import/export
- AI assistant layer

Every major feature should be designed to support future expansion.

## AI-First Requirement

AI is a core platform layer, not a standalone add-on.

Every major feature should be built in a way that can eventually connect to AI.

For V1, include the AI foundation described in `docs/INITIAL_MVP.md`, especially:

- Global AI assistant
- AI summaries
- AI writing assistant
- AI form builder helper
- AI pipeline builder helper
- AI task suggestions
- AI usage logging
- AI permissions
- Human approval before AI-created changes

AI should suggest, draft, summarize, and prepare actions. It should not automatically create, update, delete, publish, invite, send, or modify sensitive records without user approval.

AI must respect organization-level data isolation and user permissions.

## Architecture Rules

Use a clean, scalable, multi-tenant architecture.

Every organization-owned table should include:

- `id`
- `organizationId`
- `createdAt`
- `updatedAt`

Never allow cross-organization data access.

Do not rely only on client-side permission checks. Permission checks must happen server-side.

Design for:

- Multi-tenant workspaces
- Role-based permissions
- Custom fields
- Future custom objects
- Future client portals
- Future public websites
- Future automations
- Future mobile app
- Future white-labeling
- Future integrations
- Future billing

## Preferred Stack

Use this stack unless told otherwise:

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- PostgreSQL
- Drizzle ORM or Prisma
- Supabase or Neon
- Clerk or Supabase Auth
- Vercel AI SDK
- AI Elements for AI response rendering
- File storage through Supabase Storage, UploadThing, S3-compatible storage, or Vercel Blob

Prioritize type safety, reusable components, server-side security, and clean folder structure.

## Development Style

Build in clear phases.

Do not make large unrelated changes in one step.

Before major schema or architecture changes, explain the plan.

After completing work, summarize:

- What changed
- Files created or edited
- How to test it
- Any limitations or next steps

## UI / UX Direction

The app should feel:

- Clean
- Modern
- Calm
- Professional
- Easy for non-technical users
- Powerful without feeling overwhelming

Use:

- Sidebar navigation
- Workspace switcher
- Responsive layouts
- Card-based dashboards
- Tables with filters
- Kanban boards
- Clear empty states
- Helpful onboarding prompts
- Accessible components

## Navigation Targets

The app should eventually include:

- Dashboard
- Contacts
- Tasks
- Pipelines
- Forms
- Resources
- Files
- Reports
- AI Assistant
- Team
- Settings

V1 can include placeholders for future modules when helpful.

## Important Constraints

Do not hardcode the app for one business type.

Initial audience is nonprofits and small businesses, but architecture should support many industries later.

Allow customizable terminology where possible, such as:

- Contacts / Clients / Donors / Customers / Patients
- Pipelines / Deals / Cases / Projects
- Tasks / To-Dos / Follow-Ups
- Forms / Applications / Intakes

## Data Safety

Do not put secrets in code.

Use environment variables.

Do not expose private organization data in public routes.

Public form submissions must be carefully validated and scoped.

Deletion should prefer archive/soft-delete where appropriate.

## Documentation

Keep documentation updated when architecture changes.

Important docs:

- `docs/INITIAL_MVP.md`
- `docs/LONG_TERM_ROADMAP.md`
- `README.md`
- `CLAUDE.md`

If a doc becomes outdated, update it instead of ignoring it.
