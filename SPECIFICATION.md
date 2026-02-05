1. Feature Overview

The Kudos System enables employees to publicly recognize and appreciate their colleagues through short messages of praise. Kudos will appear in a shared feed on the company dashboard to promote a culture of recognition and positivity.

This feature will be part of the internal employee web portal.

2. Goals

Encourage peer-to-peer recognition

Increase visibility of positive contributions

Provide a lightweight, engaging social feature on the dashboard

Ensure content remains appropriate through moderation controls

3. Non-Goals

Not a performance review or formal HR evaluation tool

Not a private messaging system

Not tied to compensation, bonuses, or rewards (for now)

4. User Roles
Role	Description
Employee	Any authenticated user of the internal portal
Administrator	Users with elevated permissions to moderate content
5. Functional Requirements
5.1 Give Kudos

User Story
As an employee, I want to give kudos to a colleague so I can publicly appreciate their work or support.

Acceptance Criteria

User can open a “Give Kudos” form from the dashboard

User can:

Select a recipient from a searchable employee list

Enter a short message (max 300 characters)

User submits the form

The kudo is saved and appears in the public kudos feed (if visible)

5.2 View Kudos Feed

User Story
As an employee, I want to see recent kudos on the dashboard so I can celebrate my colleagues.

Acceptance Criteria

A “Kudos Feed” section is displayed on the main dashboard

Feed shows most recent visible kudos first

Each feed item displays:

Sender name

Recipient name

Message

Date/time sent

Only kudos marked as visible are shown

5.3 Basic Validation

User Story
As the system, I want to validate kudos submissions so that data is clean and usable.

Acceptance Criteria

Message is required

Message cannot exceed 300 characters

Sender cannot send kudos to themselves

Both sender and recipient must be active employees

5.4 Moderation of Kudos (NEW – Added Requirement)

User Story
As an administrator, I want to hide or delete inappropriate kudos messages so that the platform remains respectful and professional.

Acceptance Criteria

Admins can view a moderation list of all kudos

Admins can:

Mark a kudo as hidden (removed from public feed but still stored)

Permanently delete a kudo

Hidden kudos:

Do not appear in the public feed

Remain visible in the admin moderation view

All moderation actions are logged with:

Admin user

Action taken (hidden/deleted)

Timestamp

6. Non-Functional Requirements
Category	Requirement
Performance	Feed should load in under 2 seconds with up to 10,000 kudos
Security	Only authenticated users can give or view kudos
Authorization	Only admins can moderate kudos
Usability	Giving kudos should take under 10 seconds for a typical user
Auditability	Moderation actions must be logged
7. Technical Design
7.1 Architecture Overview

Frontend: Existing internal web app (React or similar)

Backend: REST API (Node.js / .NET / Java — aligned with existing stack)

Database: Relational (PostgreSQL or similar)

7.2 Database Schema
Table: users (existing)
Field	Type	Notes
id	UUID / INT	Primary key
name	VARCHAR	Display name
email	VARCHAR	Work email
role	ENUM('employee','admin')	Authorization
is_active	BOOLEAN	Employment status
Table: kudos
Field	Type	Notes
id	UUID / INT	Primary key
sender_id	FK → users(id)	User giving kudos
recipient_id	FK → users(id)	User receiving kudos
message	VARCHAR(300)	Appreciation message
created_at	TIMESTAMP	When kudos was submitted
is_visible	BOOLEAN (default: TRUE)	Controls whether kudos appears in public feed (added for moderation)
Table: kudos_moderation_logs
Field	Type	Notes
id	UUID / INT	Primary key
kudos_id	FK → kudos(id)	Moderated kudos
admin_id	FK → users(id)	Admin who took action
action	ENUM('hidden','deleted')	Moderation action
action_at	TIMESTAMP	When action occurred
7.3 API Endpoints
POST /api/kudos

Create a new kudos

Request Body

{
  "recipientId": "uuid",
  "message": "Thanks for helping with the deployment!"
}

GET /api/kudos/feed

Get recent visible kudos

Query Params

limit (default 20)

Returns only records where is_visible = true

GET /api/admin/kudos

Admin-only: list all kudos (including hidden)

PATCH /api/admin/kudos/{id}/hide

Admin-only: mark kudos as hidden (is_visible = false)

DELETE /api/admin/kudos/{id}

Admin-only: permanently delete kudos and log action

7.4 Permissions Matrix
Action	Employee	Admin
Give kudos	✅	✅
View public feed	✅	✅
View hidden kudos	❌	✅
Hide kudos	❌	✅
Delete kudos	❌	✅
8. UI Components

Give Kudos Modal

User search dropdown

Message textarea

Submit button

Kudos Feed Widget

Scrollable list

Shows latest visible kudos

Admin Moderation Panel

Table of all kudos

Filters (visible/hidden)

Actions: Hide / Delete

9. Approval

✅ Requirements reviewed and updated to include moderation
✅ Database schema updated with is_visible field
✅ Admin moderation workflow defined

Specification Approved — Ready for AI Implementation Phase