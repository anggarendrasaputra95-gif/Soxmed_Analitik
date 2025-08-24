# Soxmed_Analitik
Soxmed Analitik — Functional Clone Spec of blackmagic.so (Different Branding/Theme)

> ⚖️ IP & ethics note: Below reproduces functionality comparable to blackmagic.so, but does not copy their proprietary code, assets, copy, or trademarks. Branding, copy, theme, and UX are space‑themed and original. Use official social APIs and comply with each platform’s ToS.




---

1) Product Overview

Soxmed Analitik is a browser extension + web app that delivers deep social analytics (initially optimized for X/Twitter, extensible to other platforms). Highlights:

Multi‑account support with quick switching

OAuth 2.0 PKCE + JWT (with optional JWE encryption for stored tokens)

Real‑time metrics and scheduled sync

3D analytics matrix for visualizing performance across content, time, and engagement dimensions (space theme)

One‑click connect via extension → auto‑open connected landing page



---

2) Architecture (High‑Level)

Clients

Chrome/Edge (MV3) Extension (popup + background service worker + optional content script)

Next.js Web App (space theme; React + Tailwind + shadcn/ui + react-three-fiber/Three.js)


Backend

API Gateway (Express/Fastify; Node 18+)

Auth Service (OAuth 2.0 PKCE with social providers; JWT issuance)

Ingestion Workers (BullMQ/Redis) — call platform APIs, normalize, upsert

Analytics Service (precompute aggregates, 3D matrix projections)


Data

PostgreSQL (primary transactional store)

Redis (queues, short‑lived cache)

S3‑compatible storage (optional for exports)


Observability

OpenTelemetry + Prometheus + Grafana


Security

Secrets in KMS (GCP/AWS) + per‑tenant encryption

JWT (RS256), refresh tokens httpOnly+SameSite=Lax in web app; extension uses PKCE device flow style via redirect



---

3) Tech Stack

Frontend: Next.js 14, React 18, Tailwind, shadcn/ui, Framer Motion, react-three-fiber + drei

Extension: Chrome MV3, TypeScript, Vite build

Backend: Node.js (Fastify/Express), TypeScript, Zod, Prisma ORM

Data: Postgres 15, Redis 7

Infra: Docker, Terraform, Fly.io/Vercel or AWS/GCP



---

4) OAuth 2.0 PKCE + JWT (with optional JWE)

Flow (Extension & Web):

1. Extension calls POST /auth/init → receive code_verifier, code_challenge, and the provider authorize URL.


2. Extension opens provider authorize URL in a new tab.


3. Provider redirects to https://app.soxmed.space/auth/callback?code=...&state=....


4. Web app exchanges code + code_verifier at backend POST /auth/callback.


5. Backend issues JWT access (short‑lived) and refresh token (httpOnly cookie in web app; for extension, store in extension storage encrypted with chrome.storage + AES key from NativeMessaging or chrome.scripting session key; keep as minimal as possible).


6. After success, web app triggers Deep Link to chrome-extension://<id>/post-auth.html (or uses chrome.runtime.sendMessage) so extension knows it’s connected and opens the landing page.


7. For stored provider access tokens, encrypt at rest (JWE using AES‑GCM). Rotate regularly.



JWT Claims

sub: user id

aid: active account id

scp: scopes

iat, exp, jti



---

5) Data Model (Postgres, Prisma‑style)

model User {
  id             String   @id @default(cuid())
  email          String   @unique
  name           String?
  avatarUrl      String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  accounts       Account[]
  connections    Connection[]
}

model Account {
  id             String   @id @default(cuid())
  userId         String
  displayName    String
  theme          String   // "space"
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  user           User     @relation(fields: [userId], references: [id])
  dashboards     Dashboard[]
}

model Connection { // a social account connection (e.g., X/Twitter handle)
  id             String   @id @default(cuid())
  accountId      String
  provider       String   // 'twitter'
  providerUserId String
  handle         String
  accessTokenEnc String   // JWE encrypted blob
  refreshTokenEnc String? // JWE encrypted blob (if available)
  scopes         String[]
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  account        Account  @relation(fields: [accountId], references: [id])
  posts          Post[]
}

model Post {
  id            String   @id @default(cuid())
  connectionId  String
  providerPostId String  @unique
  text          String
  createdAt     DateTime
  metrics       Metric[]
  connection    Connection @relation(fields: [connectionId], references: [id])
}

model Metric { // time series per post or per profile
  id            String   @id @default(cuid())
  postId        String?
  connectionId  String
  ts            DateTime
  impressions   Int       @default(0)
  likes         Int       @default(0)
  replies       Int       @default(0)
  retweets      Int       @default(0)
  bookmarks     Int       @default(0)
  profileViews  Int       @default(0)
  // normalized extra fields
  reach         Int       @default(0)
  engagement    Float     @default(0)
}

model Dashboard {
  id           String   @id @default(cuid())
  accountId    String
  name         String
  configJson   String   // widget layout, filters, 3D matrix params
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  account      Account  @relation(fields: [accountId], references: [id])
}


---

6) API Design (OpenAPI 3.0)

openapi: 3.0.3
info:
  title: Soxmed Analitik API
  version: 1.0.0
servers:
  - url: https://api.soxmed.space

paths:
  /healthz:
    get:
      summary: Liveness probe
      responses:
        '200': { description: OK }

  /auth/init:
    post:
      summary: Begin OAuth PKCE
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                provider: { type: string, enum: [twitter] }
      responses:
        '200':
          description: PKCE + authorize URL

  /auth/callback:
    post:
      summary: Handle provider callback, exchange code, issue JWT
      responses:
        '200': { description: JWT + refresh }

  /auth/refresh:
    post:
      summary: Exchange refresh token for new JWT
      responses:
        '200': { description: OK }

  /me:
    get:
      security: [{ bearerAuth: [] }]
      summary: Current user & accounts
      responses:
        '200': { description: OK }

  /accounts:
    get: { security: [{ bearerAuth: [] }], summary: List accounts }
    post: { security: [{ bearerAuth: [] }], summary: Create account }

  /accounts/{accountId}/switch:
    post: { security: [{ bearerAuth: [] }], summary: Switch active account }

  /connections:
    get: { security: [{ bearerAuth: [] }], summary: List social connections }
    post: { security: [{ bearerAuth: [] }], summary: Attach new social connection }

  /analytics/overview:
    get:
      security: [{ bearerAuth: [] }]
      summary: KPIs (last 7/28/90 days)

  /analytics/timeseries:
    get:
      security: [{ bearerAuth: [] }]
      summary: Time series metrics
      parameters:
        - in: query
          name: granularity
          schema: { type: string, enum: [hour, day, week] }

  /analytics/3d-matrix:
    get:
      security: [{ bearerAuth: [] }]
      summary: 3D matrix data cube
      parameters:
        - in: query
          name: x
          schema: { type: string, enum: [time, post_length, hour_of_day] }
        - in: query
          name: y
          schema: { type: string, enum: [impressions, reach, profileViews] }
        - in: query
          name: z
          schema: { type: string, enum: [engagement, likes, replies, retweets] }
        - in: query
          name: filter
          schema: { type: string }

  /webhooks/twitter:
    post:
      summary: Provider webhook receiver (CRC + events)

  /exports/csv:
    post:
      security: [{ bearerAuth: [] }]
      summary: Export metrics CSV

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT


---

7) Extension (Chrome MV3) — Structure

extensions/soxmed-analitik/
  ├─ manifest.json
  ├─ src/
  │   ├─ background.ts
  │   ├─ popup/
  │   │   ├─ index.html
  │   │   └─ popup.tsx
  │   ├─ post-auth.html
  │   ├─ content/
  │   │   └─ badge-inject.ts
  │   └─ lib/
  │       ├─ auth.ts
  │       └─ storage.ts
  └─ vite.config.ts

manifest.json

{
  "manifest_version": 3,
  "name": "Soxmed Analitik",
  "version": "1.0.0",
  "description": "Space‑themed social analytics with multi‑account & 3D metrics",
  "action": { "default_popup": "src/popup/index.html" },
  "background": { "service_worker": "src/background.js", "type": "module" },
  "permissions": ["storage", "identity", "tabs", "scripting"],
  "host_permissions": [
    "https://app.soxmed.space/*",
    "https://api.soxmed.space/*"
  ],
  "icons": { "16": "icons/16.png", "48": "icons/48.png", "128": "icons/128.png" }
}

src/lib/auth.ts (PKCE helpers)

export const generatePKCE = async () => {
  const ver = crypto.getRandomValues(new Uint8Array(32));
  const codeVerifier = btoa(String.fromCharCode(...ver)).replace(/\+/g,'-').replace(/\//g,'_').replace(/=+$/,'');
  const enc = new TextEncoder().encode(codeVerifier);
  const digest = await crypto.subtle.digest('SHA-256', enc);
  const codeChallenge = btoa(String.fromCharCode(...new Uint8Array(digest))).replace(/\+/g,'-').replace(/\//g,'_').replace(/=+$/,'');
  return { codeVerifier, codeChallenge };
};

src/background.ts (auth init + open landing)

chrome.runtime.onInstalled.addListener(() => {
  console.log('Soxmed Analitik installed');
});

chrome.runtime.onMessage.addListener((msg, _sender, send) => {
  if (msg.type === 'OAUTH_INIT') {
    fetch('https://api.soxmed.space/auth/init', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ provider: 'twitter' }) })
      .then(r => r.json())
      .then(({ authorizeUrl, codeVerifier }) => {
        chrome.storage.session.set({ codeVerifier });
        chrome.tabs.create({ url: authorizeUrl });
        send(true);
      });
    return true; // async
  }
  if (msg.type === 'POST_AUTH_SUCCESS') {
    chrome.tabs.create({ url: 'https://app.soxmed.space/landing' });
    send(true);
  }
});

src/popup/index.html (space theme)

<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Soxmed Analitik</title>
    <style>body{min-width:320px;background:#0b1020;color:#d2e4ff;font-family:system-ui}</style>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="./popup.tsx"></script>
  </body>
</html>

src/popup/popup.tsx (account switch + connect)

import React, { useEffect, useState } from 'react';
import { createRoot } from 'react-dom/client';

type Account = { id: string; name: string };

function App(){
  const [accounts, setAccounts] = useState<Account[]>([]);

  useEffect(() => {
    // load accounts via JWT if present (not shown)
  }, []);

  return (
    <div>
      <h1>🚀 Soxmed Analitik</h1>
      <button onClick={() => chrome.runtime.sendMessage({ type: 'OAUTH_INIT' })}>Connect X/Twitter</button>
      <hr />
      <h2>Switch Account</h2>
      <ul>{accounts.map(a => <li key={a.id}><button onClick={() => fetch(`https://api.soxmed.space/accounts/${a.id}/switch`,{method:'POST'})}>{a.name}</button></li>)}</ul>
    </div>
  );
}

createRoot(document.getElementById('root')!).render(<App/>);

src/post-auth.html (bridge page)

<!doctype html><meta charset="utf-8">
<script>
// Call background to open landing when auth done via web
chrome.runtime.sendMessage({ type: 'POST_AUTH_SUCCESS' });
</script>


---

8) Web App (Next.js) — Space Theme & 3D Analytics

Pages

/landing (auto-open) — account overview + “View Dashboard”

/dashboard — KPI, charts, 3D Matrix

/connections — manage social accounts


3D Matrix (react-three-fiber)

Axes: X=time (day), Y=impressions/reach, Z=engagement

Points: individual posts; size = likes; color scale = CTR (space nebula gradient)

Camera scripted flythrough, starfield background


Example component

// components/ThreeMatrix.tsx
import { Canvas } from '@react-three/fiber';
import { OrbitControls, Stars } from '@react-three/drei';

export default function ThreeMatrix({ data }: { data: { x:number;y:number;z:number;size:number }[] }){
  return (
    <div className="h-[600px] rounded-2xl overflow-hidden border border-indigo-700/40">
      <Canvas>
        <ambientLight intensity={0.6} />
        <pointLight position={[10,10,10]} />
        <Stars radius={100} depth={50} count={5000} factor={4} saturation={0} fade />
        {data.map((p,i)=>(
          <mesh key={i} position={[p.x,p.y,p.z]}>
            <sphereGeometry args={[Math.max(0.05, p.size), 16, 16]} />
            <meshStandardMaterial emissiveIntensity={0.5} />
          </mesh>
        ))}
        <OrbitControls />
      </Canvas>
    </div>
  );
}


---

9) Backend (Express/Fastify) — Key Routes (TypeScript)

// auth.ts
import { Router } from 'express';
import { createHash, randomBytes } from 'crypto';

export const auth = Router();

auth.post('/init', async (req, res) => {
  const codeVerifier = randomBytes(32).toString('base64url');
  const codeChallenge = createHash('sha256').update(codeVerifier).digest('base64url');
  const authorizeUrl = buildTwitterAuthorizeUrl({ codeChallenge });
  // persist verifier in short-lived store keyed by state
  res.json({ authorizeUrl, codeVerifier /* echo for extension session storage */ });
});

auth.post('/callback', async (req, res) => {
  const { code, codeVerifier } = req.body;
  const tokenSet = await exchangeCodeWithTwitter({ code, codeVerifier });
  const user = await upsertUserFromProvider(tokenSet);
  const jwt = signJwt({ sub: user.id, scp: ['read:analytics'] });
  setRefreshCookie(res, user.id);
  res.json({ jwt });
});

// analytics.ts
import { Router } from 'express';
import { requireAuth } from './middleware';

export const analytics = Router();

analytics.get('/overview', requireAuth, async (req, res) => {
  const kpis = await loadKpis(req.user.aid);
  res.json(kpis);
});

analytics.get('/timeseries', requireAuth, async (req, res) => {
  const { granularity = 'day' } = req.query as any;
  const series = await loadSeries(req.user.aid, granularity);
  res.json(series);
});

analytics.get('/3d-matrix', requireAuth, async (req, res) => {
  const { x = 'time', y = 'impressions', z = 'engagement', filter } = req.query as any;
  const cube = await compute3dMatrix({ accountId: req.user.aid, x, y, z, filter });
  res.json(cube);
});


---

10) Ingestion & Schedulers

Queues: ingest.profile, ingest.posts, ingest.metrics

Crons: profile (hourly), posts (every 10 min for recent), historical backfill (nightly), webhooks (on demand)

Normalization: map provider fields → Metric

Rate limits: respect provider guidelines; exponential backoff; store cursors



---

11) Account Switching

Frontend: /accounts lists all Accounts; set active by calling POST /accounts/{id}/switch → returns new JWT with aid claim

Extension popup mirrors this list



---

12) Security Hardening

All provider tokens stored encrypted (JWE AES‑256‑GCM) with KMS keys

JWT RS256 with key rotation; jti + allowlist TTL; refresh rotation w/ reuse detection

CSP strict in web app; no inline scripts

PKCE required for all OAuth flows

Audit logs on sensitive actions



---

13) Deployment & ENV

# backend
DATABASE_URL=postgres://...
REDIS_URL=redis://...
JWT_PRIVATE_KEY_PEM=...
JWT_PUBLIC_KEY_PEM=...
ENCRYPTION_KEY_KMS_ID=...
TWITTER_CLIENT_ID=...
TWITTER_CLIENT_SECRET=...
APP_BASE_URL=https://app.soxmed.space
API_BASE_URL=https://api.soxmed.space

# web
NEXT_PUBLIC_API_BASE_URL=https://api.soxmed.space
NEXTAUTH_URL=https://app.soxmed.space


---

14) Auto‑Open Landing After Connect

Web app, after /auth/callback success:

window.open('chrome-extension://<EXT_ID>/src/post-auth.html') (try/catch) or navigator.clipboard.writeText('soxmed-connected') fallback with user click to signal extension

Extension listens for POST_AUTH_SUCCESS and chrome.tabs.create({ url: '/landing' })




---

15) Ready‑to‑Use Repo Scaffold

soxmed-analitik/
  apps/
    web/ (Next.js)
    api/ (Express/Fastify + Prisma)
    worker/ (BullMQ)
    extension/ (Chrome MV3)
  packages/
    ui/ (shadcn/ui theme overrides, space palette)
    config/ (tsconfig, eslint, prettier)
    shared/ (types, zod schemas)
  infra/
    docker-compose.yml
    terraform/

docker-compose.yml

version: '3.9'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: postgres
    ports: ['5432:5432']
  redis:
    image: redis:7
    ports: ['6379:6379']
  api:
    build: ./apps/api
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/postgres
      REDIS_URL: redis://redis:6379
    ports: ['3001:3001']
    depends_on: [db, redis]
  web:
    build: ./apps/web
    environment:
      NEXT_PUBLIC_API_BASE_URL: http://localhost:3001
    ports: ['3000:3000']
    depends_on: [api]


---

16) Analytics Catalog (Initial)

Overview KPIs: Followers Δ, Impressions, Engagement Rate, Profile Visits, Link Clicks

Time Series: Posts/day, Impressions/day, ER/day

Content Breakdown: media vs text, thread vs single, length buckets

Audience: top geo (if provider supports), active hours

3D Matrix: (time vs reach vs engagement) with filters (hashtags, media, length, weekday)



---

17) Theming (Space)

Color palette: deep navy, indigo, neon cyan, magenta accents

Starfield, nebula gradients, subtle parallax

Iconography: rockets, planets, constellations for KPIs



---

18) Next Steps

Generate actual repos from this scaffold

Insert provider credentials, run docker compose, test OAuth

Submit extension to Chrome Web Store




