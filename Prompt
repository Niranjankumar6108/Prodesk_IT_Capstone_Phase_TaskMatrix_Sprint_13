# TaskMatrix — Development Prompts

**Author:** Niranjan Kumar  
**Project:** ProDesk IT — Capstone Phase / Sprint 13

This document records the project-focused prompts used to plan, implement, review, and document TaskMatrix. The prompts are written as reusable development instructions. They do not claim that every suggested future enhancement is already implemented.

---

## 1. Project Understanding and Planning

> Review the TaskMatrix project brief and repository. Identify the problem being solved, target users, main workflows, functional requirements, non-functional requirements, and project scope. Separate features already implemented from proposed future enhancements. Do not invent requirements that are not supported by the project brief or source code.

## 2. Full-Stack Architecture

> Design and explain a maintainable full-stack architecture for TaskMatrix using React with Vite on the frontend and Node.js with Express on the backend. Use MongoDB with Mongoose for persistence. Explain frontend pages, reusable components, API services, authentication middleware, route modules, data models, and the request/response flow.

## 3. Authentication

> Implement secure account registration and login for TaskMatrix. Validate required fields, hash passwords with bcryptjs, issue JWT access tokens, and protect private API routes with authentication middleware. Never store plain-text passwords. Return safe user information without exposing password hashes.

## 4. Project Management

> Implement project CRUD endpoints and frontend screens. Each project must belong to its authenticated owner. Validate project input, return clear error responses, calculate task count and completion percentage, and prevent users from accessing another user's project.

## 5. Task Management

> Implement task creation, listing, updating, and deletion. A task should support title, description, workflow status, priority, due date, project, assignee, and creator. Validate status and priority values, verify project ownership, and keep task operations scoped to the authenticated user's projects.

## 6. Kanban Board

> Build a responsive Kanban board with To do, In progress, Review, and Done columns. Support drag-and-drop status changes, task creation and editing, task deletion, title search, and project/priority filters. Keep the displayed task state synchronized with the backend API and show useful errors.

## 7. Dashboard and Activity Timeline

> Create a dashboard that displays total tasks, in-progress tasks, completed tasks, and overdue tasks. Show project completion progress and recent activity. Record important project and task events and provide a separate activity timeline ordered from newest to oldest.

## 8. Database Design

> Review the Mongoose schemas for User, Project, Task, and Activity. Check required fields, data types, validation, timestamps, and references. Explain the relationships and ensure database queries respect project ownership and authenticated-user boundaries.

## 9. API Review

> Review all Express API routes for consistent HTTP methods, status codes, validation, authentication, ownership checks, and error handling. Verify the health, auth, projects, tasks, dashboard, and activities endpoints. Document request parameters and expected response structures.

## 10. Frontend Quality Review

> Review the React application for component organization, routing, loading states, empty states, error messages, form validation, responsive layout, and API integration. Preserve the existing design direction and avoid replacing working features without a clear reason.

## 11. Testing and Debugging

> Inspect the application and identify reproducible bugs. For each issue, explain the root cause, the exact file to change, the smallest safe correction, and how to verify it locally. Test registration, login, protected routes, project CRUD, task CRUD, Kanban status updates, dashboard metrics, and activity history.

## 12. Documentation

> Create accurate README documentation from the actual repository. Include project overview, implemented features, technology stack, folder structure, data models, API endpoints, environment variables, setup commands, run/build instructions, security notes, and future enhancements. Clearly distinguish implemented functionality from planned work.

## 13. Final Repository Review

> Perform a final review of the TaskMatrix repository before submission. Check that setup instructions match package scripts, environment examples contain placeholders only, secrets are not committed, generated dependencies are excluded, and the documentation matches the code. Do not add unverified claims, fake test results, or unrelated contributor credits.

---

## Project-Specific Working Rules

1. Keep the project name as **TaskMatrix**.
2. Keep the project author as **Niranjan Kumar**.
3. Do not add other contributor names or fabricated credits to project documentation.
4. Inspect existing code before suggesting changes.
5. Preserve working functionality and the existing folder structure.
6. Never place real passwords, database credentials, API keys, or JWT secrets in source control.
7. Clearly label proposed features as future enhancements.
8. Prefer small, verifiable changes and provide commands to test them.
