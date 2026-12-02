# <Feature> – API Spec

Contract level: what callers send and receive, and what the API guarantees. No implementation code. If an OpenAPI file exists, it is canonical: link it here and keep this page as the readable summary.

## Metadata
- Project:
- Feature:
- Status:
- Owner:
- Related PRD:
- OpenAPI / source of truth:
- Last reviewed:

## Overview
| Method | Path | Purpose | Auth | Idempotent |
|---|---|---|---|---|

## <METHOD> <path>
Purpose in one line.

**Request**
| Field | Type | Required | Rules / notes |
|---|---|---|---|

**Response (success)**
| Field | Type | Notes |
|---|---|---|

**Errors**
| Status | Code | When | Caller should |
|---|---|---|---|

**Guarantees**
- Idempotency: key name and how long it is remembered, or "not idempotent".
- Rate limit:
- Timeout the caller should use:
- Side effects (events, emails, stock changes):

**Example** (short, only the fields that matter)
```json
{}
```

Repeat the section per endpoint.

## Webhooks / events (if any)
| Event | Trigger | Payload summary | Delivery (at-least-once?) | Consumer must |
|---|---|---|---|---|

## Conventions
- Auth method and required scopes or roles:
- Versioning and compatibility rules:
- Pagination, sorting, filtering:
- Money and time formats (e.g. integer minor units, ISO 8601 with timezone):

## Open questions
