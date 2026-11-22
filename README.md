# CareSync Health

AI-assisted patient intake and appointment scheduling system. Includes a web intake portal, conversational chat triage, and inbound/outbound phone handling via voice AI.

## Tech Stack

- Frontend: React 19, Vite, Tailwind CSS
- Backend: Node.js, Express 5
- AI: Groq API
- Voice: Vapi
- Database: Neon Serverless PostgreSQL (with local fallback)
- Email: SendGrid

## Project Structure

```text
client/       React frontend application
server/       Express API, routes, and data store
Dockerfile    Multi-stage container build for production
Procfile      Process file for PaaS deployments
```

## Local Setup

### 1. Backend

```bash
cd server
cp .env.example .env
npm install
npm run dev
```

The server runs on port 3001 by default.

### 2. Frontend

```bash
cd client
npm install
npm run dev
```

The client runs on http://localhost:5173 and proxies `/api` requests to port 3001.

## Configuration

Set the following variables in `server/.env`:

- `PORT`: Port for the API server (defaults to 3001 locally, 8080 in containers)
- `GROQ_API_KEY`: API key from Groq Console
- `GROQ_MODEL`: Model name (e.g. openai/gpt-oss-120b)
- `VAPI_API_KEY`, `VAPI_ASSISTANT_ID`, `VAPI_PHONE_NUMBER_ID`: Vapi telephony keys
- `VAPI_WEBHOOK_SECRET`: Secret token used to verify inbound voice webhooks
- `DATABASE_URL`: PostgreSQL connection string (Neon pooled connection)
- `JWT_SECRET`: Secret string used to sign patient session tokens
- `SENDGRID_API_KEY`, `SENDGRID_SENDER_EMAIL`: SendGrid credentials for confirmation emails
- `CLIENT_URL`: Allowed frontend origin for CORS

## Deployment

The repository includes a multi-stage Dockerfile that builds the frontend and serves both static assets and API routes from a single container.

```bash
docker build -t caresync-health .
docker run -p 8080:8080 --env-file server/.env caresync-health
```
