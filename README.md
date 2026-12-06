# KodeoTask

Collaborative task manager. This repository is the Angular client; the server is a plain Java TCP/UDP server with MySQL ([KodeoTaskBackend](https://github.com/raymondragonn/KodeoTaskBackend)).

**Category:** Academic · University course project
**Status:** Prototype
**Stack:** Angular 19 · TypeScript · SCSS · ngx-toastr · STOMP / SockJS

## Features

- Sign up and log in (`/register`, `/login`) with a Bearer token stored on the client
- Task board (`/tasks`): create, edit, delete and filter tasks by status (pending, in progress, completed)
- Tasks with description, category/list, due date and several assigned users
- User list to pick assignees
- Toast notifications; real-time updates through a STOMP over SockJS client (`/ws`), since browsers cannot use the server's UDP notifications directly

## Getting started

Prerequisites: Node.js 18+ and the Angular CLI 19. Start the back end first (TCP on port 8081, UDP on 8082 by default).

```bash
npm install
npm start        # ng serve, http://localhost:4200
npm run build
npm test
```

The API address and ports are set in `src/environments/environment.ts` (`apiUrl`, `serverHost`, `tcpPort`, `udpPort`).

## API used

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Log in |
| GET | `/api/users` | List users |
| GET | `/api/tasks` | List the user's tasks |
| GET | `/api/tasks/{id}` | Get a task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

Task routes require `Authorization: Bearer <token>`.

## Project structure

```
src/app/components/   login, register, tasks
src/app/services/     auth, task, user and notification services
src/app/models/       Task and User models
src/environments/     API URL and ports
```
