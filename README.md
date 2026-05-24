# Maven Lightning Lessons API

A public API for discovering free Lightning Lessons on [Maven.com](https://maven.com).

Designed for learners, Product Managers, and developers who want to automate discovery, build personal trackers, or integrate Maven data into LLM workflows via Model Context Protocol (MCP).

All endpoints are publicly accessible without authentication.

---

## Current State: API Design Prototype

The API contract is fully designed and live as a mock. Real Maven data is not yet connected.

| Artifact | Status |
|---|---|
| Domain model | ✅ `Maven-Lightning-Lessons-domain.md` |
| ICP research & use cases | ✅ `Maven-Lightning-Lessons-ICP-research.md` |
| API user stories | ✅ `Maven-Lightning-Lessons-user-stories.md` |
| OpenAPI 3.1 spec | ✅ `openapi.yaml` |
| Live mock server | ✅ Mockbin (see below) |
| Server with real Maven data | ❌ Not yet built |

---

## Mock Server

All 5 endpoints are live and return sample data:

```
Base URL: https://3229505658ea4439ae46e3839f30c212-oas.api.mockbin.io
```

| Method | Path | Description |
|---|---|---|
| GET | `/lessons` | List and search Lightning Lessons |
| GET | `/lessons/{id}` | Get a specific Lightning Lesson |
| GET | `/instructors` | List and search Instructors |
| GET | `/instructors/{id}` | Get a specific Instructor |
| GET | `/instructors/{id}/lessons` | Get all lessons by an Instructor |

### Example calls

```
GET https://3229505658ea4439ae46e3839f30c212-oas.api.mockbin.io/lessons
GET https://3229505658ea4439ae46e3839f30c212-oas.api.mockbin.io/lessons?format=live
GET https://3229505658ea4439ae46e3839f30c212-oas.api.mockbin.io/instructors
GET https://3229505658ea4439ae46e3839f30c212-oas.api.mockbin.io/instructors/hamelhusain/lessons
```

---

## API Design Notes

- **Slug IDs** — Lightning Lesson and Instructor resources use human-readable slug IDs, not UUIDs
- **Polling** — Use the `added_since` query parameter on `GET /lessons` to poll for newly published lessons as an alternative to Maven's email notifications
- **Dates** — All datetimes use ISO 8601 format (RFC 3339)
- **Errors** — All error responses follow RFC 9457 Problem Details format
- **Rate limiting** — `X-RateLimit-Limit` and `X-RateLimit-Remaining` headers on all responses

---

## Maven Internal Data Source (Discovered)

Maven's website is built with Next.js and serves lesson data as clean JSON via its internal data API:

```
GET https://maven.com/_next/data/{buildId}/index.json
```

The `buildId` is a hash that changes on every Maven deployment. It is extracted at runtime by fetching `https://maven.com` and parsing the `buildId` field from the `<script id="__NEXT_DATA__">` tag embedded in the HTML.

The lesson data lives at `pageProps.data.trendingFreeItems` and contains **3,249 lessons across 136 pages**.

### Maven field → API field mapping

| Maven field | API field | Notes |
|---|---|---|
| `item_id` | `id` | Integer |
| `slug` | `slug` | 6-char hex (e.g. `6f5db3`); used in `landingPageUrl` as `/free-lessons/{slug}` |
| `title` | `title` | |
| `duration_minutes` | `duration` | |
| `start_datetime` | `scheduledDate` | Non-null for live lessons |
| `signup_count` | `signupCount` | Publicly available ✅ |
| `instructors[].name` | `instructors[].name` | No instructor ID in Maven's data |
| `instructors[].image_url` | `instructors[].imageUrl` | |

### Known gaps vs. OpenAPI spec

| Feature | Status | Notes |
|---|---|---|
| `category` filter | ❌ Not in Maven payload | Not returned by `trendingFreeItems` |
| `GET /instructors` with ID | ⚠️ Partial | No instructor ID in Maven data; derived by deduping names across lessons |
| `added_since` polling | ⚠️ Needs local cache | Maven has no `created_at`; requires a SQLite store to track when lessons first appeared |

### Chosen server stack

**Python + FastAPI**, structured as 3 files:

```
server/
├── requirements.txt   ← fastapi, uvicorn, httpx
├── maven.py           ← fetches Maven data, extracts buildId, transforms fields
└── main.py            ← defines the 5 API endpoints, applies filters and pagination
```

---

## Next Steps to Build a Functional Prototype

### ✅ Step 1 — Discover Maven's data source _(done)_
Maven uses a Next.js internal API. Lesson data is available at `/_next/data/{buildId}/index.json` under `pageProps.data.trendingFreeItems`. The `buildId` is extracted from the homepage HTML at runtime. No HTML scraping needed.

### ⬅️ Milestone — Resume here next session
**Build the server.** All decisions are made. Stack is Python + FastAPI. Data source is confirmed. Field mapping is documented above. The next action is to create `server/requirements.txt`, `server/maven.py`, and `server/main.py`.

### Step 2 — Build the server
Stack: **Python + FastAPI**, 3 files under `server/`:

```
server/
├── requirements.txt   ← fastapi, uvicorn, httpx
├── maven.py           ← fetches Maven data, extracts buildId, transforms fields
└── main.py            ← defines the 5 API endpoints, applies filters and pagination
```

Run locally with:
```
pip install -r requirements.txt
uvicorn main:app --reload
```

### Step 3 — Add CORS headers
Add `Access-Control-Allow-Origin: *` to all responses so the UI (and Swagger UI) can call the API from a browser without errors.

### Step 4 — Deploy the server
Deploy `server/` to [Render](https://render.com) (free tier). Update the `servers` section in `openapi.yaml` to point at the live URL.

### Step 5 — Build the UI
A plain HTML/JS/CSS site under `ui/` — no framework, no build step:

```
ui/
├── index.html   ← layout and lesson cards
├── style.css    ← look and feel
└── app.js       ← fetch() calls to the API, renders results
```

Features: search box (`?q=`), format toggle (`?format=live|watch`), lesson cards (title, duration, instructors, date, signup count, link), pagination.

Deploy `ui/` to [Replit](https://replit.com) or [Netlify](https://netlify.com) (both free) — drag, drop, done.

### Step 6 — Connect to an LLM via MCP
Once the server is deployed, expose the API as an MCP tool so it can be queried with natural language — e.g. _"show me all live AI lessons in the next two weeks"_.
