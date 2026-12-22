# Gutur Gu

<p align="center">
  <img src="client/src/assets/hero.png" alt="Gutur Gu" width="720">
</p>

**Gutur Gu** is a shared reminder app for couples. Pair two accounts, create time-based reminders, and receive live in-app prompts that start a mutual video call.

## Features

- Secure email and password accounts
- Email verification, password recovery, and session management
- Pairing codes for connecting two partners
- Shared reminders with custom titles and timezones
- Automatic reminder triggers through scheduled cron jobs
- Real-time notifications with Socket.IO
- Mutual accept/decline video calling through WebRTC
- Responsive web interface and Android support through Capacitor
- Docker-based deployment for the web client, API, and Redis

## How It Works

1. Each partner creates and verifies an account.
2. One partner generates a pairing code and the other submits it.
3. The couple creates or manages shared reminders.
4. At the configured local time, both partners receive a reminder popup.
5. Both partners must accept before a peer-to-peer video call begins.

## Tech Stack

| Area | Technology |
-|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Mobile | Android, Capacitor |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Real-time | Socket.IO, WebRTC |
| Scheduling | node-cron |
| Cache and signaling support | Redis |
| Deployment | Docker, Docker Compose, Nginx |

## Project Structure

```text
gutur-gu/
├── client/          # React web app and Capacitor Android project
├── server/          # Express API, authentication, scheduling, and Socket.IO
├── docker-compose.yml
└── .github/workflows/vps-deploy.yml
```

## Getting Started

### Prerequisites

- Node.js 20+
- npm
- MongoDB
- Redis
- An email account or SMTP-compatible mail provider

### Environment Variables

Copy the example environment files:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Configure `server/.env` with your MongoDB, Redis, JWT, and email credentials. The example values are for local development.

`client/.env`:

```dotenv
VITE_BACKEND_URL=http://localhost:5000
VITE_SOCKET_URL=http://localhost:5000
```

The WebRTC client also supports optional TURN credentials:

```dotenv
VITE_TURN_URL=
VITE_TURN_USERNAME=
VITE_TURN_CREDENTIAL=
```

### Run Locally

Start MongoDB and Redis, then start the backend:

```bash
cd server
npm install
npm run dev
```

In another terminal, start the frontend:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173`.

## Run with Docker Compose

Create `server/.env` from `server/.env.example`, then start the stack:

```bash
docker compose up --build
```

- Web app: `http://localhost`
- Backend: `http://localhost:5000`
- Health check: `http://localhost:5000/health`

The compose setup starts Redis automatically and persists it in a Docker volume.

## Available Scripts

### Frontend

```bash
cd client
npm run dev
npm run build
npm run lint
```

### Backend

```bash
cd server
npm run dev
npm start
npm test
```

## API Overview

| Route | Purpose |
|---|---|
| `/api/v1/auth/*` | Registration, login, sessions, email verification, and password recovery |
| `/api/v1/pairing/*` | Create and submit pairing codes |
| `/api/v1/schedule/*` | Create, read, update, and delete couple reminders |
| `/health` | Backend health check |

## Android

The client includes a Capacitor Android project:

```bash
cd client
npm run build
npx cap sync android
npx cap open android
```

Run the app on an HTTPS or localhost context when testing camera and microphone access, and configure your backend URLs in the client environment.

## Deployment

The repository includes a GitHub Actions workflow that builds the frontend and backend, then deploys to a VPS through SSH. Docker Compose can serve the web app and API on the host.

Configure the workflow's VPS secrets and the server environment file before deploying.
