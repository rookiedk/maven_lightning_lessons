# Maven Lightning Lessons — API User Stories

> **Note on Authentication:** Per ICP requirements, all endpoints are publicly accessible without authentication.
>
> **Note on IDs:** Lightning Lesson and Instructor resources use slug IDs, not UUIDs, consistent with Maven platform conventions.

---

## Resource: Lightning Lessons

### US-1 — Search and filter Lightning Lessons

**As a** PM, **I want to** search and filter Lightning Lessons by topic, format, date range, category, and instructor, **so that** I can surface relevant lessons without manually browsing Maven.

`GET /lessons`

| Parameter | Type | Description |
|---|---|---|
| `q` | string | Full-text search on lesson title |
| `format` | enum: `watch` \| `live` | Filter by lesson format |
| `category` | enum: `ai` \| `product` \| `engineering` \| `design` \| `marketing` \| `leadership` \| `founders` \| `more` | Filter by category |
| `instructor_id` | slug string | Filter by Instructor slug ID |
| `scheduled_after` | ISO 8601 datetime | Return Live lessons starting on or after this datetime |
| `scheduled_before` | ISO 8601 datetime | Return Live lessons starting on or before this datetime |
| `added_since` | ISO 8601 datetime | Return only lessons added since this datetime — use for polling to detect new lessons without receiving email notifications |
| `offset` | integer | Pagination offset (default: 0) |
| `limit` | integer | Pagination page size (default: 20, max: 100) |

---

### US-2 — Get a specific Lightning Lesson

**As a** PM, **I want to** retrieve full metadata for a specific Lightning Lesson by its ID, **so that** I can import it into my personal tracker or LLM context.

`GET /lessons/{id}`

| Parameter | Type | Description |
|---|---|---|
| `id` | slug string (path) | The Lightning Lesson slug ID — example: `mastering-claude-cowork` |

---

## Resource: Instructors

### US-3 — Discover and search Instructors

**As a** PM, **I want to** list and search Instructors by name, **so that** I can identify trusted experts and retrieve their ID to use as a filter in lesson searches.

`GET /instructors`

| Parameter | Type | Description |
|---|---|---|
| `q` | string | Full-text search on instructor name |
| `offset` | integer | Pagination offset (default: 0) |
| `limit` | integer | Pagination page size (default: 20, max: 100) |

---

### US-4 — Get a specific Instructor

**As a** PM, **I want to** retrieve the full profile of a specific Instructor by their ID, **so that** I can verify their background before committing to follow their lessons.

`GET /instructors/{id}`

| Parameter | Type | Description |
|---|---|---|
| `id` | slug string (path) | The Instructor slug ID — example: `hamelhusain` |

---

### US-5 — Get all Lightning Lessons by a specific Instructor

**As a** PM, **I want to** list all Lightning Lessons taught by a specific Instructor, **so that** I can follow experts I trust across all of their sessions.

`GET /instructors/{id}/lessons`

| Parameter | Type | Description |
|---|---|---|
| `id` | slug string (path) | The Instructor slug ID |
| `format` | enum: `watch` \| `live` | Filter by lesson format |
| `category` | enum: `ai` \| `product` \| `engineering` \| `design` \| `marketing` \| `leadership` \| `founders` \| `more` | Filter by category |
| `scheduled_after` | ISO 8601 datetime | Return Live lessons starting on or after this datetime |
| `scheduled_before` | ISO 8601 datetime | Return Live lessons starting on or before this datetime |
| `offset` | integer | Pagination offset (default: 0) |
| `limit` | integer | Pagination page size (default: 20, max: 100) |

---
