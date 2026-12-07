# Tasky — Tech Stack

## 1. Overview

Tasky will use a separated frontend and backend architecture:

**React + TypeScript Frontend → Axios → Express + TypeScript REST API → MariaDB**

The stack is intentionally simple and focused on the MVP.

## 2. Frontend

- **React** — Frontend library.
- **TypeScript** — Frontend programming language.
- **Create React App** — React project setup.
- **react-router-dom** — Client-side routing.
- **Axios** — HTTP requests to the backend REST API.
- **Bootstrap** — Main UI styling framework.
- **CSS** — Simple custom styling when needed.
- **React Context API (`AuthContext`)** — Authentication state management.
- **localStorage** — Stores the authentication session token in the browser.

## 3. Backend

- **Node.js** — Backend runtime.
- **TypeScript** — Backend programming language.
- **Express** — REST API server.
- **CommonJS** — Backend compiled module format.
- **CORS** — Allows communication between the separately hosted frontend and backend.
- **Multer** — Handles profile image and task attachment uploads.
- **bcrypt** — Password hashing and password verification.
- **Node.js `crypto`** — Generates secure random session tokens.
- **Node.js `path`** — File path handling.
- **Node.js `fs`** — Local file management.

The backend uses a simple modular Express architecture. Code is separated by responsibility into server startup (`server.ts`), application configuration (`app.ts`), database connection (`db.ts`), shared middleware (`middleware/`), and feature-based API routes (`routes/`).

No additional framework, ORM, or separate controllers, services, repositories, or models layers are required for the MVP.

## 4. Database

- **MariaDB** — Main production relational database, hosted on alwaysdata.
- **mysql2** — Connects Express to MariaDB and executes SQL queries directly with `db.query()`.
- **phpMyAdmin** — Database administration during development and on alwaysdata.

No ORM will be used. SQL queries will be written directly.

## 5. Authentication

Tasky will use a custom server-side token/session approach instead of JWT.

- Successful login generates a secure random token using Node.js `crypto`.
- Sessions are stored in MySQL and linked to users.
- React stores the token in `localStorage`.
- Axios sends the token with protected API requests.
- Express validates the token against MySQL and checks that the user account is still `Active`.
- Logout removes the token from the browser and invalidates/deletes the session in MySQL.
- The session remains available after page refresh or browser restart until logout or invalidation.

## 6. File Storage

- Files are stored locally by the backend.
- **Multer** handles uploads.
- **path** and **fs** handle file paths and file deletion.
- MySQL stores file references/paths rather than file contents.
- Task attachments are limited to **10 MB per file**.

Example structure:

```text
backend/
└── uploads/
    ├── attachments/
    └── profile-images/
```

## 7. Notifications

Notifications will use **Axios polling** instead of WebSockets or Socket.io.

The frontend will periodically request notification updates from the backend.

## 8. Development Tools

- **npm** — Package management.
- **Visual Studio Code** — Code editor.
- **Postman** — REST API testing.
- **Git** — Version control.
- **GitHub** — Source-code repository hosting.
- **TypeScript Compiler (`tsc`)** — Compiles TypeScript source code to JavaScript.

The backend will be started with:

```bash
npx tsc
node dist/server.js
```

No `nodemon` will be used.

## 9. Hosting

- **Frontend:** Vercel (Hobby Free).
- **Backend:** alwaysdata Free hosting (Node.js application).
- **Database:** MariaDB on alwaysdata.
- **Uploaded Files:** Local persistent storage on alwaysdata.

The Express backend runs as a Node.js website on alwaysdata.
TypeScript is compiled using `npx tsc`, and the application starts
using `node dist/server.js`.

The frontend uses `REACT_APP_API_URL` to communicate with the backend.
The backend uses `FRONTEND_URL` to restrict CORS to the deployed
frontend origin.

Backend configuration and database credentials are currently provided
through alwaysdata environment variables and read using `process.env`.

For local development, `npm run start:local` loads `backend/.env` using the
built-in Node.js `--env-file` option before the server starts. This option
requires Node.js 20.6.0 or newer. Environment variables already set in the
terminal take precedence.

## 10. Not Used

The MVP will not use:

- Vite
- Vue
- JWT
- Sequelize or another ORM
- Tailwind CSS
- Material UI
- Socket.io / WebSockets
- dotenv
- nodemon
