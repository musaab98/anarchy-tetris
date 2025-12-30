# Anarchy Tetris — Technical Specification

## Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend | React 18 | UI framework |
|  | TypeScript 5 | Type safety |
|  | Vite | Build tool / dev server |
|  | Tailwind CSS | Utility-first styling |
|  | Zustand | Lightweight state management |
|  | Framer Motion | Popup animations |
| Backend | Node.js 20 LTS | Runtime |
|  | Express.js 4 | API framework |
|  | TypeScript | Type safety |
|  | pg (node-postgres) | PostgreSQL client |
|  | Zod | Request validation |
| Database | PostgreSQL 16 | Relational database |
| Infrastructure | Docker | Containerization |
|  | Docker Compose | Local multi-container orchestration |
| AWS Services | ECR | Container registry |
|  | ECS Fargate | Serverless container hosting |
|  | RDS PostgreSQL | Managed database |
|  | S3 | Static frontend hosting |
|  | CloudFront | CDN for frontend |
|  | ALB | Load balancer for API |
|  | Route 53 | DNS (optional) |
|  | Secrets Manager | Database credentials |
| CI/CD | GitHub Actions | Automated builds + deployments |

## Project Structure

```
anarchy-tetris/
├── client/                     # React Frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Board/
│   │   │   ├── Piece/
│   │   │   ├── NextPiece/
│   │   │   ├── ScoreBoard/
│   │   │   ├── Leaderboard/
│   │   │   ├── GameOver/
│   │   │   └── Popups/
│   │   │       ├── PopupManager.tsx
│   │   │       ├── CookieConsent.tsx
│   │   │       ├── NewsletterPopup.tsx
│   │   │       ├── FakeVirusWarning.tsx
│   │   │       ├── CaptchaPopup.tsx
│   │   │       └── VideoAd.tsx
│   │   ├── hooks/
│   │   │   ├── useGameLoop.ts
│   │   │   ├── useKeyboard.ts
│   │   │   └── usePopupChaos.ts
│   │   ├── game/
│   │   │   ├── constants.ts
│   │   │   ├── pieces.ts
│   │   │   ├── collision.ts
│   │   │   ├── rotation.ts
│   │   │   └── scoring.ts
│   │   ├── store/
│   │   │   ├── gameStore.ts
│   │   │   └── popupStore.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── Dockerfile
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── server/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── scores.ts
│   │   │   └── health.ts
│   │   ├── db/
│   │   │   ├── index.ts
│   │   │   └── schema.sql
│   │   ├── middleware/
│   │   │   ├── validation.ts
│   │   │   └── errorHandler.ts
│   │   └── index.ts
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
│
├── docker-compose.yml          # Local dev (client + server + postgres)
├── docker-compose.prod.yml     # Production build testing
├── .github/
│   └── workflows/
│       ├── ci.yml              # Lint + test
│       └── deploy.yml          # AWS deployment
├── .env.example
├── plan.md
└── README.md
```

## Development Phases

### Phase 1: Core Tetris Engine (Week 1)
- Initialize Vite + React + TypeScript + Tailwind
- Implement 10×20 game board rendering
- Define 7 tetromino shapes with rotation states
- Build collision detection (boundaries + locked pieces)
- Implement SRS rotation with wall kicks
- Create game loop with gravity tick
- Add keyboard controls (move, rotate, soft/hard drop)
- Implement line clearing + scoring system
- Add level progression (speed increase)
- Create game over detection

### Phase 2: Popup Chaos System (Week 2)
- Build PopupManager component with React Portal
- Create popup queue system with priority levels
- Implement Tier 1 popups: Cookie consent, newsletter
- Implement Tier 2 popups: Spin wheel, chat widget
- Implement Tier 3 popups: Notification spam, age gate
- Implement Tier 4 popups: Virus warning, CAPTCHA
- Implement Tier 5 popups: Video ads, popup swarms
- Add escalation logic based on lines/score/time
- Add chaos modifiers (control inversion, popup movement)
- Polish animations with Framer Motion

### Phase 3: Backend + Database (Week 3)
- Initialize Express.js + TypeScript
- Set up PostgreSQL with Docker Compose
- Create leaderboard schema + seed data
- Implement GET /api/scores endpoint
- Implement POST /api/scores with Zod validation
- Add rate limiting + basic security headers
- Connect frontend to API
- Build Leaderboard component
- Add name input on game over

### Phase 4: Docker Containerization (Week 3-4)
- Create Dockerfile for client (nginx + static build)
- Create Dockerfile for server (Node.js)
- Configure docker-compose.yml for local dev
- Configure docker-compose.prod.yml for production testing
- Add health checks to containers
- Test full stack locally with containers

## Deployment Phases

### Phase 5: AWS Infrastructure (Week 4)
- Create ECR repositories (client, server)
- Set up RDS PostgreSQL instance
- Configure security groups + VPC
- Create S3 bucket for frontend
- Set up CloudFront distribution
- Deploy server to ECS Fargate
- Configure ALB for API routing
- Store secrets in Secrets Manager
- Test end-to-end in AWS

### Phase 6: CI/CD Pipeline (Week 4)
- Create GitHub Actions workflow for CI (lint, typecheck)
- Add workflow for building + pushing Docker images to ECR
- Add workflow for deploying to ECS
- Add workflow for syncing frontend to S3 + invalidating CloudFront
- Configure environment secrets in GitHub

## Database Schema

```sql
CREATE TABLE leaderboard (
  id SERIAL PRIMARY KEY,
  player_name VARCHAR(50) NOT NULL,
  score INTEGER NOT NULL,
  lines_cleared INTEGER NOT NULL,
  level_reached INTEGER NOT NULL,
  popups_dismissed INTEGER DEFAULT 0,
  play_time_seconds INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_leaderboard_score ON leaderboard(score DESC);
CREATE INDEX idx_leaderboard_created ON leaderboard(created_at DESC);
```

## API Specification

### GET /api/scores
Returns top 10 scores.

Response:
```json
{
  "scores": [
    {
      "id": 1,
      "player_name": "ACE",
      "score": 125000,
      "lines_cleared": 45,
      "level_reached": 8,
      "popups_dismissed": 23,
      "created_at": "2025-12-29T12:00:00Z"
    }
  ]
}
```

### POST /api/scores
Submit a new score.

Request:
```json
{
  "player_name": "ACE",
  "score": 125000,
  "lines_cleared": 45,
  "level_reached": 8,
  "popups_dismissed": 23,
  "play_time_seconds": 342
}
```

Response: `201 Created`

### GET /api/health
Health check for load balancer.

Response: `200 OK` with `{ "status": "healthy" }`

## Game Specifications

| Aspect | Value |
|--------|-------|
| Board Size | 10 × 20 cells |
| Pieces | I, O, T, S, Z, J, L |
| Starting Speed | 1000ms per tick |
| Speed Reduction | 10% per level |
| Level Up | Every 10 lines |
| Scoring | Single=100, Double=300, Triple=500, Tetris=800 (×level) |
| Soft Drop | +1 point per cell |
| Hard Drop | +2 points per cell |

## Popup Escalation

| Lines | Tier | Max Simultaneous | Popup Types |
|-------|------|------------------|-------------|
| 0-4 | 0 | 0 | None |
| 5-14 | 1 | 1 | Cookie consent, newsletter |
| 15-29 | 2 | 2 | Spin wheel, chat widget, survey |
| 30-49 | 3 | 3 | Notification spam, age gate, "hot singles" |
| 50-74 | 4 | 4 | Virus warning, CAPTCHA, fake download |
| 75+ | 5 | Unlimited | Video ads, popup swarms, control chaos |

## Technology Alternatives & Suggestions

| Current Choice | Alternative | Pros | Cons | Recommendation |
|----------------|-------------|------|------|----------------|
| RDS PostgreSQL | Supabase | Free tier, built-in auth, real-time subscriptions, instant REST API | Vendor lock-in, less control, latency if not self-hosted | Consider Supabase for MVP — eliminates need for Express.js entirely |
| ECS Fargate | AWS Lambda + API Gateway | Pay-per-request, zero idle cost, auto-scaling | Cold starts, 15min timeout, 6MB payload limit | Recommend Lambda for this simple API — much cheaper |
| ECS Fargate | AWS App Runner | Simpler than ECS, auto-scaling, no load balancer config | Less control, newer service | Good middle ground if you want containers |
| Manual AWS | AWS Amplify | One-click deploys, built-in CI/CD, preview environments | Less control, can get expensive, debugging complexity | Consider for frontend only |
| Docker + ECS | Kubernetes (EKS) | Standard, portable, powerful | Expensive, complex, overkill | Skip for this project |
| Zustand | Redux Toolkit | More ecosystem, devtools | Heavier, more boilerplate | Stick with Zustand |
| Zustand | Jotai | Atomic state, minimal | Less familiar API | Either works |
| pg (node-postgres) | Prisma | Type-safe ORM, migrations, studio UI | Heavier, slower cold starts | Use for better DX if desired |
| Express.js | Fastify | Faster, better TypeScript support, schema validation | Less ecosystem | Worth considering |
| Express.js | tRPC | End-to-end type safety with React | Learning curve, specific setup | Consider for type safety |
| S3 + CloudFront | Vercel | Zero-config deploys, edge functions, preview URLs | Vendor lock-in, cost at scale | Great for frontend if not tied to AWS |
| S3 + CloudFront | Netlify | Simple deploys, generous free tier | Similar trade-offs | Also good option |

## Minimal Stack Alternative (Simplicity)

- Frontend: React + Vite + Tailwind on Vercel
- Backend: Supabase (no Express needed)
- Database: Supabase PostgreSQL (free tier)
- Outcome: Only the client folder plus Supabase SDK calls; no backend Docker required; fastest to ship.
