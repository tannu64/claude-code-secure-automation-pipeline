# Multi-System Connectors — API Adapters for Seamless Integration

**API Connectors | Service Adapters | OAuth Integration | Multi-Platform Data Sync**

---

## Overview

Every external system speaks a different language — different auth methods, data formats, rate limits, and error codes. This module covers the **connector/adapter layer** that abstracts these differences behind a **unified interface**, making it simple to add new integrations without rewriting core logic.

---

## Connector Architecture

```
┌─────────────────────────────────────────────────────────┐
│                CONNECTOR LAYER                           │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  UNIFIED INTERFACE                                │   │
│  │                                                   │   │
│  │  create()  read()  update()  delete()  search()  │   │
│  │  webhook_handler()  bulk_sync()  health_check()  │   │
│  └──────────────────────┬───────────────────────────┘   │
│                         │                                │
│         ┌───────────────┼───────────────┐               │
│         │               │               │               │
│    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐          │
│    │HubSpot  │    │ Stripe  │    │SendGrid │   ...    │
│    │Connector│    │Connector│    │Connector│          │
│    │         │    │         │    │         │          │
│    │- Auth   │    │- Auth   │    │- Auth   │          │
│    │- Map    │    │- Map    │    │- Map    │          │
│    │- Rate   │    │- Rate   │    │- Rate   │          │
│    │- Error  │    │- Error  │    │- Error  │          │
│    └─────────┘    └─────────┘    └─────────┘          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Connector Components

| Component | Purpose | Details |
|---|---|---|
| **Auth Handler** | Manage authentication per service | OAuth 2.0, API keys, JWT, basic auth |
| **Data Mapper** | Transform between internal and external schemas | Field mapping, type conversion, defaults |
| **Rate Limiter** | Respect per-service API limits | Token bucket, sliding window, queue |
| **Error Translator** | Normalize errors from different APIs | Map vendor errors to standard error codes |
| **Health Monitor** | Track connector availability | Periodic pings, latency tracking |
| **Cache Layer** | Reduce redundant API calls | TTL-based caching, conditional requests (ETag) |

---

## Authentication Patterns by Service

| Service | Auth Method | Token Refresh | Notes |
|---|---|---|---|
| **HubSpot** | OAuth 2.0 | Auto-refresh | Scoped access tokens |
| **Salesforce** | OAuth 2.0 | Auto-refresh | Instance-specific URLs |
| **Stripe** | API key (secret) | N/A | Key scoping (restricted keys) |
| **SendGrid** | API key (bearer) | N/A | Scoped by permission level |
| **Twilio** | Account SID + Auth Token | N/A | Sub-account isolation |
| **Slack** | OAuth 2.0 (Bot token) | Auto-refresh | Workspace-scoped |
| **Google APIs** | OAuth 2.0 + Service Account | Auto-refresh | Scope-based consent |
| **Jira** | OAuth 2.0 / API token | Auto-refresh | Cloud vs Server auth differs |

---

## Data Mapping Strategy

```
┌────────────────────────────────────────────────────────┐
│  EXTERNAL SYSTEM DATA          INTERNAL DATA MODEL      │
│                                                         │
│  HubSpot Contact:              Contact:                 │
│  {                             {                        │
│    "firstname": "Jane"    ──▶    "first_name": "Jane"  │
│    "lastname": "Doe"      ──▶    "last_name": "Doe"   │
│    "email": "j@co.com"   ──▶    "email": "j@co.com"  │
│    "hs_lead_status": "NEW"──▶    "status": "new"      │
│    "createdate": 17...    ──▶    "created_at": ISO8601│
│  }                             }                        │
│                                                         │
│  Transformations:                                       │
│  - Field name remapping (camelCase → snake_case)        │
│  - Date format conversion (Unix → ISO 8601)            │
│  - Enum normalization ("NEW" → "new")                  │
│  - Null handling (missing fields → defaults)           │
│  - Nested object flattening                            │
│                                                         │
└────────────────────────────────────────────────────────┘
```

---

## Adding a New Connector

```
Step 1: Study the API docs
    │    - Auth method, rate limits, data model
    ▼
Step 2: Implement auth handler
    │    - Token acquisition, refresh, storage
    ▼
Step 3: Build data mapper
    │    - Map external schema to internal model
    ▼
Step 4: Implement CRUD operations
    │    - create, read, update, delete, search
    ▼
Step 5: Add webhook handler (if supported)
    │    - Signature verification, event parsing
    ▼
Step 6: Configure rate limiter
    │    - Per-endpoint limits, retry-after handling
    ▼
Step 7: Write tests
    │    - Unit tests (mocked), integration tests (sandbox)
    ▼
Step 8: Document and deploy
```

---

## Hire Me

**Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`API Connectors` `Service Adapters` `OAuth Integration` `Multi-System Sync` `HubSpot API` `Stripe Integration` `Data Mapping` `API Adapter Pattern` `Webhook Handler` `Rate Limiting` `API Integration Expert` `AI Agent Developer`
