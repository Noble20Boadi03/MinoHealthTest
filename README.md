# InterviewAuthApp

A small Node.js authentication API using Express, bcrypt, and JSON Web Tokens (JWT).

## Features

- User registration with hashed password storage
- Login with JWT issuance
- Protected profile endpoint using auth middleware
- Environment-based configuration for port and JWT secret

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root with:

```env
PORT=3000
JWT_SECRET=yourSuperSecretKey
```

3. Start the server:

```bash
npm start
```

## API Endpoints

- `POST /register`
  - Body: `{ "username": "user", "password": "pass" }`
- `POST /login`
  - Body: `{ "username": "user", "password": "pass" }`
- `GET /profile`
  - Header: `Authorization: Bearer <token>`

## Notes

- This app uses in-memory storage only and is not suitable for production.
- The `.env` file is ignored via `.gitignore`.

## Dependencies

See `requirements.txt` or `package.json` for the dependency list.
