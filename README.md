# Cultini Backend

A minimal, production-ready Express.js backend for user authentication using MongoDB, JWTs and bcrypt password hashing. This repository provides two authentication endpoints: register and login.

## Table of contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Environment variables](#environment-variables)
- [Installation](#installation)
- [Run locally](#run-locally)
- [API Endpoints](#api-endpoints)
	- [Register](#register)
	- [Login](#login)
- [Database](#database)
- [Authentication details](#authentication-details)
- [Docker (Quick Deploy)](#docker-quick-deploy)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## Features

- Simple JWT-based authentication
- Password hashing with `bcryptjs`
- MongoDB persistence using `mongoose`
- Minimal, easy-to-extend code structure

## Prerequisites

- Node.js 18+ (or compatible)
- npm or yarn
- A MongoDB connection (Atlas or local)

## Environment variables

Create a `.env` file in the project root with the following variables:

```
DB_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/cultini?retryWrites=true&w=majority
JWT_SECRET=your_strong_jwt_secret_here
JWT_EXPIRES_IN=7d
PORT=3000
```

Notes:
- `DB_URI` must point to a reachable MongoDB instance.
- `JWT_SECRET` should be a long, unguessable string.
- `JWT_EXPIRES_IN` is optional; defaults to `7d`.

## Installation

Install dependencies:

```bash
npm install
```

## Run locally

Development (auto-reload):

```bash
npm run dev
```

Production:

```bash
npm start
```

The server listens on `PORT` (default `3000`) and mounts the auth routes at `/api/auth`.

## API Endpoints

Base path: `/api/auth`

### Register

- URL: `POST /api/auth/register`
- Body (JSON): `{ "name": "Jane", "email": "jane@example.com", "password": "secret" }`

Successful response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
	"message": "User created successfully"
}
```

Curl example:

```bash
curl -X POST http://localhost:3000/api/auth/register \
	-H "Content-Type: application/json" \
	-d '{"name":"Jane","email":"jane@example.com","password":"secret"}'
```

JS (fetch) example:

```js
fetch('http://localhost:3000/api/auth/register', {
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ name: 'Jane', email: 'jane@example.com', password: 'secret' }),
})
.then(res => res.json())
.then(console.log)
.catch(console.error);
```

Error cases:
- `400` — Email already in use (when the provided email is already registered)
- `500` — Server error

### Login

- URL: `POST /api/auth/login`
- Body (JSON): `{ "email": "jane@example.com", "password": "secret" }`

Successful response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
	"token": "<jwt-token>",
	"user": { "id": "<userId>", "name": "Jane", "email": "jane@example.com" }
}
```

Curl example:

```bash
curl -X POST http://localhost:3000/api/auth/login \
	-H "Content-Type: application/json" \
	-d '{"email":"jane@example.com","password":"secret"}'
```

JS (fetch) example:

```js
fetch('http://localhost:3000/api/auth/login', {
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ email: 'jane@example.com', password: 'secret' }),
})
.then(res => res.json())
.then(data => {
	// store token for authenticated requests
	localStorage.setItem('token', data.token);
	console.log('Logged in user', data.user);
})
.catch(console.error);
```

Error cases:
- `404` — User not found
- `400` — Wrong password
- `500` — Server error

## Database

This project uses MongoDB via Mongoose. If using Atlas, create a free cluster and obtain the connection string, then set `DB_URI` in `.env`.

Example local URI:

```
mongodb://localhost:27017/cultini
```

## Authentication details

- Passwords are hashed with `bcryptjs` before storage.
- JWTs are signed using the `JWT_SECRET` and include the user `_id` in the payload.
- Tokens expire according to `JWT_EXPIRES_IN`.

Protecting routes:

To protect other routes, verify the `Authorization: Bearer <token>` header and validate the token using `jsonwebtoken` with the same `JWT_SECRET`.

## Docker (Quick Deploy)

Below is a minimal example to run the app in Docker (you can create these files in the repo):

`Dockerfile` example:

```
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "index.js"]
```

Example `docker run` (pass the env vars):

```bash
docker build -t cultini-backend .
docker run -e DB_URI="${DB_URI}" -e JWT_SECRET="${JWT_SECRET}" -p 3000:3000 cultini-backend
```

## Testing

There are no automated tests included. To manually test, run the server and use the curl or JS examples above.

## Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repository
2. Create a feature branch
3. Open a pull request

Please keep changes focused and add tests for new behavior.

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.

---

If you want, I can also:

- add a `LICENSE` file (MIT) to the repo
- create a basic `Dockerfile` and `docker-compose.yml`
- export a Postman collection for the auth endpoints

Let me know which of the above you'd like next.
