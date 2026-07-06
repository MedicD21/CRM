# Build Request: V1 MVP for a Customizable CRM/CMS Business Platform

## Product Vision

Build the first version of a reusable, web-based CRM/CMS platform designed for nonprofits, small businesses, and organizations.

The long-term goal is to create a customizable “one-stop-shop” business operating system that can replace the need for many separate apps. Eventually, the platform should support CRM, CMS, public websites, client portals, workflows, forms, tasks, files, reporting, automations, integrations, mobile apps, and white-labeling.

For this first version, build a strong MVP foundation that is clean, scalable, and easy to expand.

## Core MVP Goal

Create a multi-tenant web app where different organizations can create their own workspace, invite users, manage contacts/records, track tasks, create simple forms, use Kanban-style pipelines, store notes/files, and customize basic terminology/fields.

The MVP should be flexible enough to support nonprofits and small businesses first, while leaving room for future custom objects, automations, CMS pages, public websites, and mobile apps.

---

# Recommended Stack

Use the following stack unless there is a strong reason not to:

- Next.js with App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- PostgreSQL
- Drizzle ORM or Prisma
- Supabase or Neon for Postgres
- Clerk or Supabase Auth
- Uploadthing, Supabase Storage, or S3-compatible storage for files
- Resend-ready structure for future email
- Stripe-ready structure for future billing, but do not implement billing in V1

Prioritize clean architecture, type safety, reusable components, and future scalability.

---

# V1 Feature Scope

## 1. Authentication

Build user authentication with:

- Sign up
- Login
- Logout
- Protected routes
- Organization/workspace selection
- User profile page

Users should belong to one or more organizations.

---

## 2. Organization / Workspace System

Each company, nonprofit, or organization should have its own workspace.

Create an `organizations` system with:

- Organization name
- Organization type: nonprofit, small_business, other
- Logo placeholder
- Brand color placeholder
- Custom terminology settings
- Created date
- Owner user

Users should be able to create an organization after signup.

Each organization should have isolated data. No user should see another organization's records unless they are a member of that organization.

---

## 3. User Roles and Permissions

Create basic role-based access control.

Initial roles:

- Owner
- Admin
- Manager
- Staff
- Viewer

For V1, permissions can be simple but should be structured for future expansion.

Example permissions:

- Owner: full access
- Admin: manage most organization data
- Manager: create/edit records, tasks, forms, pipelines
- Staff: view/create/edit assigned records and tasks
- Viewer: read-only access

Create database structures that can later support more granular permissions.

---

## 4. Dashboard

Create a workspace dashboard with:

- Total contacts/records
- Open tasks
- Overdue tasks
- Active pipeline items
- Recent activity
- Quick action buttons

Quick actions:

- Add contact
- Add task
- Add pipeline item
- Create form
- Invite user

Use clean card-based UI.

---

## 5. CRM Contacts

Create a CRM contacts module.

Each contact should include:

- First name
- Last name
- Email
- Phone
- Company/organization name
- Type/status
- Tags
- Notes
- Assigned user
- Created date
- Updated date

Contact status examples:

- Lead
- Active
- Inactive
- Donor
- Client
- Prospect
- Archived

Allow users to:

- Create contacts
- View contact profile
- Edit contacts
- Delete/archive contacts
- Search contacts
- Filter by status
- Filter by tag
- Assign contact to a user

Each contact profile should show:

- Contact details
- Notes
- Tasks related to the contact
- Pipeline items related to the contact
- Form submissions related to the contact
- Basic activity timeline

---

## 6. Custom Fields for Contacts

Add basic custom field functionality for contacts.

Organizations should be able to create custom fields for contacts.

Supported V1 field types:

- Text
- Long text
- Number
- Date
- Dropdown
- Checkbox

Each custom field should belong to an organization.

Users should be able to:

- Create custom fields
- Edit custom fields
- Delete/archive custom fields
- Fill custom field values on contact records

Design this in a way that can later expand to custom fields for tasks, pipeline items, forms, CMS pages, and custom objects.

---

## 7. Tasks

Create a task module.

Tasks should include:

- Title
- Description
- Status
- Priority
- Due date
- Assigned user
- Related contact
- Related pipeline item
- Created by
- Created date
- Updated date

Task statuses:

- To Do
- In Progress
- Waiting
- Done
- Archived

Priorities:

- Low
- Medium
- High
- Urgent

Users should be able to:

- Create tasks
- Edit tasks
- Assign tasks
- Mark tasks complete
- Filter by assignee
- Filter by status
- Filter by due date
- View overdue tasks

Include both list view and simple board view if reasonable for V1.

---

## 8. Notes and Activity Timeline

Create a notes system.

Notes can be attached to:

- Contacts
- Tasks
- Pipeline items
- Organizations

Each note should include:

- Body
- Created by
- Created date
- Related entity type
- Related entity ID

Also create an activity timeline structure that logs important actions:

- Contact created
- Contact updated
- Task created
- Task completed
- Pipeline item moved
- Note added
- Form submitted
- User invited

The activity timeline does not need to be complex, but the database should support future audit logging.

---

## 9. Pipelines / Kanban Boards

Create customizable pipelines.

Organizations should be able to create pipelines such as:

- Sales Pipeline
- Donor Pipeline
- Client Onboarding
- Project Pipeline
- Hiring Pipeline

Each pipeline should have customizable stages.

Default pipeline stages:

- New
- Contacted
- In Progress
- Waiting
- Won/Completed
- Lost/Closed

Pipeline items should include:

- Title
- Description
- Related contact
- Value amount placeholder
- Stage
- Assigned user
- Due date
- Created date
- Updated date

Users should be able to:

- Create a pipeline
- Add/edit/delete stages
- Create pipeline items
- Move items between stages using Kanban drag-and-drop if feasible
- View items by pipeline
- Open a pipeline item detail page
- Attach notes and tasks to pipeline items

Prioritize a clean Trello-like board experience.

---

## 10. Forms

Create a basic form builder.

Organizations should be able to create forms for:

- Lead capture
- Client intake
- Donor interest
- Volunteer signup
- General inquiry

V1 form field types:

- Text
- Email
- Phone
- Long text
- Number
- Date
- Dropdown
- Checkbox

Each form should include:

- Form name
- Description
- Fields
- Status: draft or published
- Created date
- Updated date

Users should be able to:

- Create forms
- Add/edit/reorder fields
- Publish/unpublish forms
- View form submissions

Create public form URLs so people outside the organization can submit forms without logging in.

When a form is submitted:

- Save the submission
- Give the organization the option to create a contact from the submission, either automatically or manually in V1
- Log the submission in the activity timeline

---

## 11. Basic CMS / Resource Library

For V1, keep the CMS simple.

Create an internal resource library where organizations can create and manage basic content.

Content/resource types:

- Internal page
- Announcement
- File/resource
- Link

Each item should include:

- Title
- Body/content
- Visibility: internal only or public placeholder
- Status: draft or published
- Created by
- Created date
- Updated date

Do not build a full website builder in V1, but structure the system so public pages, landing pages, and a drag-and-drop website builder can be added later.

---

## 12. Files

Create basic file attachment support.

Files should be attachable to:

- Contacts
- Tasks
- Pipeline items
- Resource library items

Each file should include:

- File name
- File URL
- File type
- File size
- Uploaded by
- Related entity type
- Related entity ID
- Created date

---

## 13. Organization Settings

Create an organization settings area.

Settings should include:

- Organization name
- Organization type
- Logo placeholder
- Brand color placeholder
- Terminology settings

Terminology settings should allow simple label customization, for example:

- Contacts label: Contacts, Clients, Donors, Patients, Customers
- Pipeline label: Pipeline, Deals, Opportunities, Cases, Projects
- Tasks label: Tasks, To-Dos, Follow-Ups
- Forms label: Forms, Applications, Intakes

These terminology settings should affect labels in the UI where reasonable.

---

## 14. Team Management

Create a team management page.

Users with proper permissions should be able to:

- View members
- Invite users by email
- Assign a role
- Remove users
- Change user role

For V1, email invitations can be basic or mocked if email service is not implemented yet. Structure the code so Resend or another email provider can be added later.

---

## 15. Global Search

Create simple global search across:

- Contacts
- Tasks
- Pipeline items
- Resource library items

V1 can use database search. Leave room for Meilisearch, Typesense, or another search service later.

---

## 16. Import / Export

Create a simple CSV import/export system for contacts.

V1 should support:

- Export contacts to CSV
- Import contacts from CSV
- Map basic fields where feasible

This can be simple in V1, but should be structured for future imports of tasks, pipeline items, custom records, and form submissions.

---

# UI / UX Direction

The app should feel modern, polished, and calm.

Design style:

- Clean SaaS dashboard
- Simple sidebar navigation
- Responsive layout
- Mobile-friendly web experience
- Card-based dashboard
- Tables with filters
- Kanban boards
- Drawer or modal forms where appropriate
- Clear empty states
- Helpful onboarding prompts

Suggested navigation:

- Dashboard
- Contacts
- Tasks
- Pipelines
- Forms
- Resources
- Files
- Reports placeholder
- Team
- Settings

Include a workspace switcher if the user belongs to multiple organizations.

---

# Data Model Guidance

Create a scalable multi-tenant data model.

Every major table should include:

- id
- organizationId
- createdAt
- updatedAt

Important tables/entities:

- users
- organizations
- organization_members
- roles
- contacts
- contact_custom_fields
- contact_custom_field_values
- tasks
- notes
- activity_logs
- pipelines
- pipeline_stages
- pipeline_items
- forms
- form_fields
- form_submissions
- resources
- files
- invitations
- tags

Keep the schema clean and expandable.

---

# Security Requirements

V1 must include:

- Route protection
- Organization-level data isolation
- Role checks for sensitive actions
- No cross-organization data leaks
- Server-side permission checks
- Safe handling of public form submissions

Do not rely only on client-side checks.

---

# Future Expansion to Keep in Mind

Do not build all of this now, but structure the app so it can later support:

- Custom objects
- Full CMS website builder
- Client/customer portals
- Automations
- Email and SMS campaigns
- Calendar integrations
- Payments
- Stripe billing
- White-label workspaces
- Custom domains
- Advanced reporting
- AI assistant
- Native mobile app with Expo
- API access
- Webhooks
- Zapier/Make integrations
- Industry templates
- Marketplace/extensions

---

# Development Expectations

Please build this in clean phases.

Start with:

1. Project setup
2. Auth
3. Database schema
4. Organization/workspace system
5. Dashboard shell
6. Contacts module
7. Tasks module
8. Notes/activity timeline
9. Pipelines
10. Forms
11. Resources/files
12. Settings/team
13. Polish and responsive design

Use clear folder structure and reusable components.

Add comments only where helpful.

Prioritize the best long-term architecture over shortcuts.

At the end, provide:

- A summary of what was built
- How to run the project locally
- Environment variables needed
- Database setup instructions
- Known limitations
- Suggested next steps

## Updated V1 MVP Feature Scope

V1 should include:

1. Authentication
2. Organization/workspace system
3. Users, roles, and permissions
4. Dashboard
5. CRM contacts
6. Custom contact fields
7. Tasks
8. Notes and activity timeline
9. Pipelines/Kanban boards
10. Forms and public form submissions
11. Basic resource library/CMS foundation
12. File attachments
13. Team management
14. Organization settings
15. CSV import/export
16. Global search
17. AI assistant layer
18. AI summaries
19. AI writing assistant
20. AI form builder helper
21. AI pipeline builder helper
22. AI usage logging and AI permissions
