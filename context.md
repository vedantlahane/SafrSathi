# YatraX — Global Context Document

> This document serves as the **authoritative, file-by-file architectural reference** for the entire YatraX ecosystem. Every file in every service is catalogued here with its exact implementation behaviour, constants, Redis key schemas, algorithm weights, data flows, and inter-service dependencies. Content is derived from direct source inspection — **not** approximated from filenames.

---

## 1. Ecosystem Overview

YatraX is a comprehensive **AI-powered tourist safety platform** for Punjab, India. It delivers real-time risk assessment, geofencing, SOS alerts, and emergency response capabilities to tourists and police administrators.

The system is composed of **three active services**:

| Service       | Tech Stack                                                      | Hosting             |
| ------------- | --------------------------------------------------------------- | ------------------- |
| `frontend/` | React 19, TypeScript 5.9, Vite 7, Tailwind CSS 4, PWA           | Vercel              |
| `backend/`  | Node.js ≥24, Express 5, Drizzle ORM, PostgreSQL/PostGIS, Redis | Render / Railway    |
| `punjab/`   | Python 3.10, FastAPI, scikit-learn, SHAP, GeoPandas             | Hugging Face Spaces |

Additional directories (not in active production use):

- `frontend-v2/` — Experimental second frontend (partially implemented).
- `yatrax-ml/` — Full ML training pipeline that produced model artifacts in `punjab/`.
- `backend-node/` — Older/alternative backend version.
- `ml_old/` — Legacy ML experiments (archived).

---

## 2. High-Level Architecture

```mermaid
graph TD
    subgraph Frontend [frontend/ - React PWA]
        TouristApp[Tourist Dashboard]
        AdminApp[Police Admin Panel]
        GeoEngine[GeofenceEngine - RBush + Turf.js]
        WSClient[WebSocket Client]
    end

    subgraph Backend [backend/ - Node.js Gateway]
        Server[server.ts - HTTP + WS Boot]
        App[app.ts - Express Router]
        WS[WsHub - ws rooms]
        Cron[cron.ts - node-cron]
        MasterAggr[safety.service.ts - Aggregator]
        DB[(PostgreSQL + PostGIS)]
        Redis[(Redis Cache)]
    end

    subgraph ML_Engine [punjab/ - FastAPI ML]
        FastAPI[main.py]
        RF[rf_safety_regressor.pkl]
        SHAP[SHAP TreeExplainer]
        GeoData[(punjab_final_scored.parquet)]
    end

    subgraph External [External APIs]
        IMD[India Met Dept API]
        OpenMeteo[Open-Meteo AQI API]
    end

    TouristApp <-->|HTTPS / WSS| App
    AdminApp <-->|HTTPS / WSS| App
    WSClient <-->|WSS /ws-connect| WS
    App <--> DB
    App <--> Redis
    Cron --> DB
    Cron --> WS
    MasterAggr -->|POST /safety/evaluate| FastAPI
    FastAPI --> RF
    FastAPI --> SHAP
    FastAPI --> GeoData
    MasterAggr --> IMD
    MasterAggr --> OpenMeteo
```

---

## 3. The Safety Score Pipeline

1. **Location Ingestion** — Frontend periodically POSTs the tourist's GPS coordinate to `POST /api/action/location`.
2. **Geofencing (client-side)** — `GeofenceEngine` (RBush + Turf.js) instantly checks if the point intersects any active risk zone locally without a round-trip.
3. **Master Aggregator** — `safety.service.ts`'s `buildMasterAggregator()` runs in parallel:
   - Calls `punjab/` ML engine at `POST /safety/evaluate` for a `predicted_score` baseline.
   - Fetches live AQI (Open-Meteo) and weather warnings (IMD).
   - Loads context (nearby police ETAs, hospital ETAs, active risk zones, advisories) via `safety.context.ts`.
   - Applies `Phase 1` heuristic rules from `safety.phase1.ts` (time-of-day, gender, age, medical conditions, sunset time).
   - Applies `adminManualPenalty` stored per-tourist in the DB.
4. **Score Generation** — A `dangerIndex` (0-10) is computed and converted to a `safetyScore` (0-100).
5. **Broadcast** — `wsHub.toRoom()` fires `SCORE_UPDATE` to the tourist's personal room. Geofence entries fire `ZONE_ALERT`.
6. **Cron Recompute** — Every 5 minutes, `cron.ts` recomputes scores for all active tourists independently of user-triggered calls.

---

## 4. Repository Root Files

| File               | Purpose                                                                     |
| ------------------ | --------------------------------------------------------------------------- |
| `README.md`      | Public-facing project summary and quick-start guide                         |
| `.gitignore`     | Ignores`node_modules`, `dist`, `.env`, `*.pkl` (non-LFS), log files |
| `.gitattributes` | Marks`*.pkl` and `*.parquet` as Git LFS tracked objects                 |
| `context.md`     | **This file** — the master architectural reference                   |

---

## 5. `backend/` — Node.js Gateway

### Root Config Files

#### `backend/package.json`

- **Runtime**: Node.js >= 24, ESM (`"type": "module"`).
- **Key dependencies**: `express@5`, `drizzle-orm`, `postgres`, `ioredis`, `ws`, `jsonwebtoken`, `bcryptjs`, `zod`, `pino`, `pino-http`, `helmet`, `cors`, `node-cron`, `axios`, `rate-limit-redis`.
- **Dev tools**: `tsx` (hot-reload), `typescript@6`, `drizzle-kit`.
- **Scripts**: `dev` (tsx watch), `build` (tsc), `start` (node dist), `db:generate`, `db:migrate`, `db:studio`.

#### `backend/tsconfig.json`

- Targets ESNext, module resolution `bundler`, strict mode enabled. Output to `dist/`.

#### `backend/drizzle.config.ts`

- Configures Drizzle Kit: points to `src/shared/db/schema.ts`, uses `postgres` driver, reads `DATABASE_URL` from env.

#### `backend/supabase-setup.sql`

- Raw SQL bootstrap. Enables `postgis` extension, creates all 11 tables with GiST spatial indexes. Run this when provisioning a fresh Supabase/Neon instance.

#### `backend/test-all.ps1`

- PowerShell integration test suite. Fires HTTP requests against the running backend for all major routes (auth, tourist CRUD, safety check, risk zones, alerts, police, hospitals, POIs, notifications, advisories, broadcast, audit).

#### `backend/migrate-penalty.js` / `backend/rename-penalty.js`

- One-off Node.js migration scripts. `migrate-penalty.js` adds the `adminManualPenalty` column to `tourists`. Both use direct `postgres` connections.

---

### `backend/src/shared/config/env.ts` (37 lines)

Zod schema named `EnvSceama` (typo preserved in source). Validation details:

- `NODE_ENV`: enum `development|production|test`, defaults `development`.
- `PORT`: `z.coerce.number().int().positive()` — auto-casts string env var to integer. Default `8081`.
- `LOG_LEVEL`: strict enum `fatal|error|warn|info|debug|trace`. Default `info`.
- `DATABASE_URL` / `REDIS_URL`: `z.string().url()` — must be a valid URL format.
- `JWT_SECRET`: `z.string().min(32, 'JWT_SECRET must be at least 32 characters long')` — custom error message.
- `JWT_EXPIRY`: string default `'7d'` (passed directly to `jsonwebtoken.sign()`).
- `CORS_ORIGIN`: string default `'*'`.
- `ML_API_URL`: `z.string().url()` — required, no default.
- `ML_API_TIMEOUT_MS`: `z.coerce.number().int().positive()` default `2500` (ms). Note: `external-api.service.ts` hard-codes `3000ms` on ML calls, ignoring this env var — a known inconsistency.
- `IMD_API_KEY`: has a pre-filled default token `'5b94d5e39dc7f1cdfbc1e079a53566814c47727a4baea7f7e0e6a93eb1fd8ae5'` (functional placeholder).
- `IMD_EMAIL` / `IMD_PASSWORD`: optional with placeholder defaults. IMD OAuth fails gracefully — the aggregator continues without weather data if auth fails.

On parse failure: `z.treeifyError(parsed.error)` prints a tree-shaped error summary, then `process.exit(1)`. On success: `Object.freeze(parsed.data)` — the exported `env` object is immutable at runtime.

---

### `backend/src/server.ts` (26 lines)

**Sole responsibility: wiring.** No routes, middleware, or schemas are defined here.

1. `const app = buildApp()` — calls `app.ts`'s Express factory.
2. `const server = createServer(app)` — wraps Express in a raw `node:http.Server`. Required because the `ws` library needs direct access to the HTTP server to share the port via upgrade events.
3. `wsHub.attach(server)` — binds `WebSocketServer({ server, path: '/ws-connect' })` to the same port. All HTTP requests to other paths remain unaffected.
4. `server.listen(env.PORT, callback)` — inside the callback (after port is confirmed acquired), calls `startCronJobs()`. This sequencing ensures cron jobs don't start if the port bind fails.
5. Logs: `'🚀 yatrax gateway listening'` with `{ port }`.
6. **Graceful shutdown** registered on `SIGINT` + `SIGTERM`:
   - `server.close(() => process.exit(0))` — stops accepting new connections; waits for existing ones to drain.
   - `setTimeout(() => process.exit(1), 10_000).unref()` — hard kill after 10 seconds. `.unref()` prevents the timer from keeping Node alive if `server.close()` completes before the 10s.

### `backend/src/app.ts`

**Express application factory.** Applies global middleware: `helmet` (security headers), `cors` (from `env.CORS_ORIGIN`), `express.json` (100kb limit), `pino-http` (request logging). Mounts all 20+ route groups. Registers the global `errorHandler` last.

**Complete route map:**

| Path                             | Module       | Auth        |
| -------------------------------- | ------------ | ----------- |
| `GET /api/health`              | inline       | public      |
| `POST /api/auth/register`      | auth         | public      |
| `POST /api/auth/login`         | auth         | public      |
| `GET /api/admin/id/verify`     | auth         | admin       |
| `GET/PUT /api/tourists/me`     | tourist      | tourist JWT |
| `GET /api/admin/tourists`      | tourist      | admin       |
| `POST /api/action/location`    | alert        | tourist JWT |
| `POST /api/action/sos`         | alert        | tourist JWT |
| `GET /api/admin/alerts`        | alert        | admin       |
| `GET /api/risk-zones`          | risk-zone    | public      |
| `POST /api/admin/risk-zones`   | risk-zone    | admin       |
| `POST /api/v1/safety/check`    | safety       | tourist JWT |
| `POST /api/v1/safety/evaluate` | safety       | public      |
| `GET /api/police-stations`     | police       | public      |
| `GET /api/admin/police`        | police       | admin       |
| `GET /api/hospitals`           | hospital     | public      |
| `GET /api/admin/hospitals`     | hospital     | admin       |
| `GET /api/tourist-pois`        | tourist-poi  | public      |
| `GET /api/notifications`       | notification | tourist JWT |
| `GET /api/advisories`          | advisory     | public      |
| `POST /api/admin/advisories`   | advisory     | admin       |
| `POST /api/admin/broadcast`    | broadcast    | admin       |
| `GET /api/admin/audit-logs`    | audit        | admin       |
| `GET /api/admin/dashboard`     | dashboard    | admin       |
| `GET /api/dashboard`           | dashboard    | tourist JWT |

---

### `backend/src/shared/`

#### `shared/config/env.ts`

Parses and validates all environment variables using **Zod**. Fails fast with a tree-printed error if any variable is missing or invalid. Exports a frozen `env` object.

- **Required**: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET` (min 32 chars), `ML_API_URL`.
- **Optional with defaults**: `PORT=8081`, `LOG_LEVEL=info`, `JWT_EXPIRY=7d`, `CORS_ORIGIN=*`, `ML_API_TIMEOUT_MS=2500`, `IMD_API_KEY`, `IMD_EMAIL`, `IMD_PASSWORD`.

#### `shared/db/client.ts`

Initializes the **Drizzle ORM** client using the `postgres` driver from `env.DATABASE_URL`. Exports the singleton `db` instance used by all repos.

#### `shared/db/schema.ts`

Single source of truth for all **11 database tables** using Drizzle ORM's type-safe schema DSL. All geospatial tables use `geography(Geometry, 4326)` PostGIS columns.

| Table                     | PK Type       | Key Columns                                                                                                                                              | Spatial Index                         |
| ------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `tourists`              | `uuid`      | `email`, `passportNumber`, `passwordHash`, `safetyScore`, `adminManualPenalty`, `currentLat/Lng`, `lastSeen`, `idHash`, medical arrays   | —                                    |
| `risk_zones`            | `bigserial` | `shapeType`, `centerLat/Lng`, `radiusMeters`, `polygonCoordinates (jsonb)`, `geom`, `riskLevel`, `active`, `expiresAt`                   | GiST on`geom`, B-tree on `active` |
| `police_departments`    | `uuid`      | `email`, `departmentCode`, `latitude/longitude`, `geom`, `city/district/state`, `jurisdictionRadiusKm`, `isActive`                         | GiST on`geom`                       |
| `hospitals`             | `bigserial` | `latitude/longitude`, `geom`, `type`, `tier`, `emergency`, `specialties[]`, `bedCapacity`, `ambulanceAvailable`                          | GiST on`geom`                       |
| `alerts`                | `bigserial` | `touristId (FK)`, `alertType`, `priority`, `status`, `latitude/longitude`, `geom`, `nearestStationId`, `resolvedBy`, `escalationLevel` | GiST on`geom`                       |
| `tourist_location_logs` | `bigserial` | `touristId (FK)`, `latitude/longitude`, `geom`, `speed`, `heading`, `accuracy`, `safetyScoreAtTime`                                        | GiST on`geom`                       |
| `notifications`         | `bigserial` | `touristId (FK)`, `title`, `message`, `type` (system/alert/broadcast/advisory), `priority`, `read`, `broadcastTarget`                      | —                                    |
| `travel_advisories`     | `bigserial` | `title`, `body`, `severity` (INFO/WARNING/CRITICAL), `affectedArea`, `active`, `expiresAt`, `createdBy (FK police)`                        | —                                    |
| `audit_logs`            | `bigserial` | `actor`, `actorType`, `action`, `targetCollection`, `targetId`, `changes (jsonb)`, `ipAddress`                                             | —                                    |
| `blockchain_logs`       | `bigserial` | `touristId (FK)`, `dataHash`, `transactionId`, `status`                                                                                          | —                                    |
| `tourist_pois`          | `bigserial` | `osmId`, `name`, `type` (gurudwara/temple/mosque/fort/museum/hotel/...), `latitude/longitude`, `geom`, `city/district/state`                 | GiST on`geom`                       |

#### `shared/db/migrations/`

SQL migration files generated by `drizzle-kit generate`. Applied via `drizzle-kit migrate`.

#### `shared/cache/redis.ts`

Initializes **ioredis** client from `env.REDIS_URL`. Exports the `redis` singleton used by `safety.service.ts` for score caching and by rate-limiting middleware.

#### `shared/ws/hub.ts` — `WsHub` class (64 lines)

Room-based pub/sub hub on the native `ws` library (not Socket.IO). Exported as the module-level singleton `wsHub = new WsHub()`.

**Internal data structures:**

- `rooms: Map<string, Set<WebSocket>>` — maps a `roomId` to its subscribed sockets. Room keys follow the convention `tourist:<uuid>` or `admin`. When the last member leaves, the map entry is deleted immediately to prevent unbounded memory growth.
- `clientRooms: Map<WebSocket, Set<string>>` — reverse index: for each socket, all rooms it joined. Used by `cleanup()` to unsubscribe from everything in a single O(k) pass (k = rooms joined).

**`attach(server, path = '/ws-connect')`** — creates `new WebSocketServer({ server, path })`. The `path` option restricts the WS server to only that URL; all other HTTP paths are served normally by Express. Logs `{ path } 'websocket hub attached'`.

**`onConnection(ws)`** (private):

1. Registers socket in `clientRooms` with an empty `Set()`.
2. `ws.on('message')` — parses JSON; dispatches `JOIN`/`LEAVE`. Non-JSON and unknown types swallowed silently (`catch { /* ignore */ }`).
3. `ws.on('close')` → `cleanup(ws)`.

**`leave(ws, room)`** — removes socket from room Set; if Set becomes empty, deletes the room key from `rooms`.

**`toRoom(room, message)`** — serializes to JSON string **once**, iterates room's socket Set, sends only to `readyState === WebSocket.OPEN` sockets. Returns immediately if room doesn't exist (no error thrown).

**`toAll(message)`** — iterates `this.wss.clients` (ws library's built-in full client Set) and sends to every OPEN socket.

**Wire format**: All messages are `{ type: string, payload: unknown }`.

#### `shared/jobs/cron.ts` (121 lines)

Two `node-cron` jobs started via `startCronJobs()` inside the `server.listen()` callback (after port acquisition is confirmed).

**1. `runScoreRecompute` — schedule `*/5 * * * *`**

Single `Promise.all`:

- `db.select().from(tourists).where(eq(tourists.isActive, true))`
- `db.select().from(riskZones).where(eq(riskZones.active, true))`

Early-exits if `allTourists.length === 0`. For each tourist with non-null `currentLat/currentLng`:

- Starts at `score = 100`.
- Iterates all active zones. Skips zones without `centerLat/centerLng/radiusMeters`. Computes inline **Haversine** (`R = 6_371_000 m`, formula: `2R * asin(sqrt(a))`) between tourist and zone centre. If `dist <= radiusMeters`, deducts: `CRITICAL→-25`, `HIGH→-18`, `MEDIUM→-10`, `LOW/other→-5`.
- Inactivity: `minsAgo = (Date.now() - lastSeen.getTime()) / 60_000`. If `> 60` → `-15`; if `> 30` → `-5`.
- Clamps: `Math.max(0, Math.min(100, score))`.
- **Write-on-change only**: if `score !== tourist.safetyScore`, runs `db.update(tourists).set({ safetyScore: score, lastScoreUpdate: new Date() })` and fires `wsHub.toRoom('tourist:<id>', { type: 'SCORE_UPDATE', payload: { touristId, safetyScore, timestamp } })`.

This is a lightweight correction pass — it does NOT call the ML engine or external APIs. Full `buildMasterAggregator` runs only on explicit API calls.

**2. `runExpiredZoneCleanup` — schedule `*/15 * * * *`**

Query: `db.select({ id }).from(riskZones).where(and(eq(active, true), isNotNull(expiresAt), lt(expiresAt, now)))`. Skips if empty. Bulk update: single `UPDATE ... WHERE id IN (...)` call via `inArray`. Fires `wsHub.toRoom('admin', { type: 'ZONE_UPDATE', payload: { event: 'zones_expired', count } })`.

#### `shared/http/errors.ts`

Defines `HttpError` class (extends `Error`) with `status` code and `details` array. Thrown by all service/controller layers for typed HTTP errors.

#### `shared/http/result.ts`

Utility wrapping service responses in a consistent `{ok: true, data: ...}` envelope.

#### `shared/http/middleware/auth.ts`

- `requireAuth` — validates `Authorization: Bearer <jwt>` header, attaches `req.user = {id, role}`.
- `requireRole(role)` — factory that checks `req.user.role`, throws `403` if not matched.

#### `shared/http/middleware/error-handler.ts`

Global Express error handler. Returns `{ok: false, error: message, details}` with correct status code. Falls back to `500` for unknown errors.

#### `shared/http/middleware/rate-limit.ts`

Configures `express-rate-limit` with Redis store (`rate-limit-redis`) for distributed rate limiting. Applied globally.

#### `shared/http/middleware/validate.ts`

Generic Zod validation middleware factory: `validate(schema)` parses `req.body` and throws `400 HttpError` with Zod error details on failure.

#### `shared/logger/index.ts`

Exports the `pino` logger instance configured with `env.LOG_LEVEL`. Used by all modules for structured JSON logging.

---

### `backend/src/modules/`

Each module follows the layered pattern: **routes -> controller -> service -> repo**.

#### `modules/auth/`

| File                   | Purpose                                                                                                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `auth.routes.ts`     | Defines`/api/auth/register`, `/api/auth/login`, `/api/auth/me`, password reset routes. Applies `validate()` middleware.           |
| `auth.controller.ts` | Thin HTTP adapter. Calls`authService`. Also exports `verifyDigitalId` for `GET /api/admin/id/verify`.                               |
| `auth.service.ts`    | Hashes passwords with`bcryptjs` (cost 12), issues JWTs with `jsonwebtoken`, validates credentials, handles password reset token flow. |
| `auth.repo.ts`       | Drizzle queries on`tourists`: `findByEmail`, `createTourist`, `updateResetToken`, `updatePassword`.                             |
| `auth.schema.ts`     | Zod schemas:`RegisterBody`, `LoginBody`, `ResetPasswordBody`.                                                                       |

#### `modules/tourist/`

| File                      | Purpose                                                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `tourist.routes.ts`     | Self-service (`GET/PUT /api/tourists/me`) and admin routes (`GET /api/admin/tourists`, `POST /api/admin/tourists/:id/penalty`). |
| `tourist.controller.ts` | Handles`getMe`, `updateMe`, `listAll` (admin), `updatePenalty` (admin).                                                       |
| `tourist.service.ts`    | Profile updates, admin penalty application, generates`idHash` for digital ID / blockchain.                                          |
| `tourist.repo.ts`       | Drizzle queries:`findById`, `findAll`, `update`, `updatePenalty`.                                                             |
| `tourist.schema.ts`     | Zod schemas:`UpdateProfileBody`, `PenaltyBody`.                                                                                   |

#### `modules/alert/` — `alert.service.ts` (257 lines)

The most event-dense module. Three alert creation paths, each with distinct `alertType`, `priority`, `escalationLevel`, and broadcast behaviour.

**`ingestLocation(touristId, input: LocationUpdateInput)`** — called on every `POST /api/action/location`:

1. Fetches tourist via `authRepo.findById(touristId)`. Throws `AppError('NOT_FOUND')` if missing.
2. `detectAnomalies(tourist, lat, lng)` → `{ newSafetyScore, newlyEnteredZones[], inactivityMinutes }`.
3. `touristRepo.updateById()` — writes: `currentLat`, `currentLng`, `speed`, `heading`, `locationAccuracy`, `lastSeen = new Date()`, `safetyScore = newSafetyScore`, `lastScoreUpdate = new Date()`.
4. `alertRepo.appendLocationLog({ touristId, latitude, longitude, speed, heading, accuracy, safetyScoreAtTime })` — fire-and-forget (`.catch(() => undefined)` swallows errors).
5. If `newSafetyScore !== tourist.safetyScore` → `wsHub.toRoom('tourist:<id>', { type: 'SCORE_UPDATE', payload: { touristId, safetyScore, timestamp } })`.
6. For each zone in `newlyEnteredZones[]`: creates `alertType: 'RISK_ZONE'`, `priority: 'HIGH'` (for HIGH/CRITICAL zones) or `'MEDIUM'`. Message: `"Entered risk zone '<name>' [<level>]"`. `broadcastAlert()` → fires to both `admin` and `tourist:<id>` rooms simultaneously.
7. If `inactivityMinutes !== null` → creates `alertType: 'INACTIVITY'`, `priority: 'MEDIUM'`, `status: 'OPEN'`.
8. Returns `{ acknowledged: true, safetyScore: newSafetyScore }`.

**`createSos(touristId, input: SosInput)`**:

- Falls back to `tourist.currentLat/Lng` if `input.lat/lng` not provided.
- Alert: `alertType: 'SOS'`, `priority: 'CRITICAL'`, `status: 'OPEN'`, `escalationLevel: 3`.
- Auto-resolves `nearestStationId` via `policeRepo.findNearestActive(lat, lng)` — PostGIS nearest-station query.
- `broadcastAlert()` fires to `admin` + `tourist:<id>`.
- Returns `{ status: 'SOS Alert initiated. Emergency response notified.', alertId }`.

**`createPreAlert(touristId, input: PreAlertInput)`** — silent soft-SOS:

- `alertType: 'PRE_ALERT'`, `priority: 'MEDIUM'`, `status: 'PENDING'`, `preAlertTriggered: true`, `escalationLevel: 1`.
- Does NOT immediately page police. Monitoring mode only.

**`updateStatus(alertId, newStatus, adminId)`** — on resolution:

- `RESOLVED` or `DISMISSED`: sets `resolvedBy = adminId`, `resolvedAt = new Date()`, `responseTimeMs = Date.now() - alert.createdAt.getTime()` (stored in ms for analytics).
- `CANCELLED`: sets `cancelledAt = new Date()`.

**`assignUnit(alertId, unit)`** — writes `assignedUnit` string (police unit name/ID). Broadcasts to both rooms.

**`broadcastAlert(view: AlertView)`** (private helper) — always broadcasts to **both** `wsHub.toRoom('admin', { type: 'ALERT', payload: view })` AND `wsHub.toRoom('tourist:<id>', { type: 'ALERT', payload: view })` in the same call.

**`toView(alert: Alert): AlertView`** — strips internal DB fields. Normalises `createdAt` to ISO 8601 string.

| File                    | Role                                                                                                                                                                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `alert.routes.ts`     | `alertActionRouter` (tourist auth): `POST /api/action/location`, `/api/action/sos`, `/api/action/pre-alert`. `alertAdminRouter` (admin): `GET /api/admin/alerts`, `PATCH /:id/status`, `PATCH /:id/assign-unit`, `GET /:id/status`. |
| `alert.controller.ts` | Thin adapter — extracts`req.user.id` as `touristId`, delegates to `alertService`.                                                                                                                                                              |
| `alert.repo.ts`       | Methods:`create`, `findById`, `listByStatus({ statuses[], page, limit })`, `listAll`, `listByTourist(id)`, `update(id, patch)`, `appendLocationLog(input)`, `listActiveNear(lat, lng, radiusMeters)`.                                 |
| `alert.geofence.ts`   | `detectAnomalies(tourist, lat, lng)` — loads active risk zones from DB, intersects with tourist location, returns `newSafetyScore` and `newlyEnteredZones[]`.                                                                                  |
| `alert.schema.ts`     | `LocationUpdateInput`: `{ lat, lng, speed?, heading?, accuracy? }`. `SosInput`: `{ lat?, lng?, message?, media? }`. `PreAlertInput`: `{ lat?, lng? }`.                                                                                    |

#### `modules/risk-zone/`

| File                        | Purpose                                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `risk-zone.routes.ts`     | Public`GET /api/risk-zones`. Admin CRUD: `POST`, `PATCH /:id`, `DELETE /:id`.                                                             |
| `risk-zone.controller.ts` | On create/update/delete fires`ZONE_UPDATE` WebSocket event to `admin` room.                                                                   |
| `risk-zone.service.ts`    | Validates geometry, constructs PostGIS`geography` WKT from `centerLat/Lng/radius` or `polygonCoordinates`.                                  |
| `risk-zone.repo.ts`       | Drizzle + raw PostGIS SQL:`findAllActive` (GiST index), `create`, `update`, `deactivate`. Uses `ST_GeomFromText` for geography inserts. |
| `risk-zone.schema.ts`     | Zod schema:`CreateZoneBody` (shapeType: `circle`/`polygon`, riskLevel: `LOW/MEDIUM/HIGH/CRITICAL`).                                       |

#### `modules/safety/` — The Master Safety Aggregator

This is the most complex module (~700 lines across 6 files). Every authenticated location update and direct safety check flows through `buildMasterAggregator()`.

---

##### `safety.service.ts` (529 lines) — `buildMasterAggregator(input)`

**Input union type**: `SafetyEvaluateBody | SafetyCheckQuery`. Both carry `lat`, `lon`. `SafetyCheckQuery` adds `touristId`, `hour`, `gender`, `batteryPct?`, `networkType?`. `SafetyEvaluateBody` adds `local_hour`, `gender?`, `age?`, `medicalConditions?`.

**Step 0 — Tourist profile hydration** (if `touristId` present):
Calls `touristRepo.findById(touristId)`. Extracts `gender`, `dateOfBirth` (→ `age = currentYear - birthYear`), `medicalConditions[]`, `adminManualPenalty`. All fields default gracefully on DB error.

**Step 1 — Redis cache**:

- Key: `` `safety:${lat.toFixed(2)}:${lon.toFixed(2)}:h${localHour}:g${gender}` ``
- `snapToCell(lat, lon)` = `` `${lat.toFixed(2)}:${lon.toFixed(2)}` `` — 2-decimal precision = ~1.1 km grid cells.
- TTL: `300 s` (5 minutes — matches the frontend's auto-refresh interval).
- Cache hit: returns `{ ...parsed, cached: true }`. JSON parse errors fall through.

**Step 2 — ML Engine call**: `externalApiService.fetchMlBaseline(lat, lon, localHour)` — `axios.post` with hard-coded `timeout: 3000 ms`. Returns `{ status, ml_baseline, infrastructure, spatial_context }` or `{ status: 'OFFLINE' }` on error.

**Step 3 — Circuit Breaker** (when `status` is `OUT_OF_BOUNDS | OFFLINE | UNMAPPED_TERRAIN`):

- Fires `Promise.all([gatherContext(), fetchRealPOIs(lat, lon, 1500)])`.
- `fetchRealPOIs` queries the Overpass API at 1500 m radius for police/hospital/clinic, bar/pub/nightclub, and shops.
- Builds `Phase1Input` and calls `calculatePhase1Score()`.
- Result: `danger_index = (100 - phase1.overall) / 10`, `source: 'heuristic_fallback'`.
- Cached for 300 s and returned.

**Step 4 — Three parallel fetches** (main ML path):

| Fetch       | Redis Key                                       | TTL            | Source                                                               |
| ----------- | ----------------------------------------------- | -------------- | -------------------------------------------------------------------- |
| AQI         | `` `aqi:${lat.toFixed(2)}:${lon.toFixed(2)}` `` | 3600 s (1 hr)  | Open-Meteo`/air-quality?current=pm10,pm2_5,nitrogen_dioxide,ozone` |
| IMD warning | `` `imd:${district.toLowerCase().trim()}` ``    | 21600 s (6 hr) | `api.imd.gov.in/api/v1/districtwarning`                            |
| Context     | none (DB)                                       | —             | `gatherContext()`                                                  |

Null IMD responses are cached as the sentinel string `'__null__'` to prevent repeated failed auth attempts.

**Step 5 — Danger Index Composition** (lettered blocks):

| Block                         | Inputs                                           | Contribution to`dangerIndex`                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A — ML Baseline**    | `mlBaseline.predicted_score`                   | `(100 - predicted_score) / 10`, clamped 0–10                                                                                                                                                                      |
| **A — SHAP factors**   | `mlBaseline.shap_values` dict                  | `shapValue < -1.5` → risk factor pushed. `> 2.0` → safety boost pushed. Score = `min(100, abs(shapValue)*5)`                                                                                                 |
| **B — AQI**            | `pm2_5`, `pm10`, `ozone`                   | `pm25>100 or pm10>200 or ozone>150` → `+1.0` (Toxic). `pm25>60 or pm10>100 or ozone>100` → `+0.2` (Poor)                                                                                                   |
| **C — Infrastructure** | `infrastructure.socio_temporal_penalty_active` | `true` → `+1.5` ("Unlit Zone at Night")                                                                                                                                                                         |
| **D — IMD Weather**    | `imdData.Day1_Color`                           | `'3'` or `'4'` (Orange/Red) → `+1.0`. `'2'` (Yellow) → `+0.2`                                                                                                                                            |
| **Y — Telemetry**      | `batteryPct`, `networkType`                  | `battery < 15` AND (`dangerIndex >= 3` OR unlit night) → `+1.5`. `network === '2g'` or `'none'` → `+1.0`                                                                                               |
| **Z — Demographics**   | `gender`, `age`, `medicalConditions[]`     | Night 23:00–04:00 →`+1.0`. Female/NB in unlit night: `+2.0` (or `+1.0` if police ETA<600s). Respiratory + AQI elevated: `+3.0` (or `+1.5` if hospital ETA<300s). Age<18 or >60 + IMD warning → `+3.0` |
| **Z2 — Offsets**       | `localCtx.policeETASeconds/hospitalETASeconds` | Police ETA < 600 s →`-1.5`. Hospital ETA < 600 s → `-1.5`                                                                                                                                                      |
| **X — Admin override** | `adminManualPenalty` (DB field)                | `dangerIndex += adminManualPenalty` (direct addition)                                                                                                                                                              |

**Step 6 — Asymptotic curve** (when NOT in CRITICAL/HIGH zone):
If `dangerIndex > 7`: `dangerIndex = 7 + 3 * (1 - Math.exp(-(dangerIndex - 7) / 3))`. Softly caps near 10; prevents additive stacking from pinning score to 0 for non-physical-zone danger.

**Step 7 — Status resolution** (`resolveAggregatorStatus`):

- `>= 9` → `CRITICAL_DANGER` (downgraded to `DANGER` if not in physical CRITICAL/HIGH zone)
- `>= 6` → `DANGER`
- `>= 3` → `WARNING`
- `< 3` → `SAFE`

**Step 8 — Final output**: `safetyScore = Math.max(0, Math.round(100 - dangerIndex * 10))`. Full response fields: `danger_index`, `danger_score` (dangerIndex/10), `safety_score`, `overallScore`, `status`, `status_label`, `riskLabel`, `recommendation`, `prediction_confidence`, `confidence_reasons[]`, `spatial_context`, `risk_factors[]`, `ml_baseline`, `infrastructure`, `live_aqi`, `live_imd`, `source`, `cached`.

**Confidence Engine**: Starts at `1.0`. Deducts `-0.15` for `UNMAPPED_TERRAIN`, `-0.20` if IMD API unavailable.

**`IMD_WARNING_MAP`** (numeric codes from IMD API → human labels):
`'1'→'No Warning'`, `'2'→'Heavy Rain'`, `'3'→'Heavy Snow'`, `'4'→'Thunderstorm & Lightning'`, `'5'→'Hailstorm'`, `'6'→'Dust Storm'`, `'9'→'Heat Wave'`, `'15'→'Fog'`, `'16'→'Very Heavy Rain'`

---

##### `safety.phase1.ts` (398 lines) — `calculatePhase1Score(input: Phase1Input): Phase1Result`

Pure deterministic heuristic engine — no DB calls, no external APIs. Used as the ML fallback.

**`Phase1Input`** (16 fields): `currentHour`, `dayOfWeek`, `month`, `minutesToSunset`, `nearbyPlaceCount`, `safetyPlaceCount`, `riskyPlaceCount`, `openBusinessCount`, `policeETASeconds`, `hospitalETASeconds`, `inRiskZone`, `riskZoneLevel`, `activeAlertsNearby`, `historicalIncidents30d`, `networkType`, `weatherSeverity`, `airQualityIndex`.

**`Phase1Result`**: `{ overall: 0–100, status: 'safe'|'caution'|'danger', factors: Phase1Factor[], cappedBy: string|null, recommendation: string }`.

**15 scored factors** (weighted average formula: `sum(score * weight) / sum(weight)`):

| Factor ID           | Weight | Score Bands                                                                        |
| ------------------- | ------ | ---------------------------------------------------------------------------------- |
| `time_of_day`     | 0.10   | 08–18h=95, 18–20h=75, 20–22h=50, 22–02h=25, 02–05h=10, else=60                |
| `day_of_week`     | 0.03   | Fri/Sat night (21:00–04:00)=40, else=80                                           |
| `season`          | 0.05   | Jun–Sep=35 (Monsoon), Nov–Feb=65 (Winter fog), Mar–May=55 (Summer heat), Oct=80 |
| `daylight`        | 0.05   | >180 min=95, >60=75, >15=45, >0=25, after sunset=15                                |
| `risk_zone`       | 0.12   | None=95, LOW=65, MEDIUM=40, HIGH=10, CRITICAL=5                                    |
| `police_eta`      | 0.10   | <5 min=95, <10=80, <15=60, <30=35, else=10                                         |
| `hospital_eta`    | 0.08   | <10 min=95, <20=75, <40=50, <60=25, else=5                                         |
| `area_density`    | 0.08   | >20 places=90, >10=75, >5=55, >2=30, else=10                                       |
| `area_types`      | 0.07   | `50 + min(safetyCount×8, 30)`, minus `riskyCount×5` if night; clamped 0–100 |
| `open_businesses` | 0.05   | >10=90, >5=70, >2=45, >0=20, none=5                                                |
| `active_alerts`   | 0.08   | 0=95, ≤2=60, ≤5=30, else=10                                                      |
| `history`         | 0.07   | 0 incidents=95, ≤2=75, ≤5=50, ≤10=25, else=5                                    |
| `connectivity`    | 0.04   | wifi=95, 4g=90, 3g=65, 2g=35, none=5                                               |
| `weather`         | 0.05   | `100 - weatherSeverity`, clamped 0–100                                          |
| `air_quality`     | 0.03   | AQI≤50=95, ≤100=75, ≤150=50, ≤200=25, else=5                                   |

**Hard caps** (applied after weighted average):

- Inside HIGH/CRITICAL zone and `overall > 40` → cap to 40, `cappedBy = 'High Risk Zone'`.
- Inside MEDIUM zone and `overall > 65` → cap to 65.
- `activeAlertsNearby > 5` and `overall > 30` → cap to 30, `cappedBy = 'Multiple Active Alerts'`.
- `networkType === 'none'` and `overall > 50` → cap to 50, `cappedBy = 'No Network Coverage'`.

**Status thresholds**: `overall >= 80` → `safe`; `>= 50` → `caution`; `< 50` → `danger`.

**Recommendation logic**: finds the factor with the lowest raw score (worst condition), selects a context-specific message. E.g., `networkType=none` → "Move toward a populated area to regain phone signal"; `risk_zone=HIGH/CRITICAL` → "Leave this high-risk area as soon as safely possible"; `time_of_day` worst → "Find a well-lit, populated area or return to your accommodation."

**`computeMinutesToSunset(lat, lon, now: Date): number`**:
Uses solar declination formula: `decl = 23.45 * sin((2π/365) * (doy - 81))`. Hour angle: `acos(-tan(lat) * tan(decl))`. Sunset solar hour: `12 + HA/15`. Applies **Equation of Time** (`9.87*sin(2B) - 7.53*cos(B) - 1.5*sin(B)` minutes). Adjusts for longitude offset. Returns `(sunsetUTCHour - nowUTCHour) * 60` rounded. Polar day → `24*60`; polar night → `-60`.

**`estimateDriveSeconds(distanceMeters)`**: `avgSpeed = 30 km/h`, `routeFactor = 1.35` (road winding factor). Formula: `(distanceMeters × 1.35) / (30000/3600)`.

---

##### `safety.context.ts` (61 lines) — `gatherContext(lat, lng): SafetyContext`

Constants: `ZONE_RADIUS_KM = 2`, `ALERT_RADIUS_KM = 3`.

Four parallel DB queries:

1. `riskZoneRepo.nearby({ lat, lng, radiusKm: 2 })` — PostGIS `ST_DWithin`.
2. `policeRepo.findNearestActive(lat, lng)` — returns `{ distanceMeters, district }`.
3. `hospitalRepo.findNearestActive(lat, lng)` — returns `{ distanceMeters }`.
4. `alertRepo.listActiveNear(lat, lng, 3000)` — active alerts within 3 km radius.

Zone severity: `LEVEL_ORDER = { CRITICAL:4, HIGH:3, MEDIUM:2, LOW:1 }`. Picks worst (highest order) zone level. `inRiskZone = zonesNearby.length > 0`.

Default ETAs when no facility found: `policeETASeconds = 30 * 60` (30 min), `hospitalETASeconds = 60 * 60` (1 hr). `historicalIncidents30d` is always `0` — placeholder, not yet queried from DB.

`district` extracted from `nearestPolice?.district` — used as IMD API lookup key by the aggregator.

---

##### `external-api.service.ts` (209 lines)

**IMD OAuth token manager** (module-level singletons `imdJwtToken`, `imdTokenExpiresAt`):

- `getImdHeaders()` refreshes token if missing or expiring within 5 minutes (`< now + 300_000 ms`).
- Auth endpoint: `POST https://api.imd.gov.in/api/oauth/token.php` with `{ email, password }`. Stores `access_token` and `expires_in`.
- Returns `{ 'X-API-KEY': env.IMD_API_KEY, 'Authorization': 'Bearer <token>' }`.

**`fetchMlBaseline`**: `axios.post(ML_API_URL/safety/evaluate, { lat, lon, local_hour }, { timeout: 3000 })`. Returns `{ status: 'OFFLINE' }` on error.

**`fetchLiveAqi`**: `GET https://air-quality-api.open-meteo.com/v1/air-quality?...&current=pm10,pm2_5,nitrogen_dioxide,ozone` with `timeout: 3000`. Returns `response.data.current` or `{}`.

**`fetchLiveImdWarning`**: `GET https://api.imd.gov.in/api/v1/districtwarning` with `timeout: 4000`. Handles both `ImdWarningPayload[]` and `{ data: ImdWarningPayload[] }` response shapes. Case-insensitive district name match.

**`fetchRealPOIs(lat, lon, radiusMeters=1000)`**: Overpass QL with `[timeout:3]`. Queries: `amenity~police|hospital|clinic`, `amenity~bar|pub|nightclub`, `shop` nodes. Classifies elements and returns counts. `User-Agent: 'YatraXSafeTravelApp/1.0 (vedantlahane@gmail.com)'`.

---

##### `safety.routes.ts`

- `POST /api/v1/safety/check` — `requireAuth` middleware, `req.user.id` injected as `touristId` into the body. Uses `SafetyCheckQuery` schema.
- `POST /api/v1/safety/evaluate` — no auth. Uses `SafetyEvaluateBody` schema. For anonymous evaluation and testing.

Both routes call `safetyService.evaluate(input)` or `safetyService.check(input)`, which both delegate to `buildMasterAggregator()`.

#### `modules/police/`

| File                     | Purpose                                                                                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `police.routes.ts`     | `adminAuthRouter`: `POST /api/admin/login`, `POST /api/admin/register`. `policePublicRouter`: `GET /api/police-stations`. Admin CRUD for departments. |
| `police.controller.ts` | Admin auth (login/register), department CRUD.                                                                                                                   |
| `police.service.ts`    | Issues JWTs for police admins (`role: 'admin'`). Hashes passwords.                                                                                            |
| `police.repo.ts`       | Drizzle queries on`police_departments` including PostGIS proximity search.                                                                                    |
| `police.schema.ts`     | Zod schemas for admin login/register bodies.                                                                                                                    |

#### `modules/hospital/`

| File                       | Purpose                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------- |
| `hospital.routes.ts`     | Public:`GET /api/hospitals` (list, optional lat/lon/radius filter). Admin: CRUD. |
| `hospital.controller.ts` | List with proximity filter, admin CRUD.                                            |
| `hospital.service.ts`    | Proximity search using PostGIS.                                                    |
| `hospital.repo.ts`       | Drizzle queries with`ST_DWithin` for radius-based lookups.                       |
| `hospital.schema.ts`     | Zod schemas for create/update body.                                                |

#### `modules/notification/`

| File                           | Purpose                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `notification.routes.ts`     | `GET /api/notifications`, `PATCH /api/notifications/:id/read`. Protected by `requireAuth`.                         |
| `notification.controller.ts` | Fetches paginated notifications, marks as read.                                                                          |
| `notification.service.ts`    | Creates notification records. Called internally by`alert.service.ts` and `broadcast.service.ts` to fan out messages. |
| `notification.repo.ts`       | Drizzle queries on`notifications`.                                                                                     |
| `notification.schema.ts`     | Zod schemas.                                                                                                             |

#### `modules/advisory/`

| File                       | Purpose                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| `advisory.routes.ts`     | Public`GET /api/advisories`. Admin: `POST`, `PATCH /:id`, `DELETE /:id`.                |
| `advisory.controller.ts` | Advisory CRUD adapter.                                                                          |
| `advisory.service.ts`    | Creates/updates advisories. On create, fires`ADVISORY_UPDATE` WebSocket event to all clients. |
| `advisory.repo.ts`       | Drizzle queries on`travel_advisories`.                                                        |
| `advisory.schema.ts`     | Zod schema:`CreateAdvisoryBody` (title, body, severity, affectedArea, expiresAt).             |

#### `modules/broadcast/`

| File                        | Purpose                                                                                                                                                                                            |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `broadcast.routes.ts`     | `POST /api/admin/broadcast` — admin only.                                                                                                                                                       |
| `broadcast.controller.ts` | Calls`broadcastService.send()`.                                                                                                                                                                  |
| `broadcast.service.ts`    | Fans out a message: (1) bulk-inserts`notifications` records, (2) fires `BROADCAST` WebSocket event via `wsHub.toAll()` or `wsHub.toRoom()`. Supports `target: 'all'` or `'zone:<id>'`. |
| `broadcast.schema.ts`     | Zod schema:`BroadcastBody` (title, message, target, priority).                                                                                                                                   |

#### `modules/audit/`

| File                    | Purpose                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| `audit.routes.ts`     | `GET /api/admin/audit-logs` — admin only, filterable by actor/action/date.                                |
| `audit.controller.ts` | Fetches paginated audit log entries.                                                                         |
| (service/repo)          | `logAuditEvent()` called by other services (risk-zone, tourist penalty, advisory) to record admin actions. |

#### `modules/dashboard/`

| File                        | Purpose                                                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dashboard.routes.ts`     | Admin:`GET /api/admin/dashboard`. Tourist: `GET /api/dashboard`. Compat: `GET /api/tourist/*`.                                                            |
| `dashboard.controller.ts` | Delegates to`dashboardService`.                                                                                                                               |
| `dashboard.service.ts`    | Aggregates stats: admin view (total tourists, open alerts, active zones, recent activity); tourist view (safety score history, nearby POIs, active advisories). |

#### `modules/tourist-poi/`

| File                      | Purpose                                                                                             |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| `tourist-poi.routes.ts` | `GET /api/tourist-pois` — public, accepts `lat`, `lon`, `radiusKm`, `type` query params. |
| (controller/service/repo) | Queries`tourist_pois` with PostGIS `ST_DWithin`. Returns paginated GeoJSON-compatible results.  |

---

### `backend/src/` — Seed / Utility Scripts

| File                   | Purpose                                                                                                        |
| ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| `seed-osm.ts`        | Fetches Punjab POI data from the**Overpass API** (OpenStreetMap) and bulk-inserts into `tourist_pois`. |
| `import-osm-json.ts` | Reads from a pre-downloaded OSM JSON file and inserts into`tourist_pois`.                                    |
| `seed-admin.ts`      | Creates a default police admin account in`police_departments`.                                               |
| `seed-osm.ps1`       | PowerShell wrapper to run the OSM seeding scripts with env var injection.                                      |

---

## 6. `punjab/` — Geospatial ML Microservice

Production ML inference service deployed on Hugging Face Spaces (Dockerized, port 7860).

### `punjab/Dockerfile`

Multi-stage build. Copies requirements, installs Python deps (`geopandas`, `shap`, `scikit-learn`), copies source, exposes port 7860, runs `uvicorn main:app --host 0.0.0.0 --port 7860`.

### `punjab/requirements.txt`

Pinned versions: `fastapi==0.111.0`, `uvicorn==0.29.0`, `pandas==2.2.2`, `geopandas==0.14.4`, `shapely==2.0.4`, `pyarrow==16.1.0`, `scikit-learn==1.6.1`, `shap==0.45.1`, `numpy<2.0.0`.

### `punjab/main.py`

**The entire inference API in a single file.** On startup:

1. Loads `data/punjab_final_scored.parquet` into a `GeoDataFrame` (`base_gdf`) via GeoPandas. Keeps `shrid2`, `geometry`, `village_name`, `district_name`, and 5 feature columns.
2. De-duplicates on `shrid2` to get unique village polygons.
3. Pre-builds the **spatial index** (`base_gdf.sindex`) — all future lookups are O(log n).
4. Loads `rf_safety_regressor.pkl` (475 MB Random Forest) via `joblib`.
5. Initializes `shap.TreeExplainer(model)` for SHAP explanations.

**`POST /safety/evaluate`** — Input: `{lat: float, lon: float, local_hour: int}`:

- **Step 1**: Spatial index lookup (`sindex.intersection(point.bounds)`) + precise polygon containment. Returns `OUT_OF_BOUNDS` if outside Punjab.
- **Step 2**: Infrastructure context — `local_hour < 6 or >= 19` = nighttime; `viirs_annual_mean < 0.5` = unlit. Sets `socio_temporal_penalty_active`.
- **Step 3**: Runs `model.predict(features)`, then `explainer.shap_values()` for per-feature SHAP contributions.
- **Returns**: `{status, spatial_context: {village, district}, ml_baseline: {predicted_score, shap_base_value, shap_values}, infrastructure: {viirs_nightlight_score, is_unlit, is_night, socio_temporal_penalty_active}}`.

**Feature columns** (`FEATURE_COLS`):

- `pm25_mean` — Annual mean PM2.5 air quality
- `vcf_mean` — Vegetation continuous fields (forest cover %)
- `viirs_annual_mean` — Night-time light intensity (VIIRS satellite)
- `elevation_mean` — Terrain elevation (metres)
- `tri_mean` — Terrain ruggedness index

### `punjab/rf_safety_regressor.pkl` (475 MB, Git LFS)

The **production Random Forest** regressor. Predicts a continuous safety hazard score per geographic zone.

### `punjab/lgbm_safety_regressor.pkl` (5.3 MB, Git LFS)

Trained LightGBM model. Not currently served but available for A/B testing or as a lighter fallback.

### `punjab/xgb_safety_regressor.pkl` (8.1 MB, Git LFS)

Trained XGBoost model. Not currently served.

### `punjab/model_comparison.csv`

Compares RF, LightGBM, and XGBoost on test metrics (R2, RMSE, MAE). Justifies the Random Forest selection.

### `punjab/X_train.parquet`, `X_val.parquet`, `X_test.parquet`

Feature matrices for train/val/test splits. Stored for reproducibility.

### `punjab/y_train.parquet`, `y_val.parquet`, `y_test.parquet`

Target vectors (safety scores) for each split.

### `punjab/predictions_*.parquet`

Saved inference outputs per model on the test set. Used for offline comparison.

### `punjab/test_ml_model.py`

Unit test script. Loads the model and test parquet, runs predictions, validates output shapes and value ranges.

### `punjab/data/punjab_final_scored.parquet` (63 MB, Git LFS)

The **master geospatial dataset**. Each row is a Punjab village polygon with pre-computed geographic features and the target safety score. Loaded at startup into `base_gdf`.

### `punjab/data/punjab_lof_anomalies.parquet` / `punjab_lof_anomalies2.parquet`

Anomaly detection outputs (Local Outlier Factor) from the training pipeline. Used during data cleaning.

### `punjab/src/config.py`

Configuration constants for the Punjab service: model path, data path, feature column names.

### `punjab/src/step_01a_ingest_macro.py`

Data ingestion script from the training pipeline. Reads raw macro-level geospatial data (rasters, shapefiles) and merges into the Punjab master dataset.

### `punjab/context.md`

Punjab service-specific documentation (shorter, service-scoped doc).

---

## 7. `frontend/` — React 19 PWA

### Root Config Files

#### `frontend/package.json`

**Key dependencies**: `react@19`, `react-router@7`, `@tanstack/react-query@5`, `zustand@5`, `axios`, `zod`, `leaflet@1.9` + `react-leaflet@5` + `mapbox-gl@3`, `rbush@4` + `@turf/*`, `socket.io-client@4`, `motion@12` (Framer Motion), `recharts@3`, `shadcn@4` + `@radix-ui/*`, `tailwindcss@4`, `i18next` + `react-i18next`, `lucide-react`, `react-hook-form@7` + `@hookform/resolvers`, `date-fns`, `idb-keyval`, `qrcode.react`, `embla-carousel-react`, `vaul`, `sonner`, `@dnd-kit/*`, `@nivo/radar`, `@simplewebauthn/browser`.

**Dev**: `vite@7`, `typescript~5.9`, `vite-plugin-pwa@1`, `@vitejs/plugin-react` with `babel-plugin-react-compiler`.

#### `frontend/vite.config.ts`

- `@vitejs/plugin-react` with React Compiler enabled.
- `vite-plugin-pwa` for service worker + Web App Manifest.
- Dev server proxy: `/api` -> backend URL.

#### `frontend/index.html`

Shell HTML. References `src/main.tsx`. Has PWA manifest link and theme-color meta.

#### `frontend/tsconfig.app.json`

TypeScript config: path alias `@` -> `./src`, strict mode, React JSX transform.

#### `frontend/vercel.json`

Vercel SPA config: rewrites all routes to `index.html`.

#### `frontend/components.json`

Shadcn/ui configuration (aliases, style, component paths).

#### `frontend/.env.production`

Sets `VITE_BACKEND_NODE_URL` to the production backend URL.

---

### `frontend/src/main.tsx`

App bootstrap. Wraps in: `React.StrictMode`, `QueryClientProvider` (TanStack Query), `BrowserRouter` (React Router v7), `ThemeProvider` (next-themes), `Toaster` (Sonner). Registers PWA service worker, initializes `i18next`.

### `frontend/src/App.tsx`

Root router. Defines top-level routes: `/` (tourist app), `/admin` (police admin). Wraps in layout components.

### `frontend/src/index.css`

Global CSS design system (20KB). CSS custom properties for: HSL-based color palette (emerald/amber/crimson safety themes), dark mode variables, typography scale, animation keyframes, glassmorphism utilities, Tailwind base layer customizations.

---

### `frontend/src/lib/`

#### `lib/api/client.ts`

Central **Axios** instance. Reads `VITE_BACKEND_NODE_URL` (falls back to empty string for Vite dev proxy). Response interceptor normalizes errors. Generic `request<T>()` function: auto-injects JWT Bearer token from `session.ts`, distinguishes admin vs tourist routes, unwraps `{ok, data}` response envelope.

#### `lib/api/auth.ts`

Auth API functions: `registerTourist()`, `loginTourist()`, `loginAdmin()`, `getMe()`, `updateProfile()`.

#### `lib/api/public.ts`

Public API functions (no auth): `getRiskZones()`, `getPoliceStations()`, `getHospitals()`, `getTouristPOIs()`, `getAdvisories()`, `getSafetyCheck()`.

#### `lib/api/tourist.ts`

Tourist-authenticated API functions: `updateLocation()`, `triggerSOS()`, `getNotifications()`, `markNotificationRead()`, `getDashboard()`.

#### `lib/api/admin.ts`

Admin-authenticated API functions: full CRUD for risk zones, alerts (resolve/cancel), tourists (list, penalty), hospitals, police, advisories, broadcast, audit logs, dashboard stats.

#### `lib/api/notifications.ts`

Notification-specific API helpers.

#### `lib/api/websocket.ts`

WebSocket client wrapper. Handles connection lifecycle, reconnection backoff, room JOIN/LEAVE messages, and typed message dispatching. Exports `useWebSocket()` and `useWebSocketRoom()` hooks.

#### `lib/api/types.ts`

Shared TypeScript interfaces matching backend API shapes: `Tourist`, `RiskZone`, `Alert`, `Notification`, `Advisory`, `PoliceStation`, `Hospital`, `TouristPOI`, `SafetyCheckResponse`, `DashboardStats`.

#### `lib/api/index.ts`

Re-exports all API functions.

#### `lib/session.ts` (134 lines)

Session management using React's `useSyncExternalStore` for concurrent-mode safety — no Context API, no prop drilling.

**Storage keys:**

- Tourist persistent: `'YatraXSession'` in `localStorage` (survives tab close).
- Tourist ephemeral: `'YatraXSession:temp'` in `sessionStorage` (cleared on tab close — "remember me" off).
- Admin: `'YatraXAdminSession'` in `localStorage` only (always persisted).

**Module-level in-memory caches**: `cachedSession: TouristSession | null` and `cachedAdminSession: AdminSession | null`. Avoids redundant `JSON.parse` on every render cycle.

**`getSession()`**: Checks in-memory cache → `localStorage` → `sessionStorage` (fallback chain). Returns `null` in SSR environments (`typeof window === 'undefined'`).

**`saveSession(session, { persist = true })`**:

- `persist=true` → `localStorage.setItem(STORAGE_KEY, JSON.stringify(session))` + removes sessionStorage key.
- `persist=false` → `sessionStorage.setItem(SESSION_STORAGE_KEY, ...)` + removes localStorage key.
- Calls `emitChange()` → notifies all entries in the `listeners: Set<() => void>`.

**`subscribeSession(listener)` / `subscribeAdminSession(listener)`**: Add/remove functions from their respective `Set`. Returned unsubscribe function is the cleanup for `useSyncExternalStore`.

**`useSession()`**: `return useSyncExternalStore(subscribeSession, getSession, getSession)` — third arg (server snapshot) also `getSession`, returning `null` in SSR.

**Type shapes:**

- `TouristSession`: `{ touristId: string, token?: string, name?: string, email?: string, idHash?: string }` (token optional — set after login).
- `AdminSession`: `{ adminId: string, token: string, name: string, email: string, departmentCode: string, city: string, district: string, state: string }` (all required — admin panel always requires full identity).

#### `lib/geofence.ts` — `GeofenceEngine` (105 lines)

Client-side geofencing. Runs entirely in the browser — zero network latency. Called on every GPS position update.

**`ZoneBBox` interface**: `{ minX: number, minY: number, maxX: number, maxY: number, zone: RiskZone }` — RBush uses Cartesian convention where X=longitude, Y=latitude.

**Constructor** — bulk-loads the entire zone list into the R-tree using `tree.load(items)` (more efficient than sequential inserts):

- **Polygon zones**: Iterates `zone.polygonCoordinates: [lat, lng][]`, finds min/max lat/lng → tight axis-aligned bounding box.
- **Circle zones**: Flat-earth approximation. `latDelta = radiusMeters / 111320`. `lngDelta = radiusMeters / (111320 * cos(centerLat * π / 180))` — correctly accounts for longitude compression at higher latitudes (Punjab is at ~31°N, so `cos(31°) ≈ 0.857`, meaning 1° longitude ≈ 95 km, not 111 km).

**`findIntersectingZones(lat, lng): RiskZone[]`** — two-phase:

1. **R-Tree phase**: `tree.search({ minX: lng, minY: lat, maxX: lng, maxY: lat })` — degenerate bounding box (a point query) returns all zones whose bbox contains the point. O(log n) amortised.
2. **Exact geometry phase** per candidate:
   - **Polygon**: Remaps `[lat, lng]` → `[lng, lat]` (Turf.js uses GeoJSON `[longitude, latitude]` order). Ensures the ring is closed: if `coords[0] !== coords[last]`, pushes a copy of `coords[0]`. Requires `coords.length >= 4` (3 unique vertices + closing vertex). Calls `booleanPointInPolygon(pt, turfPolygon([coords]))`. Geometry construction errors are caught and `console.error`'d.
   - **Circle**: `distance(pt, center, { units: 'meters' })` — Turf's haversine over WGS84. Checks `distMeters <= zone.radiusMeters`.

#### `lib/geo.ts`

Pure geometry utilities: haversine distance (WGS84), bearing calculation, coordinate string formatting (DMS notation for display).

#### `lib/sos.ts`

SOS-related constants and helpers: message templates per `sosType` (`MEDICAL`, `SAFETY`, `ACCIDENT`, `CUSTOM`), type identifiers for the SOS API request body.

#### `lib/utils.ts`

Shadcn's `cn()` utility: `twMerge(clsx(...inputs))` — merges Tailwind class strings while deduplicating conflicting utilities.

#### `lib/constants/`

App-wide constants: API endpoint path strings, map config (Punjab centre coordinates: lat ~31.1°N, lng ~75.3°E; default zoom 8), safety score thresholds (`0–33 = Crimson/CRITICAL`, `34–66 = Amber/WARNING`, `67–100 = Emerald/SAFE`), WebSocket event name string constants (`WS_SCORE_UPDATE`, `WS_ZONE_ALERT`, etc.).

#### `lib/store/app-state.ts`

**Zustand store** for ephemeral runtime state (no persistence):

- `safetyScore: number` — current score, updated by WebSocket `SCORE_UPDATE` events and location ingestion responses.
- `activeZones: RiskZone[]` — zones currently intersecting tourist's position, updated by `ZONE_ALERT` events.
- `currentLocation: { lat, lng, accuracy }` — last known GPS position.
- `wsConnected: boolean` — WebSocket connection status for the connectivity indicator.
- `isSOSActive: boolean` — whether an unresolved SOS alert exists for the current tourist.

#### `lib/store/user-prefs.ts`

**Zustand store** with `idb-keyval` persistence (IndexedDB). Fields: `language: string` (i18next locale code), `darkMode: boolean`, `locationTracking: boolean` (controls whether GPS is polled), `notificationsEnabled: boolean`. Persisted across sessions without using localStorage (avoids quota issues with large datasets).

#### `lib/store/haptics.ts`

Wraps `web-haptics` for vibration feedback: `vibrateOnSOS()` (intense pattern), `vibrateOnZoneEntry()` (short double pulse), `vibrateOnScoreDrop()` (single long pulse). Falls back silently if the Vibration API is unavailable.

#### `lib/theme/`

Maps safety score ranges to theme tokens: `67–100` → `emerald` (green, `hsla(160, 84%, 39%)`), `34–66` → `amber` (yellow, `hsla(43, 96%, 56%)`), `0–33` → `crimson` (red, `hsla(0, 79%, 50%)`). Provides both CSS class names and raw HSL color values for use in canvas/chart contexts.

#### `lib/utils/`

`formatDistance(metres: number): string` — formats to "X m" or "X.X km". `formatSpeed(kmh: number): string`. `formatRelativeTime(date: Date): string` — wraps `date-fns formatDistanceToNow`.

---

### `frontend/src/components/`

#### `components/PullToRefresh.tsx`

Mobile pull-to-refresh gesture using `@use-gesture/react`. Triggers a refresh callback when pulled past a distance threshold.

#### `components/shared/`

Shared UI components: `LoadingSpinner`, `ErrorBoundary`, `EmptyState`, `StatusBadge`, `SafetyScorePill`.

#### `components/sos/`

SOS button and confirmation dialog. Handles haptic feedback, countdown timer before SOS fires, and active SOS indicator.

#### `components/ui/`

Shadcn/Radix UI primitive wrappers: `Button`, `Dialog`, `DropdownMenu`, `Input`, `Label`, `Select`, `Tabs`, `Switch`, `ScrollArea`, `Avatar`, `Separator`, `Slot`, and more.

---

### `frontend/src/pages/user/`

#### `pages/user/auth/`

Tourist auth flows: `Login.tsx` (email/password), `Register.tsx` (multi-step with passport, phone, emergency contact), `ForgotPassword.tsx`.

#### `pages/user/onboarding/`

First-run experience: location permission request, profile setup, emergency contact entry, digital ID generation.

#### `pages/user/home/`

The main tourist dashboard:

- Live **Safety Score** radial gauge (react-circular-progressbar) with emerald/amber/crimson theming.
- Active risk zone alerts.
- Live weather and AQI summary.
- Quick-action buttons (SOS, Map, Advisories).
- Nearby POI cards.
- Pull-to-refresh.
- Connects to WebSocket room `tourist:<id>` for real-time `SCORE_UPDATE` and `ZONE_ALERT` events.

#### `pages/user/map/`

Interactive map page. Uses **Leaflet** + `react-leaflet` (primary) and **Mapbox GL** (vector tiles). Renders:

- Tourist's current GPS position with accuracy circle.
- Active risk zones as colored circles/polygons (CRITICAL=red, HIGH=orange, MEDIUM=yellow, LOW=green).
- Police station and hospital markers.
- POI markers.
- Runs `GeofenceEngine.findIntersectingZones()` on every GPS update.

Key sub-files:

- `map/types.ts` — Types for `RiskZone`, `MapMarker`, `GeofenceAlert`.
- `map/index.tsx` — Main map component (15KB).

#### `pages/user/ID/`

Digital ID card. Renders tourist profile as a scannable **QR code** (qrcode.react) encoding `idHash` for police verification.

#### `pages/user/settings/`

Settings: language selector (i18next), dark/light mode, notification prefs, account management, emergency contact editor.

---

### `frontend/src/pages/admin/`

#### `pages/admin/index.tsx`

Police Admin Panel (15KB). Tabbed interface:

- **Overview**: KPI cards (tourists, open alerts, active zones), live alert feed, recent audit entries.
- **Tourists**: TanStack Table of all tourists with safety scores, location, last seen. Admin sets manual penalty.
- **Risk Zones**: CRUD with map zone picker (draw circle/polygon).
- **Alerts**: Live SOS alert management. Resolve/cancel, assign police unit, view tourist location.
- **Advisories**: Create/edit/delete travel advisories.
- **Broadcast**: Send messages to all tourists or by zone.
- **Audit Log**: Filterable admin action log.
- **Hospitals/Police**: CRUD for facility records.

#### `pages/admin/types.ts`

Admin-specific TypeScript types: `AdminDashboardStats`, `AdminAlert`, `AdminTourist`.

#### `pages/admin/hooks/`

TanStack Query hooks: `useAdminDashboard()`, `useAdminAlerts()`, `useAdminTourists()`, etc.

#### `pages/admin/components/`

`AlertTable`, `TouristTable`, `RiskZoneManager`, `ZoneMapPicker`, `BroadcastForm`.

#### `pages/admin/dialogs/`

`ResolveAlertDialog`, `SetPenaltyDialog`, `CreateAdvisoryDialog`, `CreateZoneDialog`.

#### `pages/admin/sections/`

Section components for each admin panel tab.

---

### `frontend/src/layout/` / `frontend/src/layouts/`

- `TouristLayout` — Bottom tab navigation, PWA safe area insets.
- `AdminLayout` — Sidebar navigation (desktop).
- `AuthLayout` — Centered card for login/register.

---

## 8. `yatrax-ml/` — ML Training Pipeline

Full offline training pipeline that produced model artifacts in `punjab/`. Runs locally or in Colab/VM — not deployed.

### Root Files

- `pipeline.py` — Orchestrates the full training pipeline end-to-end.
- `requirements.txt` — Heavier deps including `lightgbm`, `xgboost`, `plotly`, `shap`, `torch`.
- `extract_code.py` — Extracts code snippets from the code dump file.
- `verify_gpu.py` — Checks CUDA/GPU availability before training.
- `yatrax_ml_complete_code.txt` — Full pipeline source code dump (521KB).

### `yatrax-ml/app/` — Modular Inference App (v2, not yet in production)

| File                      | Purpose                                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app/__init__.py`       | Marks as Python package, exports version.                                                                                                                           |
| `app/main.py`           | FastAPI app factory with lifespan events (model loading on startup).                                                                                                |
| `app/config.py`         | Pydantic settings: model path, data path, port, feature columns.                                                                                                    |
| `app/schemas.py`        | Pydantic models:`LocationRequest`, `EvaluationResponse`, `MLBaseline`, `InfrastructureContext`.                                                             |
| `app/model_registry.py` | `ModelRegistry` — loads/caches model artifacts via `joblib`, initializes SHAP explainer, supports multiple model versions.                                     |
| `app/grid_lookup.py`    | `GridLookup` — GeoDataFrame spatial index wrapper. `find_zone(lat, lon)` returns matching polygon + features. More testable than monolithic `main.py`.       |
| `app/inference.py`      | `InferenceEngine` (24KB) — full inference pipeline: spatial lookup -> features -> prediction -> SHAP -> infrastructure context -> response. Fully unit-testable. |

### `yatrax-ml/` Subdirectories

| Directory       | Purpose                                                                    |
| --------------- | -------------------------------------------------------------------------- |
| `config/`     | YAML/JSON training hyperparameter configs                                  |
| `data/`       | Raw and processed training data (gitignored)                               |
| `features/`   | Feature engineering: PM2.5, VIIRS, elevation/TRI at village-polygon level  |
| `ingestion/`  | Data ingestion: GEE raster exports, SRTM DEM, shapefile loading            |
| `models/`     | Saved model artifacts from training runs                                   |
| `pipeline/`   | Modular pipeline steps (ingest -> features -> train -> evaluate -> export) |
| `processing/` | Raster-to-vector zonal stats, reprojection, imputation                     |
| `training/`   | RF, LightGBM, XGBoost training + hyperparameter tuning                     |
| `lib/`        | Shared training utilities                                                  |

---

## 9. Deployment Architecture

| Service             | Recommended Hosting   | Key Config                                                                                                    |
| ------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Frontend**  | Vercel                | `vercel.json` SPA rewrite. `VITE_BACKEND_NODE_URL` env var.                                               |
| **Backend**   | Render / Railway      | `trust proxy 1`. Requires `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `ML_API_URL`, `IMD_API_KEY`. |
| **Punjab ML** | Hugging Face Spaces   | Dockerized. Port 7860. Git LFS required for`.pkl` and `.parquet` files.                                   |
| **Database**  | Supabase / Neon       | Enable PostGIS extension. Run`supabase-setup.sql` on provisioning.                                          |
| **Cache**     | Upstash / Redis Cloud | Standard Redis protocol. Rate limiting + safety score caching.                                                |

---

## 10. Security Model

| Concern                    | Implementation                                                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Authentication**   | JWT Bearer tokens (HS256), signed with`JWT_SECRET` (>=32 chars), 7-day expiry.                                                                             |
| **Password storage** | `bcryptjs` with cost factor 12.                                                                                                                            |
| **Admin separation** | Separate`police_departments` table and login flow. Same JWT structure but `role: 'admin'`. `requireRole('admin')` middleware on all admin routes.      |
| **Rate limiting**    | `express-rate-limit` with Redis backend, globally applied. Proxy trust for Cloudflare headers.                                                             |
| **Input validation** | All bodies validated with Zod schemas. 100KB body limit.                                                                                                     |
| **Security headers** | `helmet` globally (CSP, HSTS, X-Frame-Options, etc.).                                                                                                      |
| **CORS**             | Configurable via`CORS_ORIGIN` env var.                                                                                                                     |
| **Digital ID**       | Tourist's passport hash stored as`idHash`. QR code encodes `idHash` for police scan verification. `blockchain_logs` provides an immutable audit trail. |

---

## 11. WebSocket Event Reference

| Event Type          | Direction        | Payload                                  | Target Room              |
| ------------------- | ---------------- | ---------------------------------------- | ------------------------ |
| `SCORE_UPDATE`    | Server -> Client | `{touristId, safetyScore, timestamp}`  | `tourist:<id>`         |
| `ZONE_ALERT`      | Server -> Client | `{touristId, zone: RiskZone}`          | `tourist:<id>`         |
| `SOS_ALERT`       | Server -> Client | `{alert: Alert}`                       | `admin`                |
| `ZONE_UPDATE`     | Server -> Client | `{event, count}`                       | `admin`                |
| `ADVISORY_UPDATE` | Server -> Client | `{advisory}`                           | all clients              |
| `BROADCAST`       | Server -> Client | `{title, message, priority}`           | `all` or `zone:<id>` |
| `JOIN`            | Client -> Server | `{type: "JOIN", room: "tourist:<id>"}` | —                       |
| `LEAVE`           | Client -> Server | `{type: "LEAVE", room: "..."}`         | —                       |
