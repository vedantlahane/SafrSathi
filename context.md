# YatraX — Global Context Document

> This document serves as the **authoritative, file-by-file architectural reference** for the entire YatraX ecosystem. Every file in every service is catalogued here with its exact implementation behaviour, constants, Redis key schemas, algorithm weights, data flows, and inter-service dependencies. Content is derived from direct source inspection — **not** approximated from filenames.

---

## 1. Ecosystem Overview

YatraX is a comprehensive **AI-powered tourist safety platform** for Punjab, India. It delivers real-time risk assessment, geofencing, SOS alerts, and emergency response capabilities to tourists and police administrators.

The system is composed of **three active services**:

| Service | Tech Stack | Hosting |
|---|---|---|
| `frontend/` | React 19, TypeScript 5.9, Vite 7, Tailwind CSS 4, PWA | Vercel |
| `backend/` | Node.js ≥24, Express 5, Drizzle ORM, PostgreSQL/PostGIS, Redis | Render / Railway |
| `punjab/` | Python 3.10, FastAPI, scikit-learn, SHAP, GeoPandas | Hugging Face Spaces |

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

| File | Purpose |
|---|---|
| `README.md` | Public-facing project summary and quick-start guide |
| `.gitignore` | Ignores `node_modules`, `dist`, `.env`, `*.pkl` (non-LFS), log files |
| `.gitattributes` | Marks `*.pkl` and `*.parquet` as Git LFS tracked objects |
| `context.md` | **This file** — the master architectural reference |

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

### `backend/src/server.ts`
**Entry point.** Creates the raw `node:http` server, builds the Express app via `buildApp()`, attaches the `WsHub` WebSocket server to the same HTTP port, starts cron jobs, listens on `env.PORT`. Handles `SIGINT`/`SIGTERM` with a 10-second graceful shutdown timeout.

### `backend/src/app.ts`
**Express application factory.** Applies global middleware: `helmet` (security headers), `cors` (from `env.CORS_ORIGIN`), `express.json` (100kb limit), `pino-http` (request logging). Mounts all 20+ route groups. Registers the global `errorHandler` last.

**Complete route map:**

| Path | Module | Auth |
|---|---|---|
| `GET /api/health` | inline | public |
| `POST /api/auth/register` | auth | public |
| `POST /api/auth/login` | auth | public |
| `GET /api/admin/id/verify` | auth | admin |
| `GET/PUT /api/tourists/me` | tourist | tourist JWT |
| `GET /api/admin/tourists` | tourist | admin |
| `POST /api/action/location` | alert | tourist JWT |
| `POST /api/action/sos` | alert | tourist JWT |
| `GET /api/admin/alerts` | alert | admin |
| `GET /api/risk-zones` | risk-zone | public |
| `POST /api/admin/risk-zones` | risk-zone | admin |
| `POST /api/v1/safety/check` | safety | tourist JWT |
| `POST /api/v1/safety/evaluate` | safety | public |
| `GET /api/police-stations` | police | public |
| `GET /api/admin/police` | police | admin |
| `GET /api/hospitals` | hospital | public |
| `GET /api/admin/hospitals` | hospital | admin |
| `GET /api/tourist-pois` | tourist-poi | public |
| `GET /api/notifications` | notification | tourist JWT |
| `GET /api/advisories` | advisory | public |
| `POST /api/admin/advisories` | advisory | admin |
| `POST /api/admin/broadcast` | broadcast | admin |
| `GET /api/admin/audit-logs` | audit | admin |
| `GET /api/admin/dashboard` | dashboard | admin |
| `GET /api/dashboard` | dashboard | tourist JWT |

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

| Table | PK Type | Key Columns | Spatial Index |
|---|---|---|---|
| `tourists` | `uuid` | `email`, `passportNumber`, `passwordHash`, `safetyScore`, `adminManualPenalty`, `currentLat/Lng`, `lastSeen`, `idHash`, medical arrays | — |
| `risk_zones` | `bigserial` | `shapeType`, `centerLat/Lng`, `radiusMeters`, `polygonCoordinates (jsonb)`, `geom`, `riskLevel`, `active`, `expiresAt` | GiST on `geom`, B-tree on `active` |
| `police_departments` | `uuid` | `email`, `departmentCode`, `latitude/longitude`, `geom`, `city/district/state`, `jurisdictionRadiusKm`, `isActive` | GiST on `geom` |
| `hospitals` | `bigserial` | `latitude/longitude`, `geom`, `type`, `tier`, `emergency`, `specialties[]`, `bedCapacity`, `ambulanceAvailable` | GiST on `geom` |
| `alerts` | `bigserial` | `touristId (FK)`, `alertType`, `priority`, `status`, `latitude/longitude`, `geom`, `nearestStationId`, `resolvedBy`, `escalationLevel` | GiST on `geom` |
| `tourist_location_logs` | `bigserial` | `touristId (FK)`, `latitude/longitude`, `geom`, `speed`, `heading`, `accuracy`, `safetyScoreAtTime` | GiST on `geom` |
| `notifications` | `bigserial` | `touristId (FK)`, `title`, `message`, `type` (system/alert/broadcast/advisory), `priority`, `read`, `broadcastTarget` | — |
| `travel_advisories` | `bigserial` | `title`, `body`, `severity` (INFO/WARNING/CRITICAL), `affectedArea`, `active`, `expiresAt`, `createdBy (FK police)` | — |
| `audit_logs` | `bigserial` | `actor`, `actorType`, `action`, `targetCollection`, `targetId`, `changes (jsonb)`, `ipAddress` | — |
| `blockchain_logs` | `bigserial` | `touristId (FK)`, `dataHash`, `transactionId`, `status` | — |
| `tourist_pois` | `bigserial` | `osmId`, `name`, `type` (gurudwara/temple/mosque/fort/museum/hotel/...), `latitude/longitude`, `geom`, `city/district/state` | GiST on `geom` |

#### `shared/db/migrations/`
SQL migration files generated by `drizzle-kit generate`. Applied via `drizzle-kit migrate`.

#### `shared/cache/redis.ts`
Initializes **ioredis** client from `env.REDIS_URL`. Exports the `redis` singleton used by `safety.service.ts` for score caching and by rate-limiting middleware.

#### `shared/ws/hub.ts`
**`WsHub` class** — room-based WebSocket pub/sub hub using the native `ws` library.
- `attach(server, path='/ws-connect')` — binds `WebSocketServer` to the shared HTTP server.
- Maintains `rooms: Map<roomId, Set<WebSocket>>` and `clientRooms: Map<WebSocket, Set<roomId>>`.
- Clients send `{type: "JOIN", room: "tourist:<id>"}` or `{type: "LEAVE", room: "..."}` to subscribe.
- `toRoom(room, message)` — broadcasts JSON to all open sockets in a room.
- `toAll(message)` — broadcasts to every connected socket.
- `cleanup(ws)` — auto-removes client from all rooms on disconnect.
- **Room conventions**: `tourist:<touristId>` for individual updates, `admin` for admin panel broadcasts.
- Exported singleton: `wsHub`.

#### `shared/jobs/cron.ts`
Two **node-cron** jobs started via `startCronJobs()` on server boot:

**1. Score Recompute** (`*/5 * * * *` — every 5 minutes):
- Fetches all active tourists and active risk zones from DB in parallel.
- For each tourist with a known location, computes zone proximity using in-memory **Haversine distance**.
- Zone penalties: `CRITICAL=-25`, `HIGH=-18`, `MEDIUM=-10`, `LOW=-5`.
- Inactivity penalties: `>60 min ago=-15`, `>30 min ago=-5`.
- Only writes to DB and fires `SCORE_UPDATE` WebSocket event if the score actually changed.

**2. Expired Zone Cleanup** (`*/15 * * * *` — every 15 minutes):
- Finds all active risk zones past their `expiresAt` timestamp.
- Bulk-marks them inactive.
- Fires `ZONE_UPDATE` to the `admin` WebSocket room.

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

| File | Purpose |
|---|---|
| `auth.routes.ts` | Defines `/api/auth/register`, `/api/auth/login`, `/api/auth/me`, password reset routes. Applies `validate()` middleware. |
| `auth.controller.ts` | Thin HTTP adapter. Calls `authService`. Also exports `verifyDigitalId` for `GET /api/admin/id/verify`. |
| `auth.service.ts` | Hashes passwords with `bcryptjs` (cost 12), issues JWTs with `jsonwebtoken`, validates credentials, handles password reset token flow. |
| `auth.repo.ts` | Drizzle queries on `tourists`: `findByEmail`, `createTourist`, `updateResetToken`, `updatePassword`. |
| `auth.schema.ts` | Zod schemas: `RegisterBody`, `LoginBody`, `ResetPasswordBody`. |

#### `modules/tourist/`

| File | Purpose |
|---|---|
| `tourist.routes.ts` | Self-service (`GET/PUT /api/tourists/me`) and admin routes (`GET /api/admin/tourists`, `POST /api/admin/tourists/:id/penalty`). |
| `tourist.controller.ts` | Handles `getMe`, `updateMe`, `listAll` (admin), `updatePenalty` (admin). |
| `tourist.service.ts` | Profile updates, admin penalty application, generates `idHash` for digital ID / blockchain. |
| `tourist.repo.ts` | Drizzle queries: `findById`, `findAll`, `update`, `updatePenalty`. |
| `tourist.schema.ts` | Zod schemas: `UpdateProfileBody`, `PenaltyBody`. |

#### `modules/alert/`

| File | Purpose |
|---|---|
| `alert.routes.ts` | `alertActionRouter`: `POST /api/action/location`, `POST /api/action/sos`. `alertAdminRouter`: `GET /api/admin/alerts`, `PATCH /:id/resolve`, `PATCH /:id/cancel`. |
| `alert.controller.ts` | Handles location update (triggers safety re-evaluation), SOS creation, admin alert management. |
| `alert.service.ts` | Creates SOS `alerts` records, updates `tourist.currentLat/Lng/lastSeen`, calls safety re-evaluation, fires `SOS_ALERT` + `SCORE_UPDATE` WebSocket events, logs to `tourist_location_logs`, finds nearest police station via PostGIS. |
| `alert.repo.ts` | Drizzle queries: `createAlert`, `findOpenByTourist`, `findAll` (with joins), `updateAlertStatus`. |
| `alert.geofence.ts` | Server-side geofence check — verifies if a tourist's location intersects a risk zone server-side, without relying on the client. |
| `alert.schema.ts` | Zod schemas: `LocationUpdateBody`, `SosBody`, `ResolveBody`. |

#### `modules/risk-zone/`

| File | Purpose |
|---|---|
| `risk-zone.routes.ts` | Public `GET /api/risk-zones`. Admin CRUD: `POST`, `PATCH /:id`, `DELETE /:id`. |
| `risk-zone.controller.ts` | On create/update/delete fires `ZONE_UPDATE` WebSocket event to `admin` room. |
| `risk-zone.service.ts` | Validates geometry, constructs PostGIS `geography` WKT from `centerLat/Lng/radius` or `polygonCoordinates`. |
| `risk-zone.repo.ts` | Drizzle + raw PostGIS SQL: `findAllActive` (GiST index), `create`, `update`, `deactivate`. Uses `ST_GeomFromText` for geography inserts. |
| `risk-zone.schema.ts` | Zod schema: `CreateZoneBody` (shapeType: `circle`/`polygon`, riskLevel: `LOW/MEDIUM/HIGH/CRITICAL`). |

#### `modules/safety/` — The Master Safety Aggregator

| File | Purpose |
|---|---|
| `safety.routes.ts` | `POST /api/v1/safety/check` (authenticated tourist). `POST /api/v1/safety/evaluate` (anonymous, for testing). |
| `safety.controller.ts` | Validates input, calls `buildMasterAggregator()`, returns aggregated response. |
| `safety.service.ts` | **Core aggregator.** `buildMasterAggregator(input)` runs all data sources in parallel: ML engine call via `axios` (cached in Redis keyed by `safety:<lat2>:<lon2>` using 2-decimal `snapToCell` grid snapping), Open-Meteo AQI, IMD weather warning, `gatherContext()`. Combines results. Maps `dangerIndex` (0-10) to `safetyScore` (0-100) and label (`SAFE / WARNING / DANGER / CRITICAL_DANGER`). `IMD_WARNING_MAP` translates numeric IMD codes. |
| `safety.phase1.ts` | **Heuristic scoring rules.** `calculatePhase1Score(input)` applies deterministic penalties: nighttime travel, solo female traveler, senior age (>65), severe medical conditions, approaching sunset, high-speed movement. Also exports `computeMinutesToSunset()`. |
| `safety.context.ts` | `gatherContext(lat, lon)` fetches in parallel: nearest police station distance (`ST_DWithin`), nearest hospital distance, count of active risk zones within 5km, active travel advisories. Returns structured `SafetyContext`. |
| `external-api.service.ts` | Wraps **Open-Meteo** (AQI: `pm2_5`, `pm10`) and **IMD** (weather warnings) calls. Returns `null` on error so the aggregator continues without external data. |
| `safety.schema.ts` | Zod schemas: `SafetyCheckQuery`, `SafetyEvaluateBody`. |

#### `modules/police/`

| File | Purpose |
|---|---|
| `police.routes.ts` | `adminAuthRouter`: `POST /api/admin/login`, `POST /api/admin/register`. `policePublicRouter`: `GET /api/police-stations`. Admin CRUD for departments. |
| `police.controller.ts` | Admin auth (login/register), department CRUD. |
| `police.service.ts` | Issues JWTs for police admins (`role: 'admin'`). Hashes passwords. |
| `police.repo.ts` | Drizzle queries on `police_departments` including PostGIS proximity search. |
| `police.schema.ts` | Zod schemas for admin login/register bodies. |

#### `modules/hospital/`

| File | Purpose |
|---|---|
| `hospital.routes.ts` | Public: `GET /api/hospitals` (list, optional lat/lon/radius filter). Admin: CRUD. |
| `hospital.controller.ts` | List with proximity filter, admin CRUD. |
| `hospital.service.ts` | Proximity search using PostGIS. |
| `hospital.repo.ts` | Drizzle queries with `ST_DWithin` for radius-based lookups. |
| `hospital.schema.ts` | Zod schemas for create/update body. |

#### `modules/notification/`

| File | Purpose |
|---|---|
| `notification.routes.ts` | `GET /api/notifications`, `PATCH /api/notifications/:id/read`. Protected by `requireAuth`. |
| `notification.controller.ts` | Fetches paginated notifications, marks as read. |
| `notification.service.ts` | Creates notification records. Called internally by `alert.service.ts` and `broadcast.service.ts` to fan out messages. |
| `notification.repo.ts` | Drizzle queries on `notifications`. |
| `notification.schema.ts` | Zod schemas. |

#### `modules/advisory/`

| File | Purpose |
|---|---|
| `advisory.routes.ts` | Public `GET /api/advisories`. Admin: `POST`, `PATCH /:id`, `DELETE /:id`. |
| `advisory.controller.ts` | Advisory CRUD adapter. |
| `advisory.service.ts` | Creates/updates advisories. On create, fires `ADVISORY_UPDATE` WebSocket event to all clients. |
| `advisory.repo.ts` | Drizzle queries on `travel_advisories`. |
| `advisory.schema.ts` | Zod schema: `CreateAdvisoryBody` (title, body, severity, affectedArea, expiresAt). |

#### `modules/broadcast/`

| File | Purpose |
|---|---|
| `broadcast.routes.ts` | `POST /api/admin/broadcast` — admin only. |
| `broadcast.controller.ts` | Calls `broadcastService.send()`. |
| `broadcast.service.ts` | Fans out a message: (1) bulk-inserts `notifications` records, (2) fires `BROADCAST` WebSocket event via `wsHub.toAll()` or `wsHub.toRoom()`. Supports `target: 'all'` or `'zone:<id>'`. |
| `broadcast.schema.ts` | Zod schema: `BroadcastBody` (title, message, target, priority). |

#### `modules/audit/`

| File | Purpose |
|---|---|
| `audit.routes.ts` | `GET /api/admin/audit-logs` — admin only, filterable by actor/action/date. |
| `audit.controller.ts` | Fetches paginated audit log entries. |
| (service/repo) | `logAuditEvent()` called by other services (risk-zone, tourist penalty, advisory) to record admin actions. |

#### `modules/dashboard/`

| File | Purpose |
|---|---|
| `dashboard.routes.ts` | Admin: `GET /api/admin/dashboard`. Tourist: `GET /api/dashboard`. Compat: `GET /api/tourist/*`. |
| `dashboard.controller.ts` | Delegates to `dashboardService`. |
| `dashboard.service.ts` | Aggregates stats: admin view (total tourists, open alerts, active zones, recent activity); tourist view (safety score history, nearby POIs, active advisories). |

#### `modules/tourist-poi/`

| File | Purpose |
|---|---|
| `tourist-poi.routes.ts` | `GET /api/tourist-pois` — public, accepts `lat`, `lon`, `radiusKm`, `type` query params. |
| (controller/service/repo) | Queries `tourist_pois` with PostGIS `ST_DWithin`. Returns paginated GeoJSON-compatible results. |

---

### `backend/src/` — Seed / Utility Scripts

| File | Purpose |
|---|---|
| `seed-osm.ts` | Fetches Punjab POI data from the **Overpass API** (OpenStreetMap) and bulk-inserts into `tourist_pois`. |
| `import-osm-json.ts` | Reads from a pre-downloaded OSM JSON file and inserts into `tourist_pois`. |
| `seed-admin.ts` | Creates a default police admin account in `police_departments`. |
| `seed-osm.ps1` | PowerShell wrapper to run the OSM seeding scripts with env var injection. |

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

#### `lib/session.ts`
**Session management** using `useSyncExternalStore` (concurrent-mode safe). Two separate sessions:
- **Tourist** (`YatraXSession` in `localStorage` / `YatraXSession:temp` in `sessionStorage`): `touristId`, `token`, `name`, `email`, `idHash`.
- **Admin** (`YatraXAdminSession` in `localStorage`): `adminId`, `token`, `name`, `email`, `departmentCode`, `city`, `district`, `state`.

Exports: `getSession()`, `saveSession(session, {persist})`, `clearSession()`, `useSession()`, `getAdminSession()`, `saveAdminSession()`, `clearAdminSession()`, `useAdminSession()`.

#### `lib/geofence.ts`
**`GeofenceEngine` class** — client-side geofencing, zero network latency.
- Constructor builds an **RBush** spatial index from `RiskZone[]` array.
- `findIntersectingZones(lat, lng)` — two-phase: (1) R-Tree bounding box query, (2) exact geometry with **Turf.js** (`booleanPointInPolygon` for polygons, `distance()` for circles).
- Used on the tourist map page to fire instant zone entry alerts on every GPS update.

#### `lib/geo.ts`
Pure geometry utilities: haversine distance, bearing calculation, coordinate formatting.

#### `lib/sos.ts`
SOS-related constants and helpers (message templates, SOS type identifiers).

#### `lib/utils.ts`
Shadcn's `cn()` utility (tailwind-merge + clsx).

#### `lib/constants/`
App-wide constants: API endpoint strings, map config (initial Punjab center, zoom levels), safety score thresholds (0-33=Crimson, 34-66=Amber, 67-100=Emerald), WebSocket event name strings.

#### `lib/store/app-state.ts`
**Zustand store** for global runtime state: `safetyScore`, `activeZones`, `currentLocation`, `wsConnected`, `isSOSActive`. Updated by WebSocket events and location callbacks.

#### `lib/store/user-prefs.ts`
**Zustand store** for user preferences persisted to **IndexedDB** via `idb-keyval`: `language`, `darkMode`, `locationTracking`, `notificationsEnabled`.

#### `lib/store/haptics.ts`
Wraps `web-haptics` for vibration feedback on SOS activation, zone entry, and safety score drops.

#### `lib/store/index.ts`
Re-exports all stores.

#### `lib/theme/`
Maps safety score (0-100) to visual themes (`emerald` / `amber` / `crimson`) with CSS class names and color values.

#### `lib/utils/`
Date/time formatting (`date-fns`), distance/speed number formatting.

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

| File | Purpose |
|---|---|
| `app/__init__.py` | Marks as Python package, exports version. |
| `app/main.py` | FastAPI app factory with lifespan events (model loading on startup). |
| `app/config.py` | Pydantic settings: model path, data path, port, feature columns. |
| `app/schemas.py` | Pydantic models: `LocationRequest`, `EvaluationResponse`, `MLBaseline`, `InfrastructureContext`. |
| `app/model_registry.py` | `ModelRegistry` — loads/caches model artifacts via `joblib`, initializes SHAP explainer, supports multiple model versions. |
| `app/grid_lookup.py` | `GridLookup` — GeoDataFrame spatial index wrapper. `find_zone(lat, lon)` returns matching polygon + features. More testable than monolithic `main.py`. |
| `app/inference.py` | `InferenceEngine` (24KB) — full inference pipeline: spatial lookup -> features -> prediction -> SHAP -> infrastructure context -> response. Fully unit-testable. |

### `yatrax-ml/` Subdirectories

| Directory | Purpose |
|---|---|
| `config/` | YAML/JSON training hyperparameter configs |
| `data/` | Raw and processed training data (gitignored) |
| `features/` | Feature engineering: PM2.5, VIIRS, elevation/TRI at village-polygon level |
| `ingestion/` | Data ingestion: GEE raster exports, SRTM DEM, shapefile loading |
| `models/` | Saved model artifacts from training runs |
| `pipeline/` | Modular pipeline steps (ingest -> features -> train -> evaluate -> export) |
| `processing/` | Raster-to-vector zonal stats, reprojection, imputation |
| `training/` | RF, LightGBM, XGBoost training + hyperparameter tuning |
| `lib/` | Shared training utilities |

---

## 9. Deployment Architecture

| Service | Recommended Hosting | Key Config |
|---|---|---|
| **Frontend** | Vercel | `vercel.json` SPA rewrite. `VITE_BACKEND_NODE_URL` env var. |
| **Backend** | Render / Railway | `trust proxy 1`. Requires `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `ML_API_URL`, `IMD_API_KEY`. |
| **Punjab ML** | Hugging Face Spaces | Dockerized. Port 7860. Git LFS required for `.pkl` and `.parquet` files. |
| **Database** | Supabase / Neon | Enable PostGIS extension. Run `supabase-setup.sql` on provisioning. |
| **Cache** | Upstash / Redis Cloud | Standard Redis protocol. Rate limiting + safety score caching. |

---

## 10. Security Model

| Concern | Implementation |
|---|---|
| **Authentication** | JWT Bearer tokens (HS256), signed with `JWT_SECRET` (>=32 chars), 7-day expiry. |
| **Password storage** | `bcryptjs` with cost factor 12. |
| **Admin separation** | Separate `police_departments` table and login flow. Same JWT structure but `role: 'admin'`. `requireRole('admin')` middleware on all admin routes. |
| **Rate limiting** | `express-rate-limit` with Redis backend, globally applied. Proxy trust for Cloudflare headers. |
| **Input validation** | All bodies validated with Zod schemas. 100KB body limit. |
| **Security headers** | `helmet` globally (CSP, HSTS, X-Frame-Options, etc.). |
| **CORS** | Configurable via `CORS_ORIGIN` env var. |
| **Digital ID** | Tourist's passport hash stored as `idHash`. QR code encodes `idHash` for police scan verification. `blockchain_logs` provides an immutable audit trail. |

---

## 11. WebSocket Event Reference

| Event Type | Direction | Payload | Target Room |
|---|---|---|---|
| `SCORE_UPDATE` | Server -> Client | `{touristId, safetyScore, timestamp}` | `tourist:<id>` |
| `ZONE_ALERT` | Server -> Client | `{touristId, zone: RiskZone}` | `tourist:<id>` |
| `SOS_ALERT` | Server -> Client | `{alert: Alert}` | `admin` |
| `ZONE_UPDATE` | Server -> Client | `{event, count}` | `admin` |
| `ADVISORY_UPDATE` | Server -> Client | `{advisory}` | all clients |
| `BROADCAST` | Server -> Client | `{title, message, priority}` | `all` or `zone:<id>` |
| `JOIN` | Client -> Server | `{type: "JOIN", room: "tourist:<id>"}` | — |
| `LEAVE` | Client -> Server | `{type: "LEAVE", room: "..."}` | — |
