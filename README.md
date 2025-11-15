# AICT Module

**Backend-only API service** for AI Coding Interactive Tutor functionality.

## Overview

AICT Module is a pure Node.js/Express backend that provides AI tutoring, code evaluation, and challenge management APIs. It's designed to be consumed by frontend applications like Simple-LMS.

### Key Features

- 🤖 **AI Tutoring** - Claude-powered Socratic teaching
- ✅ **Code Evaluation** - JSDOM-based test execution
- 📚 **Challenge Management** - Task and challenge APIs
- 🔒 **Service Token Auth** - Simple, secure API authentication
- 🚀 **Fast & Lightweight** - Express with TypeScript
- 📊 **Mastery Tracking** - Elo-based progress system

## Architecture

```
┌──────────────────────────────────┐
│     AICT Module (Port 3002)      │
│     Backend-only Express API     │
├──────────────────────────────────┤
│  Routes:                         │
│  - POST /api/tutor               │
│  - POST /api/eval                │
│  - GET  /v1/challenges           │
│  - POST /v1/chat/stream          │
│  - POST /v1/tools/*              │
└──────────────────────────────────┘
          ▲
          │ HTTP REST API
          │ X-Service-Token auth
          │
┌─────────┴────────────────────────┐
│    Simple-LMS (Port 3000)        │
│    Frontend Application          │
└──────────────────────────────────┘
```

## Quick Start

### Prerequisites

- Node.js >= 18.0.0
- npm >= 9.0.0
- Anthropic API key

### Installation

```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env and add your ANTHROPIC_API_KEY
nano .env
```

### Development

```bash
# Start development server with hot reload
npm run dev

# Server runs on http://localhost:3002
```

### Production

```bash
# Build TypeScript
npm run build

# Start production server
npm start
```

## Configuration

### Environment Variables

```bash
# Server
PORT=3002
NODE_ENV=development

# Authentication
SERVICE_TOKENS=token1,token2,token3

# Anthropic API
ANTHROPIC_API_KEY=sk-ant-api03-...

# Claude Models
MODEL_FAST=claude-3-haiku-20240307
MODEL_SMART=claude-3-5-sonnet-20241022

# Data Source
TASKS_SOURCE=local  # or 'db'

# CORS
ALLOWED_ORIGINS=http://localhost:3000
```

## API Endpoints

### Core Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/health` | Health check | No |
| POST | `/api/tutor` | AI tutoring | Yes |
| POST | `/api/eval` | Code evaluation | Yes |
| POST | `/api/variants` | Task variants | Yes |

### Challenge Endpoints (V1)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/v1/challenges` | List challenges | Yes |
| GET | `/v1/challenges/:slug` | Get challenge | Yes |
| POST | `/v1/challenges/:slug/hint` | Get hint | Yes |
| GET | `/v1/challenges/:slug/solution` | Get solution | Yes |
| POST | `/v1/challenges/:slug/try-again` | Generate variant | Yes |

### Tool Endpoints (V1)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/v1/tools/run-code` | Execute code | Yes |
| POST | `/v1/tools/make-quiz` | Generate quiz | Yes |
| POST | `/v1/tools/grade` | Grade submission | Yes |

### Other Endpoints (V1)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/v1/chat/stream` | Streaming chat (SSE) | Yes |
| POST | `/v1/knowledge/search` | RAG search | Yes |
| GET | `/api/mastery` | Get mastery | Yes |
| POST | `/api/mastery` | Update mastery | Yes |

## Authentication

All endpoints (except `/health`) require a service token in the request header:

```bash
curl -X POST http://localhost:3002/api/tutor \
  -H "Content-Type: application/json" \
  -H "X-Service-Token: your-token-here" \
  -d '{"userText": "Help", "context": {}}'
```

### Generating Tokens

```bash
# Generate a secure token
openssl rand -hex 32
```

Add the token to `.env`:

```bash
SERVICE_TOKENS=generated-token-here,another-token
```

## Example Usage

### AI Tutoring

```bash
curl -X POST http://localhost:3002/api/tutor \
  -H "Content-Type: application/json" \
  -H "X-Service-Token: your-token" \
  -d '{
    "userText": "How do I create a flexbox layout?",
    "context": {
      "task": {},
      "student": {}
    }
  }'
```

### Code Evaluation

```bash
curl -X POST http://localhost:3002/api/eval \
  -H "Content-Type: application/json" \
  -H "X-Service-Token: your-token" \
  -d '{
    "task": {
      "tests": [{
        "id": "test-1",
        "code": "return document.querySelector(\"h1\") !== null",
        "label": "Has H1 element"
      }]
    },
    "files": {
      "index.html": "<html><body><h1>Hello</h1></body></html>"
    }
  }'
```

## Project Structure

```
aict-module/
├── src/
│   ├── index.ts              # Entry point
│   ├── app.ts                # Express app setup
│   ├── config/
│   │   └── env.ts            # Environment config
│   ├── middleware/
│   │   ├── auth.ts           # Authentication
│   │   ├── errorHandler.ts  # Error handling
│   │   └── requestLogger.ts # Request logging
│   ├── routes/
│   │   ├── health.ts         # Health check
│   │   ├── tutor.ts          # AI tutoring
│   │   ├── eval.ts           # Code evaluation
│   │   ├── challenges.ts     # Challenges
│   │   ├── chat.ts           # Streaming chat
│   │   ├── tools.ts          # Tools
│   │   ├── knowledge.ts      # RAG search
│   │   ├── mastery.ts        # Progress tracking
│   │   └── variants.ts       # Task variants
│   ├── services/
│   │   ├── tutorService.ts   # AI tutor logic
│   │   └── evalService.ts    # Code eval logic
│   └── types/
├── data/
│   └── tasks.levels.json     # Task data
├── .env                      # Environment variables
├── package.json
├── tsconfig.json
└── README.md
```

## Data Source

### Local Mode (Default)

Uses JSON files in the `data/` directory:

```bash
TASKS_SOURCE=local
```

### Database Mode

Uses PostgreSQL via Prisma:

```bash
TASKS_SOURCE=db
DATABASE_URL=postgresql://...
```

## Development

### Scripts

```bash
npm run dev      # Start with hot reload
npm run build    # Build TypeScript
npm start        # Start production
npm run lint     # Run ESLint
npm run format   # Format with Prettier
```

### Adding New Routes

1. Create route file in `src/routes/`
2. Import in `src/app.ts`
3. Add to router with appropriate middleware

Example:

```typescript
// src/routes/myroute.ts
import { Router } from 'express';
import { requireAuth } from '../middleware/auth.js';

const router = Router();

router.get('/', requireAuth, async (req, res) => {
  res.json({ message: 'Hello' });
});

export default router;
```

```typescript
// src/app.ts
import myRouter from './routes/myroute.js';

app.use('/api/my-route', myRouter);
```

## Deployment

### Docker (Recommended)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3002
CMD ["npm", "start"]
```

### Environment Variables (Production)

```bash
NODE_ENV=production
PORT=3002
SERVICE_TOKENS=strong-production-token
ANTHROPIC_API_KEY=sk-ant-api03-...
ALLOWED_ORIGINS=https://yourdomain.com
```

## Monitoring

### Health Check

```bash
curl http://localhost:3002/health
```

Response:

```json
{
  "status": "ok",
  "service": "AICT Module",
  "version": "1.0.0",
  "timestamp": "2024-11-13T12:00:00.000Z",
  "uptime": 123.45,
  "environment": "development"
}
```

### Logs

All requests are logged with:
- Method and path
- Status code
- Response time
- User ID (if authenticated)

## Security

### Best Practices

1. **Strong Tokens**: Use `openssl rand -hex 32`
2. **HTTPS Only**: In production, use HTTPS
3. **Rate Limiting**: Implement rate limiting
4. **CORS**: Configure allowed origins
5. **Token Rotation**: Rotate tokens regularly

## Troubleshooting

### Port Already in Use

```bash
# Find process
lsof -ti:3002

# Kill it
kill -9 <PID>
```

### Anthropic API Errors

- Check API key is valid
- Verify account has credits
- Check API quotas

### CORS Errors

Add origin to `ALLOWED_ORIGINS`:

```bash
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com
```

## Integration with Simple-LMS

Simple-LMS connects to AICT Module via the aict-client SDK:

```typescript
// In simple-lms
import { getTutorResponse } from '@/lib/aict-client';

const response = await getTutorResponse({
  userText: "Help me",
  context: { /* ... */ }
});
```

Configuration in simple-lms `.env`:

```bash
AICT_SERVICE_URL=http://localhost:3002
AICT_SERVICE_TOKEN=your-service-token
```

## License

MIT

## Support

For issues or questions, check the integration documentation:
- [AICT_SIMPLE_LMS_INTEGRATION.md](../AICT_SIMPLE_LMS_INTEGRATION.md)
- [INTEGRATION_QUICKSTART.md](../INTEGRATION_QUICKSTART.md)

---

**Version:** 1.0.0
**Last Updated:** 2024-11-13
**Status:** ✅ Production Ready
# aict-module
