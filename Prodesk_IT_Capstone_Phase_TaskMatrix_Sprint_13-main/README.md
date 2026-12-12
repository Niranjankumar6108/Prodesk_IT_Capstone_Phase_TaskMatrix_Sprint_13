# TaskMatrix — Project Management Workspace

**Project Owner & Author:** Niranjan Kumar  
**Project:** ProDesk IT — Capstone Phase / Sprint 13  
**Application Type:** Full-stack project and task management web application

## 1. Project Overview

TaskMatrix is a web-based workspace for organizing projects, managing tasks, tracking progress, and reviewing recent activity. It provides a dashboard for project metrics and a Kanban-style task board with four workflow stages: To do, In progress, Review, and Done.

The application includes account registration and login, protected API routes, project and task management, task priorities and due dates, optional task assignment by registered email, and an activity timeline.

## 2. Problem Statement

Project work can become difficult to coordinate when tasks, priorities, due dates, and progress updates are spread across separate tools. TaskMatrix brings these activities into one workspace so users can organize projects, see task status, and monitor progress from a single interface.

## 3. Objectives

- Provide a simple account registration and sign-in experience.
- Allow authenticated users to create, view, update, and delete projects.
- Organize project work as tasks with status, priority, description, due date, and assignee.
- Provide a Kanban board for tracking task workflow.
- Show task totals, completed work, in-progress work, and overdue tasks.
- Record key project and task actions in an activity timeline.
- Support MongoDB persistence and a temporary in-memory demonstration mode when MongoDB is not configured.

## 4. Implemented Features

### Authentication
- User registration with name, email, and password.
- Password hashing with `bcryptjs`.
- JSON Web Token (JWT) authentication.
- Protected application pages and API routes.
- Current-user endpoint.

### Projects
- Create, list, view, update, and delete projects.
- Project ownership is associated with the authenticated user.
- Project cards display task count and completion progress.
- Deleting a project also deletes its associated tasks.

### Tasks and Kanban Board
- Create, list, update, and delete tasks.
- Workflow statuses: `todo`, `inprogress`, `review`, `done`.
- Priorities: `low`, `medium`, `high`, `urgent`.
- Optional description and due date.
- Optional assignee lookup by registered email.
- Drag-and-drop movement between board columns.
- Search by task title and filter by project and priority.

### Dashboard and Activity
- Dashboard metrics for total, in-progress, completed, and overdue tasks.
- Project progress indicators.
- Recent activity preview and full activity timeline.
- Activity entries for project creation and task creation, status changes, and deletion.

## 5. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router |
| UI and styling | Tailwind CSS, custom CSS |
| Icons | Lucide React |
| HTTP client | Axios |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token, bcryptjs |
| Middleware | CORS, dotenv |
| Development | npm workspaces, concurrently, nodemon |

## 6. Repository Structure

```text
Prodesk_IT_Capstone_Phase_TaskMatrix_Sprint_13-main/
├── client/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── services/
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
├── server/
│   ├── .env.example
│   ├── package.json
│   └── src/
│       ├── config/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── utils/
│       └── index.js
├── package.json
├── package-lock.json
├── README.md
└── Prompts.md
```

## 7. Data Model

The MongoDB implementation uses four Mongoose models:

- **User:** name, email, password hash, timestamps.
- **Project:** name, description, owner reference, timestamps.
- **Task:** title, description, status, priority, due date, project reference, assignee reference, creator reference, timestamps.
- **Activity:** actor reference, project reference, action, message, timestamps.

Relationships:
- One user can own multiple projects.
- A project can contain multiple tasks.
- A task belongs to a project and records its creator; it can optionally be assigned to a registered user.
- Activities are associated with a project and the user who performed the action.

## 8. API Overview

All routes are served under `/api`.

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| GET | `/health` | API and database health | No |
| POST | `/auth/register` | Create an account | No |
| POST | `/auth/login` | Sign in | No |
| GET | `/auth/me` | Get current account | Yes |
| GET | `/projects` | List owned projects and progress | Yes |
| POST | `/projects` | Create a project | Yes |
| GET | `/projects/:id` | Get one owned project | Yes |
| PATCH | `/projects/:id` | Update a project | Yes |
| DELETE | `/projects/:id` | Delete a project and its tasks | Yes |
| GET | `/tasks` | List tasks; supports filters | Yes |
| POST | `/tasks` | Create a task | Yes |
| PATCH | `/tasks/:id` | Update a task | Yes |
| DELETE | `/tasks/:id` | Delete a task | Yes |
| GET | `/dashboard` | Dashboard metrics and summaries | Yes |
| GET | `/activities` | Recent activity list | Yes |

Task list query parameters supported by the current API: `status`, `priority`, `projectId`, and `search`.

For protected endpoints, send the token in the request header:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

## 9. Local Setup

### Requirements
- Node.js (18 or later recommended)
- npm
- MongoDB local instance or MongoDB Atlas connection string

### Install dependencies

From the project root:

```bash
npm install
```

### Configure environment

Copy `server/.env.example` to `server/.env` and set the values:

```env
PORT=5000
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@YOUR_CLUSTER/YOUR_DATABASE
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_ORIGIN=http://localhost:5173
```

Do not commit `server/.env` or publish database credentials or JWT secrets.

### Run the application

From the project root:

```bash
npm run dev
```

Frontend: `http://localhost:5173`  
Backend: `http://localhost:5000`  
Health check: `http://localhost:5000/api/health`

### Production build

```bash
npm run build
```

### Start the backend

```bash
npm start
```

The backend can start in demonstration-memory mode if `MONGODB_URI` is not configured or the database connection is unavailable. In-memory data is temporary and is lost when the server restarts. Use MongoDB for persistent data.

## 10. Demo Account

When the server starts, it prepares this demonstration account if it does not already exist:

- Email: `demo@taskmatrix.local`
- Password: `TaskMatrix123!`

Use this account only for local demonstration. Change or disable demo credentials before deploying a public production instance.

## 11. Security and Configuration Notes

- Passwords are hashed before storage.
- JWTs protect project, task, dashboard, and activity routes.
- Project queries are scoped to the authenticated user's owned projects.
- Configure a strong, private `JWT_SECRET` for deployment.
- Configure `CLIENT_ORIGIN` to the exact deployed frontend origin.
- Use HTTPS and secure secret management in production.
- The demonstration fallback is in-memory and is not a substitute for a production database.

## 12. Current Scope and Future Enhancements

The current codebase implements authentication, project and task CRUD, a Kanban workflow, dashboard metrics, and activity history. Potential future improvements include:

- Automated backend and frontend tests.
- Role-based project collaboration and invitations.
- Notifications and reminders for due dates.
- Pagination and richer task filtering.
- File attachments and comments.
- Audit-log retention and export.
- Deployment automation and production monitoring.
- Stronger validation, rate limiting, and security hardening.

These are future enhancements and should not be interpreted as already implemented.

## 13. Author

**Niranjan Kumar**  
Project: TaskMatrix — ProDesk IT Capstone Phase / Sprint 13
