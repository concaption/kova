# Kova API Specification

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [Overview](#1-overview)
2. [Authentication Endpoints](#2-authentication-endpoints)
3. [License Key Endpoints](#3-license-key-endpoints)
4. [API Key Endpoints](#4-api-key-endpoints)
5. [Jobs Endpoints](#5-jobs-endpoints)
6. [Companies Endpoints](#6-companies-endpoints)
7. [Candidates Endpoints](#7-candidates-endpoints)
8. [Applications Endpoints](#8-applications-endpoints)
9. [Messages Endpoints](#9-messages-endpoints)
10. [Interviews Endpoints](#10-interviews-endpoints)
11. [Board Sync Endpoints](#11-board-sync-endpoints)
12. [Analytics Endpoints](#12-analytics-endpoints)
13. [Webhooks Endpoints](#13-webhooks-endpoints)
14. [Admin Endpoints](#14-admin-endpoints)
15. [Workspace Endpoints](#15-workspace-endpoints)
16. [Pagination](#16-pagination)
17. [Rate Limiting](#17-rate-limiting)
18. [Webhook Event Payloads](#18-webhook-event-payloads)
19. [OpenAPI Metadata](#19-openapi-metadata)

---

# 1. Overview

## 1.1 Base URL

```
Production:  https://api.kova.sh/v1
Staging:     https://api.staging.kova.sh/v1
Local dev:   http://localhost:4000/v1
```

All endpoints are prefixed with `/v1`. When a breaking change is introduced, the version number increments (e.g., `/v2`). Non-breaking additions (new fields, new endpoints) are added to the current version without a bump.

## 1.2 Versioning Strategy

| Aspect | Detail |
|--------|--------|
| **Scheme** | URL path prefix: `/v1`, `/v2`, etc. |
| **Current version** | `v1` |
| **Deprecation policy** | Old versions remain active for 12 months after a new major version ships. Deprecation warnings appear in response headers. |
| **Deprecation header** | `Sunset: Sat, 29 Mar 2028 00:00:00 GMT` on deprecated version responses. |
| **Non-breaking changes** | New optional fields on request/response bodies, new endpoints, new enum values, new webhook events. These are added without a version bump. |
| **Breaking changes** | Removing fields, changing field types, renaming endpoints, changing auth semantics. These require a new version. |

## 1.3 Authentication Methods

The API supports three authentication mechanisms. Each endpoint documents which one(s) it requires.

### License Key

Used by the OSS job board to connect to Kova Cloud. Passed in a custom header.

```
X-License-Key: KOVA-A1B2C-D3E4F-G5H6I-J7K8L
```

Format: `KOVA-` followed by 4 groups of 5 alphanumeric characters separated by hyphens.

Scope: Board sync operations, license validation, job push/pull. Always tied to one workspace.

### API Key

Used by developers, SDKs, CLI, and programmatic integrations. Passed in the `Authorization` header.

```
Authorization: Bearer kova_live_sk_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

Format: `kova_live_sk_` prefix followed by 32 random alphanumeric characters.

Scope: Determined by the scopes assigned at creation time (`jobs:read`, `jobs:write`, `candidates:read`, `applications:read`, `applications:write`, `analytics:read`, `admin:*`).

### Session Token

Used by browser-based clients (web UI, cloud dashboard). Obtained via the auth endpoints. Passed in the `Authorization` header.

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

Format: Signed JWT with 15-minute expiry. Refreshed via a refresh token (30-day expiry, rotated on each use).

The JWT payload contains:

```json
{
  "sub": "usr_abc123",
  "email": "user@example.com",
  "role": "company_admin",
  "active_workspace_id": "ws_xyz789",
  "iat": 1711648800,
  "exp": 1711649700
}
```

## 1.4 Content Type

All requests and responses use `application/json` unless otherwise noted. File uploads use `multipart/form-data`.

```
Content-Type: application/json
Accept: application/json
```

## 1.5 Error Format

Every error response follows this structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description of what went wrong.",
    "details": [
      {
        "field": "salary_min",
        "message": "must be a positive integer",
        "received": -5000
      }
    ],
    "request_id": "req_abc123def456"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `error.code` | `string` | Machine-readable error code. One of the codes listed below. |
| `error.message` | `string` | Human-readable explanation. |
| `error.details` | `array` or `null` | Field-level errors for validation failures. Null for non-validation errors. |
| `error.details[].field` | `string` | The field that caused the error. |
| `error.details[].message` | `string` | What was wrong with this field. |
| `error.details[].received` | `any` | The invalid value that was received. |
| `error.request_id` | `string` | Unique request identifier for debugging. Always present on every response (success or error). |

### Error Codes

| HTTP Status | Code | When |
|------------|------|------|
| 400 | `VALIDATION_ERROR` | Invalid request body, missing required fields, type mismatches. |
| 401 | `UNAUTHORIZED` | Missing or invalid API key, session token, or license key. |
| 403 | `FORBIDDEN` | Valid auth but insufficient permissions for the requested action. |
| 404 | `NOT_FOUND` | Resource does not exist or is not accessible within the current scope. |
| 409 | `CONFLICT` | Duplicate resource (e.g., candidate already applied to this job, email already registered). |
| 422 | `UNPROCESSABLE` | Valid syntax but violates a business rule (e.g., applying to an archived job). |
| 429 | `RATE_LIMITED` | Too many requests. Check `Retry-After` header. |
| 500 | `INTERNAL_ERROR` | Unexpected server error. Report the `request_id` to support. |
| 503 | `SERVICE_UNAVAILABLE` | A dependent service (AI, search) is down. Includes degradation info. |

## 1.6 Common Response Headers

Every response includes:

```
X-Request-Id: req_abc123def456
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1711648800
```

---

# 2. Authentication Endpoints

## 2.1 POST /auth/magic-link

Send a magic link to the user's email for passwordless authentication.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None |
| **Rate limit** | 5 requests per minute per email address |

### Request Body

```python
class MagicLinkRequest(BaseModel):
    email: EmailStr                          # Required. Must be a valid email address.
    redirect_url: Optional[HttpUrl] = None   # Optional. URL to redirect to after authentication.
                                              # Must be on an allowed domain. Defaults to dashboard.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/auth/magic-link \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah@acme.com",
    "redirect_url": "https://cloud.kova.sh/dashboard"
  }'
```

### Response Body (200 OK)

```python
class MagicLinkResponse(BaseModel):
    message: str            # "Magic link sent to sarah@acme.com"
    email: str              # The email the link was sent to.
    expires_in: int         # Seconds until the magic link expires. Always 900 (15 minutes).
    request_id: str         # Unique request identifier.
```

### Example Response

```json
{
  "message": "Magic link sent to sarah@acme.com",
  "email": "sarah@acme.com",
  "expires_in": 900,
  "request_id": "req_ml_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid email format. |
| 429 | `RATE_LIMITED` | Too many requests for this email address. |

---

## 2.2 POST /auth/verify

Verify a magic link token and issue session credentials.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None |
| **Rate limit** | 10 requests per minute per IP |

### Request Body

```python
class VerifyTokenRequest(BaseModel):
    token: str           # Required. The token from the magic link URL. Min length 32.
    device_info: Optional[DeviceInfo] = None  # Optional. Client device metadata.

class DeviceInfo(BaseModel):
    user_agent: Optional[str] = None
    ip_address: Optional[str] = None     # Automatically set by server if omitted.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/auth/verify \
  -H "Content-Type: application/json" \
  -d '{
    "token": "ml_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0"
  }'
```

### Response Body (200 OK)

```python
class AuthResponse(BaseModel):
    access_token: str         # JWT access token. Expires in 15 minutes.
    refresh_token: str        # Opaque refresh token. Expires in 30 days.
    token_type: str           # Always "Bearer".
    expires_in: int           # Access token TTL in seconds. Always 900.
    user: UserResponse        # The authenticated user.

class UserResponse(BaseModel):
    id: str                   # User ID (e.g., "usr_abc123").
    email: str
    name: Optional[str]
    avatar_url: Optional[str]
    role: str                 # "candidate", "company_admin", "company_member", "platform_admin".
    email_verified: bool
    workspaces: List[WorkspaceMembership]  # Workspaces this user belongs to.
    created_at: datetime

class WorkspaceMembership(BaseModel):
    workspace_id: str
    workspace_name: str
    role: str                 # "owner", "admin", "hiring_manager", "viewer".
```

### Example Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "rt_x9y8z7w6v5u4t3s2r1q0p9o8n7m6l5k4",
  "token_type": "Bearer",
  "expires_in": 900,
  "user": {
    "id": "usr_abc123",
    "email": "sarah@acme.com",
    "name": "Sarah Chen",
    "avatar_url": "https://cdn.kova.sh/avatars/usr_abc123.jpg",
    "role": "company_admin",
    "email_verified": true,
    "workspaces": [
      {
        "workspace_id": "ws_xyz789",
        "workspace_name": "Acme Inc",
        "role": "owner"
      }
    ],
    "created_at": "2026-01-15T10:30:00Z"
  },
  "request_id": "req_vfy_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing or malformed token. |
| 401 | `UNAUTHORIZED` | Token is invalid, expired, or already used. |
| 429 | `RATE_LIMITED` | Too many verification attempts. |

---

## 2.3 POST /auth/oauth/{provider}

Authenticate via an OAuth provider. The client completes the OAuth flow and sends the authorization code to this endpoint.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None |
| **Rate limit** | 10 requests per minute per IP |
| **Path parameter** | `provider` -- one of `google`, `github`, `linkedin` |

### Request Body

```python
class OAuthCallbackRequest(BaseModel):
    code: str                              # Required. The OAuth authorization code from the provider.
    redirect_uri: HttpUrl                  # Required. The redirect URI used in the OAuth flow.
                                            # Must match the registered redirect URI.
    state: Optional[str] = None            # Optional. CSRF state parameter.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/auth/oauth/google \
  -H "Content-Type: application/json" \
  -d '{
    "code": "4/0AbC_dEfGhIjKlMnOpQrStUvWxYz",
    "redirect_uri": "https://kova.sh/auth/callback",
    "state": "csrf_random_string"
  }'
```

### Response Body (200 OK)

Returns the same `AuthResponse` model as `POST /auth/verify`. If the user does not have an existing account, one is created automatically using their OAuth profile data (name, email, avatar).

### Example Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "rt_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "token_type": "Bearer",
  "expires_in": 900,
  "user": {
    "id": "usr_def456",
    "email": "sarah@gmail.com",
    "name": "Sarah Chen",
    "avatar_url": "https://lh3.googleusercontent.com/a/abc123",
    "role": "candidate",
    "email_verified": true,
    "workspaces": [],
    "created_at": "2026-03-29T14:00:00Z"
  },
  "request_id": "req_oauth_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing code or redirect_uri, or provider not supported. |
| 401 | `UNAUTHORIZED` | OAuth code is invalid, expired, or has already been exchanged. |
| 409 | `CONFLICT` | Email from OAuth provider already associated with a different auth method. |
| 429 | `RATE_LIMITED` | Too many attempts. |

---

## 2.4 POST /auth/refresh

Exchange a refresh token for a new access token and a new refresh token. The old refresh token is invalidated (rotation).

| Attribute | Value |
|-----------|-------|
| **Auth required** | None (refresh token in body) |
| **Rate limit** | 30 requests per minute per refresh token |

### Request Body

```python
class RefreshRequest(BaseModel):
    refresh_token: str   # Required. The refresh token from a previous auth response.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refresh_token": "rt_x9y8z7w6v5u4t3s2r1q0p9o8n7m6l5k4"
  }'
```

### Response Body (200 OK)

```python
class RefreshResponse(BaseModel):
    access_token: str        # New JWT access token. Expires in 15 minutes.
    refresh_token: str       # New refresh token. Old one is now invalid.
    token_type: str          # Always "Bearer".
    expires_in: int          # Access token TTL in seconds. Always 900.
    request_id: str
```

### Example Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...(new)...",
  "refresh_token": "rt_newtoken123456789abcdefghijklmnop",
  "token_type": "Bearer",
  "expires_in": 900,
  "request_id": "req_rfr_jkl012"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing refresh token. |
| 401 | `UNAUTHORIZED` | Refresh token is invalid, expired, revoked, or already rotated. |

---

## 2.5 DELETE /auth/sessions

Revoke all active sessions for the authenticated user ("sign out everywhere").

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token |
| **Rate limit** | 5 requests per minute per user |

### Request Body

```python
class RevokeSessionsRequest(BaseModel):
    keep_current: bool = False   # Optional. If true, keep the current session active and revoke all others.
```

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/auth/sessions \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{ "keep_current": true }'
```

### Response Body (200 OK)

```json
{
  "message": "All other sessions revoked.",
  "revoked_count": 3,
  "request_id": "req_ses_mno345"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid or expired session token. |

---

# 3. License Key Endpoints

License keys connect OSS job board instances to Kova Cloud. They are tied to a workspace and activate the board's connection to the ecosystem.

## 3.1 POST /licenses/validate

Called by the OSS board on startup to validate its license key and establish the sync connection.

| Attribute | Value |
|-----------|-------|
| **Auth required** | License key (in `X-License-Key` header) |
| **Rate limit** | 60 requests per minute per key |

### Request Body

```python
class LicenseValidateRequest(BaseModel):
    board_url: HttpUrl                      # Required. The URL where the board is deployed.
    company_name: str                       # Required. Min 1 char, max 200 chars.
    company_logo: Optional[HttpUrl] = None  # Optional. URL to the company logo.
    board_version: Optional[str] = None     # Optional. Semantic version of the board software.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/licenses/validate \
  -H "X-License-Key: KOVA-A1B2C-D3E4F-G5H6I-J7K8L" \
  -H "Content-Type: application/json" \
  -d '{
    "board_url": "https://careers.acme.com",
    "company_name": "Acme Inc",
    "company_logo": "https://acme.com/logo.png",
    "board_version": "1.2.0"
  }'
```

### Response Body (200 OK)

```python
class LicenseValidateResponse(BaseModel):
    valid: bool                         # Always true on 200 response.
    workspace_id: str                   # The workspace this key belongs to.
    workspace_name: str                 # Workspace display name.
    board_id: str                       # The board record ID (created or existing).
    sync_endpoint: str                  # WebSocket or HTTP endpoint for real-time sync.
    features: LicenseFeatures           # Feature flags enabled for this license.
    request_id: str

class LicenseFeatures(BaseModel):
    job_distribution: bool              # Whether jobs sync to the aggregated platform.
    ai_matching: bool                   # Whether AI match scoring is enabled.
    platform_applications: bool         # Whether the board receives apps from kova.sh.
    analytics: bool                     # Whether analytics collection is enabled.
    email_delegation: bool              # Whether the board delegates email sending to cloud.
    video_interviews: bool              # Whether async video interviews are enabled.
```

### Example Response

```json
{
  "valid": true,
  "workspace_id": "ws_xyz789",
  "workspace_name": "Acme Inc",
  "board_id": "brd_abc123",
  "sync_endpoint": "wss://sync.kova.sh/v1/boards/brd_abc123",
  "features": {
    "job_distribution": true,
    "ai_matching": true,
    "platform_applications": true,
    "analytics": true,
    "email_delegation": true,
    "video_interviews": false
  },
  "request_id": "req_lv_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing board_url or company_name. |
| 401 | `UNAUTHORIZED` | License key is invalid, revoked, or malformed. |
| 429 | `RATE_LIMITED` | Too many validation requests. |

---

## 3.2 GET /licenses

List all license keys for the current workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `analytics:read`) |
| **Rate limit** | 100 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `string` | No | Filter by status: `active`, `revoked`. Default: all. |
| `cursor` | `string` | No | Pagination cursor from a previous response. |
| `limit` | `int` | No | Items per page. Range: 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/licenses?status=active&limit=10" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class LicenseListResponse(BaseModel):
    data: List[LicenseResponse]
    pagination: PaginationMeta

class LicenseResponse(BaseModel):
    id: str                           # License key ID.
    key_prefix: str                   # First segment of the key: "KOVA-A1B2C" (for display).
    name: Optional[str]               # Human-readable label (e.g., "Production Board").
    workspace_id: str
    board_id: Optional[str]           # Linked board ID, if activated.
    board_url: Optional[str]          # Board URL, if activated.
    status: str                       # "active" or "revoked".
    activated_at: Optional[datetime]  # When the key was first used to validate.
    revoked_at: Optional[datetime]
    created_by: str                   # User ID of creator.
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "lk_abc123",
      "key_prefix": "KOVA-A1B2C",
      "name": "Production Board",
      "workspace_id": "ws_xyz789",
      "board_id": "brd_abc123",
      "board_url": "https://careers.acme.com",
      "status": "active",
      "activated_at": "2026-02-01T10:00:00Z",
      "revoked_at": null,
      "created_by": "usr_abc123",
      "created_at": "2026-01-15T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_lkl_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid or missing auth. |
| 403 | `FORBIDDEN` | User does not have access to this workspace's license keys. |

---

## 3.3 POST /licenses

Create a new license key for the current workspace. Only workspace owners and admins can create license keys.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin) |
| **Rate limit** | 10 requests per minute |

### Request Body

```python
class CreateLicenseRequest(BaseModel):
    name: Optional[str] = None   # Optional. Label for the key (e.g., "Staging Board"). Max 100 chars.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/licenses \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{ "name": "Staging Board" }'
```

### Response Body (201 Created)

```python
class CreateLicenseResponse(BaseModel):
    id: str
    key: str                  # The full license key. Shown ONLY ONCE at creation time.
    key_prefix: str           # Display prefix.
    name: Optional[str]
    workspace_id: str
    created_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "lk_new789",
  "key": "KOVA-R4S5T-U6V7W-X8Y9Z-A0B1C",
  "key_prefix": "KOVA-R4S5T",
  "name": "Staging Board",
  "workspace_id": "ws_xyz789",
  "created_at": "2026-03-29T14:30:00Z",
  "request_id": "req_lkc_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Name exceeds max length. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | User is not an owner or admin on this workspace. |

---

## 3.4 DELETE /licenses/{license_id}

Revoke a license key. The associated board will receive a 401 on the next sync attempt and fall back to standalone mode.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin) |
| **Rate limit** | 10 requests per minute |
| **Path parameter** | `license_id` -- the license key ID (e.g., `lk_abc123`) |

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/licenses/lk_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```json
{
  "id": "lk_abc123",
  "status": "revoked",
  "revoked_at": "2026-03-29T15:00:00Z",
  "message": "License key revoked. The connected board will switch to standalone mode.",
  "request_id": "req_lkd_jkl012"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | User is not an owner or admin on this workspace. |
| 404 | `NOT_FOUND` | License key does not exist or does not belong to this workspace. |

---

# 4. API Key Endpoints

API keys are used for programmatic access to the Kova API (SDKs, CLI, integrations). They are scoped to a workspace and carry specific permission scopes.

## 4.1 GET /api-keys

List all API keys for the current workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin) |
| **Rate limit** | 100 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `string` | No | Filter: `active`, `revoked`, `expired`. Default: all. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/api-keys?status=active" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class ApiKeyListResponse(BaseModel):
    data: List[ApiKeyResponse]
    pagination: PaginationMeta

class ApiKeyResponse(BaseModel):
    id: str                            # API key ID (e.g., "ak_abc123").
    key_prefix: str                    # Display prefix: "kova_live_sk_a1b2" (first 16 chars).
    name: Optional[str]                # Human-readable label.
    scopes: List[str]                  # Granted permission scopes.
    workspace_id: Optional[str]        # Workspace this key is scoped to.
    last_used_at: Optional[datetime]
    expires_at: Optional[datetime]     # Null means the key never expires.
    revoked_at: Optional[datetime]
    created_by: str                    # User ID of creator.
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "ak_abc123",
      "key_prefix": "kova_live_sk_a1b2",
      "name": "CI/CD Pipeline",
      "scopes": ["jobs:read", "jobs:write"],
      "workspace_id": "ws_xyz789",
      "last_used_at": "2026-03-29T10:00:00Z",
      "expires_at": null,
      "revoked_at": null,
      "created_by": "usr_abc123",
      "created_at": "2026-02-01T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_akl_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not an owner or admin. |

---

## 4.2 POST /api-keys

Create a new API key.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin) |
| **Rate limit** | 10 requests per minute |

### Request Body

```python
class CreateApiKeyRequest(BaseModel):
    name: str                           # Required. Label for the key. Min 1 char, max 100 chars.
    scopes: List[str]                   # Required. Non-empty list. Valid values:
                                         # "jobs:read", "jobs:write", "candidates:read",
                                         # "applications:read", "applications:write",
                                         # "analytics:read", "board:sync", "admin:*".
    expires_in_days: Optional[int] = None  # Optional. Key expires after this many days. Null = never.
                                            # Range: 1-365.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/api-keys \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Python SDK - Production",
    "scopes": ["jobs:read", "jobs:write", "candidates:read", "applications:read"],
    "expires_in_days": 90
  }'
```

### Response Body (201 Created)

```python
class CreateApiKeyResponse(BaseModel):
    id: str
    key: str                    # The full API key. Shown ONLY ONCE at creation time.
    key_prefix: str
    name: str
    scopes: List[str]
    workspace_id: str
    expires_at: Optional[datetime]
    created_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "ak_new456",
  "key": "kova_live_sk_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "key_prefix": "kova_live_sk_a1b2",
  "name": "Python SDK - Production",
  "scopes": ["jobs:read", "jobs:write", "candidates:read", "applications:read"],
  "workspace_id": "ws_xyz789",
  "expires_at": "2026-06-27T14:30:00Z",
  "created_at": "2026-03-29T14:30:00Z",
  "request_id": "req_akc_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing name, empty scopes, invalid scope value, expires_in_days out of range. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not an owner or admin. Cannot grant `admin:*` scope unless user is a platform admin. |

---

## 4.3 DELETE /api-keys/{api_key_id}

Revoke an API key. Takes effect immediately.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin) |
| **Rate limit** | 10 requests per minute |
| **Path parameter** | `api_key_id` -- the API key ID (e.g., `ak_abc123`) |

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/api-keys/ak_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```json
{
  "id": "ak_abc123",
  "status": "revoked",
  "revoked_at": "2026-03-29T15:00:00Z",
  "request_id": "req_akd_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not an owner or admin. |
| 404 | `NOT_FOUND` | API key not found or does not belong to this workspace. |

---

# 5. Jobs Endpoints

Full CRUD for job listings. Jobs can be created by connected boards, by workspace members via the API, or ingested by scrapers (admin only).

## 5.1 GET /jobs

Search and list jobs. Supports full-text search, filtering, and AI-powered natural language queries.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None (public endpoint). Authenticated users get personalized results. |
| **Rate limit** | 100 requests per minute per IP (unauthenticated), 1000 per minute per API key |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `q` | `string` | No | Full-text search query. Searches title, description, skills, company name. Supports natural language (e.g., "backend engineer at Series A startups in NYC paying over $150k"). |
| `company_id` | `string` | No | Filter by company ID. |
| `department` | `string` | No | Filter by department (e.g., "engineering", "product", "design"). |
| `seniority` | `string` | No | Comma-separated list. Values: `intern`, `junior`, `mid`, `senior`, `staff`, `principal`, `lead`, `manager`, `director`, `vp`, `c_level`. |
| `employment_type` | `string` | No | Comma-separated. Values: `full_time`, `part_time`, `contract`, `internship`. |
| `remote_type` | `string` | No | Comma-separated. Values: `remote`, `hybrid`, `onsite`. |
| `location` | `string` | No | Free-text location filter (e.g., "NYC", "San Francisco", "London"). |
| `salary_min` | `int` | No | Minimum salary (in the job's currency, annualized). |
| `salary_max` | `int` | No | Maximum salary. |
| `salary_currency` | `string` | No | ISO 4217 currency code. Default: `USD`. |
| `skills` | `string` | No | Comma-separated skills (e.g., "python,go,postgresql"). |
| `source` | `string` | No | Filter by source: `connected`, `scraped`, `manual`. |
| `company_stage` | `string` | No | Comma-separated. Values: `seed`, `series_a`, `series_b`, `series_c`, `growth`, `public`. |
| `posted_after` | `datetime` | No | ISO 8601 datetime. Only return jobs posted after this date. |
| `posted_before` | `datetime` | No | Only return jobs posted before this date. |
| `status` | `string` | No | Filter by status: `active`, `closed`, `archived`. Default: `active`. |
| `is_verified` | `bool` | No | If true, only return jobs from connected boards. |
| `sort` | `string` | No | Sort order: `relevance` (default for search), `newest`, `salary_desc`, `salary_asc`, `match_score`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/jobs?q=backend+engineer&remote_type=remote&salary_min=150000&sort=relevance&limit=10" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class JobListResponse(BaseModel):
    data: List[JobSummary]
    pagination: PaginationMeta
    total_estimate: int                # Approximate total matching jobs. Not exact for large result sets.
    search_metadata: Optional[SearchMeta]  # Present when a search query is provided.

class JobSummary(BaseModel):
    id: str                            # Job ID (e.g., "job_abc123").
    title: str
    company: CompanySummary
    department: Optional[str]
    seniority: Optional[str]
    employment_type: Optional[str]
    salary_min: Optional[int]
    salary_max: Optional[int]
    salary_currency: str
    location: Optional[str]
    remote_type: Optional[str]
    skills: List[str]
    source: str                        # "connected", "scraped", "manual".
    is_verified: bool
    status: str
    match_score: Optional[int]         # 0-100. Present only for authenticated candidates with a profile.
    posted_at: datetime                # When the job was first posted/seen.
    created_at: datetime
    updated_at: datetime

class CompanySummary(BaseModel):
    id: str
    name: str
    slug: str
    logo_url: Optional[str]
    stage: Optional[str]
    employee_count: Optional[int]

class SearchMeta(BaseModel):
    query: str                         # The original query string.
    ai_interpretation: Optional[str]   # How the AI parsed the natural language query.
    response_time_ms: int              # Search response time in milliseconds.
```

### Example Response

```json
{
  "data": [
    {
      "id": "job_abc123",
      "title": "Senior Backend Engineer",
      "company": {
        "id": "co_xyz789",
        "name": "Acme Inc",
        "slug": "acme-inc",
        "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
        "stage": "series_a",
        "employee_count": 45
      },
      "department": "engineering",
      "seniority": "senior",
      "employment_type": "full_time",
      "salary_min": 160000,
      "salary_max": 200000,
      "salary_currency": "USD",
      "location": "San Francisco, CA",
      "remote_type": "remote",
      "skills": ["Go", "Python", "PostgreSQL", "Kafka"],
      "source": "connected",
      "is_verified": true,
      "status": "active",
      "match_score": 94,
      "posted_at": "2026-03-25T10:00:00Z",
      "created_at": "2026-03-25T10:00:00Z",
      "updated_at": "2026-03-27T14:00:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6ImpvYl9kZWYiLCJzIjoiOTIifQ=="
  },
  "total_estimate": 847,
  "search_metadata": {
    "query": "backend engineer",
    "ai_interpretation": "Looking for backend engineering roles, remote, minimum $150k salary.",
    "response_time_ms": 142
  },
  "request_id": "req_jbl_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid filter value (e.g., `salary_min` is negative, unknown `seniority` value). |
| 429 | `RATE_LIMITED` | Too many requests. |

---

## 5.2 POST /jobs

Create a new job listing.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `jobs:write`) or License key (board sync) |
| **Rate limit** | 100 requests per minute |

### Request Body

```python
class CreateJobRequest(BaseModel):
    title: str                                    # Required. Min 3 chars, max 200 chars.
    description: str                              # Required. Min 50 chars, max 50000 chars. Markdown supported.
    department: Optional[str] = None              # Optional. Max 100 chars.
    seniority: Optional[SeniorityEnum] = None     # Optional. Values: intern, junior, mid, senior,
                                                   # staff, principal, lead, manager, director, vp, c_level.
    employment_type: Optional[EmploymentTypeEnum] = "full_time"  # Values: full_time, part_time,
                                                                   # contract, internship.
    salary_min: Optional[int] = None              # Optional. Must be >= 0.
    salary_max: Optional[int] = None              # Optional. Must be >= salary_min.
    salary_currency: str = "USD"                  # ISO 4217. Default: "USD".
    location: Optional[str] = None                # Optional. Max 200 chars.
    remote_type: Optional[RemoteTypeEnum] = None  # Values: remote, hybrid, onsite.
    skills: List[str] = []                        # Optional. Max 30 skills. Each max 50 chars.
    apply_url: Optional[HttpUrl] = None           # Optional. External application URL.
    show_on_platform: bool = True                 # Whether to show on kova.sh aggregated platform.
    custom_questions: List[CustomQuestion] = []   # Optional. Max 10 questions.

class CustomQuestion(BaseModel):
    question: str                                 # The question text. Max 500 chars.
    required: bool = False
    type: str = "text"                            # "text", "textarea", "select", "boolean".
    options: Optional[List[str]] = None           # Required when type is "select". Max 20 options.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/jobs \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Senior Backend Engineer",
    "description": "## About the Role\n\nWe are looking for a senior backend engineer to help us build the next generation of our platform...",
    "department": "engineering",
    "seniority": "senior",
    "employment_type": "full_time",
    "salary_min": 160000,
    "salary_max": 200000,
    "salary_currency": "USD",
    "location": "San Francisco, CA",
    "remote_type": "remote",
    "skills": ["Go", "Python", "PostgreSQL", "Kafka"],
    "show_on_platform": true,
    "custom_questions": [
      {
        "question": "Why are you interested in Acme?",
        "required": true,
        "type": "textarea"
      }
    ]
  }'
```

### Response Body (201 Created)

```python
class JobResponse(BaseModel):
    id: str
    title: str
    title_normalized: str               # AI-normalized title (e.g., "Senior Backend Engineer").
    description: str
    company: CompanySummary
    board_id: Optional[str]
    department: Optional[str]
    seniority: Optional[str]
    employment_type: Optional[str]
    salary_min: Optional[int]
    salary_max: Optional[int]
    salary_currency: str
    location: Optional[str]
    remote_type: Optional[str]
    skills: List[str]
    apply_url: Optional[str]
    source: str
    source_url: Optional[str]
    is_verified: bool
    show_on_platform: bool
    status: str
    custom_questions: List[CustomQuestion]
    first_seen_at: datetime
    last_seen_at: datetime
    expires_at: Optional[datetime]
    created_at: datetime
    updated_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "job_new456",
  "title": "Senior Backend Engineer",
  "title_normalized": "Senior Backend Engineer",
  "description": "## About the Role\n\nWe are looking for...",
  "company": {
    "id": "co_xyz789",
    "name": "Acme Inc",
    "slug": "acme-inc",
    "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
    "stage": "series_a",
    "employee_count": 45
  },
  "board_id": null,
  "department": "engineering",
  "seniority": "senior",
  "employment_type": "full_time",
  "salary_min": 160000,
  "salary_max": 200000,
  "salary_currency": "USD",
  "location": "San Francisco, CA",
  "remote_type": "remote",
  "skills": ["Go", "Python", "PostgreSQL", "Kafka"],
  "apply_url": null,
  "source": "connected",
  "source_url": null,
  "is_verified": true,
  "show_on_platform": true,
  "status": "active",
  "custom_questions": [
    {
      "question": "Why are you interested in Acme?",
      "required": true,
      "type": "textarea",
      "options": null
    }
  ],
  "first_seen_at": "2026-03-29T14:30:00Z",
  "last_seen_at": "2026-03-29T14:30:00Z",
  "expires_at": null,
  "created_at": "2026-03-29T14:30:00Z",
  "updated_at": "2026-03-29T14:30:00Z",
  "request_id": "req_jbc_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing title/description, title too short, salary_max < salary_min, too many skills, invalid enum values. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | API key lacks `jobs:write` scope. |

---

## 5.3 GET /jobs/{job_id}

Retrieve a single job by ID.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None (public for active jobs). Auth required for draft/archived jobs belonging to the caller's workspace. |
| **Rate limit** | 100 requests per minute per IP, 1000 per minute per API key |
| **Path parameter** | `job_id` -- the job ID (e.g., `job_abc123`) |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/jobs/job_abc123
```

### Response Body (200 OK)

Returns the full `JobResponse` model (same as POST response, see section 5.2).

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 404 | `NOT_FOUND` | Job does not exist or is not accessible (archived/draft from another workspace). |

---

## 5.4 PATCH /jobs/{job_id}

Update a job listing. Only fields that are provided are updated. All fields are optional.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `jobs:write`) or License key |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `job_id` -- the job ID |

### Request Body

```python
class UpdateJobRequest(BaseModel):
    title: Optional[str] = None                   # Min 3 chars, max 200 chars.
    description: Optional[str] = None             # Min 50 chars, max 50000 chars.
    department: Optional[str] = None
    seniority: Optional[SeniorityEnum] = None
    employment_type: Optional[EmploymentTypeEnum] = None
    salary_min: Optional[int] = None              # Must be >= 0.
    salary_max: Optional[int] = None              # Must be >= salary_min (if both provided).
    salary_currency: Optional[str] = None
    location: Optional[str] = None
    remote_type: Optional[RemoteTypeEnum] = None
    skills: Optional[List[str]] = None            # Replaces the entire skills list.
    apply_url: Optional[HttpUrl] = None
    show_on_platform: Optional[bool] = None
    status: Optional[str] = None                  # "active", "closed", "archived".
    custom_questions: Optional[List[CustomQuestion]] = None
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/jobs/job_abc123 \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "salary_min": 170000,
    "salary_max": 210000,
    "skills": ["Go", "Python", "PostgreSQL", "Kafka", "gRPC"]
  }'
```

### Response Body (200 OK)

Returns the updated `JobResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid field values. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Job belongs to a different workspace, or API key lacks `jobs:write`. |
| 404 | `NOT_FOUND` | Job does not exist. |

---

## 5.5 DELETE /jobs/{job_id}

Delete a job listing. This is a soft delete -- the job is archived and removed from search results, but retained in the database.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `jobs:write`) or License key |
| **Rate limit** | 50 requests per minute |
| **Path parameter** | `job_id` -- the job ID |

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/jobs/job_abc123 \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```json
{
  "id": "job_abc123",
  "status": "archived",
  "archived_at": "2026-03-29T15:00:00Z",
  "request_id": "req_jbd_jkl012"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Job belongs to a different workspace. |
| 404 | `NOT_FOUND` | Job does not exist. |

---

## 5.6 GET /jobs/{job_id}/matches

Get AI-computed candidate matches for a specific job. Sorted by match score descending.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `candidates:read`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `job_id` -- the job ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `min_score` | `int` | No | Minimum match score (0-100). Default: 0. |
| `max_score` | `int` | No | Maximum match score. Default: 100. |
| `has_applied` | `bool` | No | If true, only show candidates who have applied. If false, only show unapplied. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/jobs/job_abc123/matches?min_score=80&limit=10" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class JobMatchListResponse(BaseModel):
    data: List[JobMatch]
    pagination: PaginationMeta
    job_id: str

class JobMatch(BaseModel):
    candidate: CandidateSummary
    score: int                           # 0-100 composite match score.
    breakdown: MatchBreakdown
    has_applied: bool
    application_id: Optional[str]        # Present if the candidate has applied.
    computed_at: datetime

class CandidateSummary(BaseModel):
    id: str
    name: str
    headline: Optional[str]
    location: Optional[str]
    years_experience: Optional[int]
    skills: List[str]                    # Top 10 skills.
    profile_completeness: int            # 0-100.

class MatchBreakdown(BaseModel):
    skills: int                          # 0-100 sub-score.
    experience: int
    seniority: int
    logistics: int
    salary: int
```

### Example Response

```json
{
  "data": [
    {
      "candidate": {
        "id": "cand_abc123",
        "name": "Sarah Chen",
        "headline": "Staff Engineer at Stripe",
        "location": "San Francisco, CA",
        "years_experience": 8,
        "skills": ["Go", "Python", "PostgreSQL", "Kafka", "Kubernetes"],
        "profile_completeness": 95
      },
      "score": 96,
      "breakdown": {
        "skills": 95,
        "experience": 98,
        "seniority": 100,
        "logistics": 90,
        "salary": 92
      },
      "has_applied": true,
      "application_id": "app_def456",
      "computed_at": "2026-03-28T12:00:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJzIjoiOTMiLCJpZCI6ImNhbmRfZGVmIn0="
  },
  "job_id": "job_abc123",
  "request_id": "req_jbm_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Job belongs to a different workspace, or API key lacks `candidates:read`. |
| 404 | `NOT_FOUND` | Job does not exist. |

---

# 6. Companies Endpoints

Company profiles on the aggregated platform. Companies are created by scrapers, outreach, or when a board connects.

## 6.1 GET /companies

List and search companies.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None (public endpoint) |
| **Rate limit** | 100 requests per minute per IP, 1000 per minute per API key |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `q` | `string` | No | Search by company name, description, or tech stack. |
| `stage` | `string` | No | Comma-separated. Values: `seed`, `series_a`, `series_b`, `series_c`, `growth`, `public`. |
| `industry` | `string` | No | Filter by industry. |
| `location` | `string` | No | Free-text location filter. |
| `remote_policy` | `string` | No | Values: `remote`, `hybrid`, `onsite`. |
| `min_employees` | `int` | No | Minimum employee count. |
| `max_employees` | `int` | No | Maximum employee count. |
| `source` | `string` | No | Filter: `scraped`, `connected`, `manual`. |
| `has_open_jobs` | `bool` | No | If true, only return companies with at least one active job. |
| `sort` | `string` | No | `relevance` (default for search), `newest`, `most_jobs`, `most_funded`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/companies?stage=series_a,series_b&has_open_jobs=true&limit=10"
```

### Response Body (200 OK)

```python
class CompanyListResponse(BaseModel):
    data: List[CompanyResponse]
    pagination: PaginationMeta

class CompanyResponse(BaseModel):
    id: str
    name: str
    slug: str
    website: Optional[str]
    description: Optional[str]
    industry: Optional[str]
    stage: Optional[str]
    employee_count: Optional[int]
    funding_total: Optional[int]          # In cents (USD).
    last_round_date: Optional[str]        # ISO 8601 date.
    logo_url: Optional[str]
    tech_stack: List[str]
    location: Optional[str]
    remote_policy: Optional[str]
    source: str                           # "scraped", "connected", "manual".
    is_claimed: bool                      # True if a board has claimed this company.
    open_job_count: int
    created_at: datetime
    updated_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "co_xyz789",
      "name": "Acme Inc",
      "slug": "acme-inc",
      "website": "https://acme.com",
      "description": "Building the future of infrastructure.",
      "industry": "Developer Tools",
      "stage": "series_a",
      "employee_count": 45,
      "funding_total": 1200000000,
      "last_round_date": "2026-01-15",
      "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
      "tech_stack": ["Go", "Python", "PostgreSQL", "Kubernetes"],
      "location": "San Francisco, CA",
      "remote_policy": "remote",
      "source": "connected",
      "is_claimed": true,
      "open_job_count": 6,
      "created_at": "2025-11-01T10:00:00Z",
      "updated_at": "2026-03-28T14:00:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6ImNvX2FiYyJ9"
  },
  "request_id": "req_col_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid filter values. |
| 429 | `RATE_LIMITED` | Too many requests. |

---

## 6.2 GET /companies/{company_id}

Retrieve a single company by ID.

| Attribute | Value |
|-----------|-------|
| **Auth required** | None (public) |
| **Rate limit** | 100 requests per minute per IP |
| **Path parameter** | `company_id` -- the company ID (e.g., `co_xyz789`) |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/companies/co_xyz789
```

### Response Body (200 OK)

Returns the full `CompanyResponse` model plus additional detail fields.

```python
class CompanyDetailResponse(CompanyResponse):
    founders: List[FounderSummary]         # Public founder info (name, title, LinkedIn).
    open_jobs: List[JobSummary]            # Currently active job listings. Max 50.

class FounderSummary(BaseModel):
    name: str
    title: Optional[str]
    linkedin_url: Optional[str]
```

### Example Response

```json
{
  "id": "co_xyz789",
  "name": "Acme Inc",
  "slug": "acme-inc",
  "website": "https://acme.com",
  "description": "Building the future of infrastructure.",
  "industry": "Developer Tools",
  "stage": "series_a",
  "employee_count": 45,
  "funding_total": 1200000000,
  "last_round_date": "2026-01-15",
  "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
  "tech_stack": ["Go", "Python", "PostgreSQL", "Kubernetes"],
  "location": "San Francisco, CA",
  "remote_policy": "remote",
  "source": "connected",
  "is_claimed": true,
  "open_job_count": 6,
  "founders": [
    {
      "name": "Jane Doe",
      "title": "CEO & Co-founder",
      "linkedin_url": "https://linkedin.com/in/janedoe"
    }
  ],
  "open_jobs": [
    {
      "id": "job_abc123",
      "title": "Senior Backend Engineer",
      "company": { "id": "co_xyz789", "name": "Acme Inc", "slug": "acme-inc", "logo_url": null, "stage": "series_a", "employee_count": 45 },
      "department": "engineering",
      "seniority": "senior",
      "employment_type": "full_time",
      "salary_min": 160000,
      "salary_max": 200000,
      "salary_currency": "USD",
      "location": "San Francisco, CA",
      "remote_type": "remote",
      "skills": ["Go", "Python", "PostgreSQL"],
      "source": "connected",
      "is_verified": true,
      "status": "active",
      "match_score": null,
      "posted_at": "2026-03-25T10:00:00Z",
      "created_at": "2026-03-25T10:00:00Z",
      "updated_at": "2026-03-27T14:00:00Z"
    }
  ],
  "created_at": "2025-11-01T10:00:00Z",
  "updated_at": "2026-03-28T14:00:00Z",
  "request_id": "req_cod_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 404 | `NOT_FOUND` | Company does not exist. |

---

## 6.3 PATCH /companies/{company_id}

Update a company profile. Only available to users who are members of the workspace that has claimed this company (via a connected board).

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `jobs:write`) -- must belong to the claiming workspace |
| **Rate limit** | 50 requests per minute |
| **Path parameter** | `company_id` -- the company ID |

### Request Body

```python
class UpdateCompanyRequest(BaseModel):
    name: Optional[str] = None                      # Max 200 chars.
    website: Optional[HttpUrl] = None
    description: Optional[str] = None               # Max 5000 chars.
    industry: Optional[str] = None                  # Max 100 chars.
    stage: Optional[StageEnum] = None               # seed, series_a, series_b, series_c, growth, public.
    employee_count: Optional[int] = None            # Must be >= 1.
    logo_url: Optional[HttpUrl] = None
    tech_stack: Optional[List[str]] = None          # Max 50 items. Each max 50 chars.
    location: Optional[str] = None                  # Max 200 chars.
    remote_policy: Optional[RemotePolicyEnum] = None  # remote, hybrid, onsite.
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/companies/co_xyz789 \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Building the future of developer infrastructure. Series A, backed by Sequoia.",
    "employee_count": 52,
    "tech_stack": ["Go", "Python", "PostgreSQL", "Kubernetes", "Terraform"]
  }'
```

### Response Body (200 OK)

Returns the updated `CompanyResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid field values. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | User is not a member of the workspace that claimed this company. |
| 404 | `NOT_FOUND` | Company does not exist. |

---

# 7. Candidates Endpoints

Candidate profile management. Candidates link to a user account for authentication.

## 7.1 POST /candidates

Create a candidate profile. Optionally upload a resume for AI extraction.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: candidate) |
| **Rate limit** | 10 requests per minute (resume upload: 10 per hour) |
| **Content-Type** | `multipart/form-data` (when uploading resume) or `application/json` |

### Request Body (JSON)

```python
class CreateCandidateRequest(BaseModel):
    name: str                                  # Required. Min 1 char, max 200 chars.
    email: EmailStr                            # Required. Must match authenticated user's email.
    phone: Optional[str] = None                # Optional. Max 30 chars.
    location: Optional[str] = None             # Max 200 chars.
    timezone: Optional[str] = None             # IANA timezone (e.g., "America/New_York").
    headline: Optional[str] = None             # Max 200 chars (e.g., "Staff Engineer at Stripe").
    linkedin_url: Optional[HttpUrl] = None
    github_url: Optional[HttpUrl] = None
    portfolio_url: Optional[HttpUrl] = None
    years_experience: Optional[int] = None     # Must be >= 0.
    experience: List[ExperienceEntry] = []     # Max 20 entries.
    education: List[EducationEntry] = []       # Max 10 entries.
    skills: List[SkillEntry] = []              # Max 50 skills.
    preferences: Optional[CandidatePreferences] = None
    data_consent: bool                         # Required. Must be true. GDPR consent.

class ExperienceEntry(BaseModel):
    company_name: str                          # Max 200 chars.
    title: str                                 # Max 200 chars.
    start_date: Optional[str] = None           # ISO 8601 date (YYYY-MM-DD).
    end_date: Optional[str] = None             # Null for current role.
    description: Optional[str] = None          # Max 2000 chars.

class EducationEntry(BaseModel):
    school: str                                # Max 200 chars.
    degree: Optional[str] = None               # Max 100 chars.
    field: Optional[str] = None                # Max 100 chars.
    start_year: Optional[int] = None
    end_year: Optional[int] = None

class SkillEntry(BaseModel):
    name: str                                  # Max 50 chars.
    proficiency: int                           # 1-5. 1=beginner, 5=expert.

class CandidatePreferences(BaseModel):
    roles: List[str] = []                      # Target role titles. Max 10.
    seniority: Optional[str] = None            # Target seniority level.
    locations: List[str] = []                  # Preferred locations. Max 10.
    remote_ok: bool = True
    salary_min: Optional[int] = None           # Minimum acceptable salary.
    salary_currency: str = "USD"
    company_stages: List[str] = []             # Preferred company stages. Max 6.
    industries: List[str] = []                 # Max 10.
```

### Request Body (multipart/form-data for resume upload)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `resume` | `file` | Yes | PDF or DOCX. Max 10 MB. |
| `preferences` | `string` (JSON) | No | JSON string of `CandidatePreferences`. |
| `data_consent` | `string` | Yes | Must be `"true"`. |

### Example Request (with resume)

```bash
curl -X POST https://api.kova.sh/v1/candidates \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -F "resume=@resume.pdf" \
  -F 'preferences={"roles":["Backend Engineer"],"remote_ok":true,"salary_min":150000}' \
  -F "data_consent=true"
```

### Response Body (201 Created)

```python
class CandidateResponse(BaseModel):
    id: str                                    # Candidate ID (e.g., "cand_abc123").
    user_id: str
    name: str
    email: str
    phone: Optional[str]
    location: Optional[str]
    timezone: Optional[str]
    headline: Optional[str]
    resume_url: Optional[str]                  # Signed URL to download resume. Expires in 1 hour.
    linkedin_url: Optional[str]
    github_url: Optional[str]
    portfolio_url: Optional[str]
    years_experience: Optional[int]
    experience: List[ExperienceEntry]
    education: List[EducationEntry]
    skills: List[SkillEntry]
    preferences: Optional[CandidatePreferences]
    profile_completeness: int                  # 0-100.
    status: str                                # "active", "inactive", "hired".
    data_consent_at: datetime
    created_at: datetime
    updated_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "cand_new789",
  "user_id": "usr_abc123",
  "name": "Sarah Chen",
  "email": "sarah@example.com",
  "phone": null,
  "location": "San Francisco, CA",
  "timezone": "America/Los_Angeles",
  "headline": "Staff Engineer at Stripe",
  "resume_url": "https://cdn.kova.sh/resumes/cand_new789/resume.pdf?sig=...",
  "linkedin_url": "https://linkedin.com/in/sarahchen",
  "github_url": "https://github.com/sarahchen",
  "portfolio_url": null,
  "years_experience": 8,
  "experience": [
    {
      "company_name": "Stripe",
      "title": "Staff Engineer",
      "start_date": "2022-03-01",
      "end_date": null,
      "description": "Leading platform infrastructure team."
    }
  ],
  "education": [
    {
      "school": "Stanford University",
      "degree": "BS",
      "field": "Computer Science",
      "start_year": 2014,
      "end_year": 2018
    }
  ],
  "skills": [
    { "name": "Go", "proficiency": 5 },
    { "name": "Python", "proficiency": 4 },
    { "name": "PostgreSQL", "proficiency": 5 }
  ],
  "preferences": {
    "roles": ["Backend Engineer", "Staff Engineer"],
    "seniority": "senior",
    "locations": ["San Francisco", "Remote"],
    "remote_ok": true,
    "salary_min": 180000,
    "salary_currency": "USD",
    "company_stages": ["series_a", "series_b"],
    "industries": ["Developer Tools", "Fintech"]
  },
  "profile_completeness": 95,
  "status": "active",
  "data_consent_at": "2026-03-29T14:30:00Z",
  "created_at": "2026-03-29T14:30:00Z",
  "updated_at": "2026-03-29T14:30:00Z",
  "request_id": "req_cc_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing required fields, resume too large, unsupported format, proficiency out of range, data_consent is false. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 409 | `CONFLICT` | Candidate profile already exists for this user. Use PATCH to update. |

---

## 7.2 GET /candidates/{candidate_id}

Retrieve a candidate profile. Companies can only view candidates who have applied to their jobs.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (the candidate themselves) or API key (scope: `candidates:read`, only if candidate has applied to the workspace's jobs) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `candidate_id` -- the candidate ID (e.g., `cand_abc123`) |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/candidates/cand_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

Returns the full `CandidateResponse` model. When accessed by a company, the `phone` field and `preferences.salary_min` are hidden unless the candidate has opted to share salary expectations.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Company user trying to access a candidate who has not applied to any of their jobs. |
| 404 | `NOT_FOUND` | Candidate does not exist. |

---

## 7.3 PATCH /candidates/{candidate_id}

Update a candidate profile. Only the candidate themselves can update their profile.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (must be the candidate themselves) |
| **Rate limit** | 30 requests per minute |
| **Path parameter** | `candidate_id` -- the candidate ID |

### Request Body

```python
class UpdateCandidateRequest(BaseModel):
    name: Optional[str] = None
    phone: Optional[str] = None
    location: Optional[str] = None
    timezone: Optional[str] = None
    headline: Optional[str] = None
    linkedin_url: Optional[HttpUrl] = None
    github_url: Optional[HttpUrl] = None
    portfolio_url: Optional[HttpUrl] = None
    years_experience: Optional[int] = None
    experience: Optional[List[ExperienceEntry]] = None    # Replaces entire list.
    education: Optional[List[EducationEntry]] = None      # Replaces entire list.
    skills: Optional[List[SkillEntry]] = None             # Replaces entire list.
    preferences: Optional[CandidatePreferences] = None
    status: Optional[str] = None                          # "active", "inactive".
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/candidates/cand_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "headline": "Staff Engineer, previously at Stripe & Datadog",
    "skills": [
      { "name": "Go", "proficiency": 5 },
      { "name": "Python", "proficiency": 5 },
      { "name": "PostgreSQL", "proficiency": 5 },
      { "name": "Kafka", "proficiency": 4 },
      { "name": "gRPC", "proficiency": 4 }
    ]
  }'
```

### Response Body (200 OK)

Returns the updated `CandidateResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid field values. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Attempting to update a profile that does not belong to the authenticated user. |
| 404 | `NOT_FOUND` | Candidate does not exist. |

---

## 7.4 GET /candidates/{candidate_id}/matches

Get AI-computed job matches for a candidate. Sorted by match score descending.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (must be the candidate themselves) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `candidate_id` -- the candidate ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `min_score` | `int` | No | Minimum match score (0-100). Default: 0. |
| `remote_type` | `string` | No | Filter by remote_type. |
| `department` | `string` | No | Filter by department. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/candidates/cand_abc123/matches?min_score=80&limit=10" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class CandidateMatchListResponse(BaseModel):
    data: List[CandidateMatch]
    pagination: PaginationMeta
    candidate_id: str

class CandidateMatch(BaseModel):
    job: JobSummary
    score: int
    breakdown: MatchBreakdown
    has_applied: bool
    computed_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "job": {
        "id": "job_abc123",
        "title": "Senior Backend Engineer",
        "company": {
          "id": "co_xyz789",
          "name": "Acme Inc",
          "slug": "acme-inc",
          "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
          "stage": "series_a",
          "employee_count": 45
        },
        "department": "engineering",
        "seniority": "senior",
        "employment_type": "full_time",
        "salary_min": 160000,
        "salary_max": 200000,
        "salary_currency": "USD",
        "location": "San Francisco, CA",
        "remote_type": "remote",
        "skills": ["Go", "Python", "PostgreSQL"],
        "source": "connected",
        "is_verified": true,
        "status": "active",
        "match_score": 96,
        "posted_at": "2026-03-25T10:00:00Z",
        "created_at": "2026-03-25T10:00:00Z",
        "updated_at": "2026-03-27T14:00:00Z"
      },
      "score": 96,
      "breakdown": {
        "skills": 95,
        "experience": 98,
        "seniority": 100,
        "logistics": 90,
        "salary": 92
      },
      "has_applied": false,
      "computed_at": "2026-03-28T12:00:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJzIjoiOTMiLCJpZCI6ImpvYl9kZWYifQ=="
  },
  "candidate_id": "cand_abc123",
  "request_id": "req_cmm_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Attempting to view matches for a different candidate. |
| 404 | `NOT_FOUND` | Candidate does not exist. |

---

# 8. Applications Endpoints

Manage job applications. An application links a candidate to a job and tracks the hiring stage.

## 8.1 POST /applications

Submit a new application.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: candidate) |
| **Rate limit** | 20 applications per hour per candidate |

### Request Body

```python
class CreateApplicationRequest(BaseModel):
    job_id: str                                    # Required. The job to apply to.
    cover_letter: Optional[str] = None             # Optional. Max 5000 chars.
    custom_answers: Optional[Dict[str, str]] = None  # Optional. Keys are question IDs, values are answers.
                                                       # Each answer max 2000 chars.
    resume_id: Optional[str] = None                # Optional. Use a specific uploaded resume.
                                                    # Default: use the candidate's current resume.
    source: str = "aggregated"                     # "direct" (from company board), "aggregated" (from kova.sh),
                                                    # "referral" (via referral link).
    referral_code: Optional[str] = None            # Optional. Referral tracking code.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/applications \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "job_id": "job_abc123",
    "cover_letter": "I am excited about this opportunity because...",
    "custom_answers": {
      "q1": "I am interested in Acme because of your work on developer tooling."
    },
    "source": "aggregated"
  }'
```

### Response Body (201 Created)

```python
class ApplicationResponse(BaseModel):
    id: str                                 # Application ID (e.g., "app_abc123").
    job_id: str
    job: JobSummary
    candidate_id: str
    board_id: Optional[str]
    match_score: Optional[int]              # AI match score at time of application.
    stage: str                              # Current stage.
    cover_letter: Optional[str]
    custom_answers: Optional[Dict[str, str]]
    source: str
    applied_at: datetime
    updated_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "app_new789",
  "job_id": "job_abc123",
  "job": {
    "id": "job_abc123",
    "title": "Senior Backend Engineer",
    "company": {
      "id": "co_xyz789",
      "name": "Acme Inc",
      "slug": "acme-inc",
      "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
      "stage": "series_a",
      "employee_count": 45
    },
    "department": "engineering",
    "seniority": "senior",
    "employment_type": "full_time",
    "salary_min": 160000,
    "salary_max": 200000,
    "salary_currency": "USD",
    "location": "San Francisco, CA",
    "remote_type": "remote",
    "skills": ["Go", "Python", "PostgreSQL"],
    "source": "connected",
    "is_verified": true,
    "status": "active",
    "match_score": null,
    "posted_at": "2026-03-25T10:00:00Z",
    "created_at": "2026-03-25T10:00:00Z",
    "updated_at": "2026-03-27T14:00:00Z"
  },
  "candidate_id": "cand_abc123",
  "board_id": null,
  "match_score": 96,
  "stage": "applied",
  "cover_letter": "I am excited about this opportunity because...",
  "custom_answers": {
    "q1": "I am interested in Acme because of your work on developer tooling."
  },
  "source": "aggregated",
  "applied_at": "2026-03-29T14:30:00Z",
  "updated_at": "2026-03-29T14:30:00Z",
  "request_id": "req_apc_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing job_id, cover letter too long, required custom question not answered. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 404 | `NOT_FOUND` | Job does not exist or is not active. |
| 409 | `CONFLICT` | Candidate has already applied to this job. |
| 422 | `UNPROCESSABLE` | Job is archived/closed, candidate profile is incomplete (missing resume), or board does not accept platform applications. |
| 429 | `RATE_LIMITED` | Application rate limit exceeded. |

---

## 8.2 GET /applications

List applications. Candidates see their own applications. Companies see applications for their jobs.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:read`) |
| **Rate limit** | 100 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `job_id` | `string` | No | Filter by job ID (company view). |
| `candidate_id` | `string` | No | Filter by candidate ID. Candidates can only use their own ID. |
| `stage` | `string` | No | Comma-separated. Values: `applied`, `reviewing`, `interview`, `offer`, `hired`, `rejected`, `withdrawn`. |
| `source` | `string` | No | Filter: `direct`, `aggregated`, `referral`. |
| `min_match_score` | `int` | No | Minimum match score (0-100). |
| `sort` | `string` | No | `newest` (default), `oldest`, `match_score`, `stage`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/applications?job_id=job_abc123&stage=applied,reviewing&sort=match_score&limit=20" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class ApplicationListResponse(BaseModel):
    data: List[ApplicationListItem]
    pagination: PaginationMeta

class ApplicationListItem(BaseModel):
    id: str
    job_id: str
    job_title: str
    company_name: str
    company_logo_url: Optional[str]
    candidate_id: str
    candidate_name: str                     # Visible to company only after application.
    candidate_headline: Optional[str]
    match_score: Optional[int]
    stage: str
    source: str
    has_unread_messages: bool
    applied_at: datetime
    updated_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "app_def456",
      "job_id": "job_abc123",
      "job_title": "Senior Backend Engineer",
      "company_name": "Acme Inc",
      "company_logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
      "candidate_id": "cand_abc123",
      "candidate_name": "Sarah Chen",
      "candidate_headline": "Staff Engineer at Stripe",
      "match_score": 96,
      "stage": "applied",
      "source": "aggregated",
      "has_unread_messages": false,
      "applied_at": "2026-03-29T14:30:00Z",
      "updated_at": "2026-03-29T14:30:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_apl_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Candidate trying to view applications for a job they didn't apply to. Company trying to view applications for a job in a different workspace. |

---

## 8.3 GET /applications/{application_id}

Retrieve a single application by ID.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:read`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `application_id` -- the application ID |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/applications/app_def456 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

Returns the full `ApplicationResponse` model (see section 8.1).

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not the applicant or a member of the job's workspace. |
| 404 | `NOT_FOUND` | Application does not exist. |

---

## 8.4 PATCH /applications/{application_id}

Update an application. Used to advance/reject candidates through hiring stages.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:write`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `application_id` -- the application ID |

### Request Body

```python
class UpdateApplicationRequest(BaseModel):
    stage: Optional[str] = None                # New stage. Values: "applied", "reviewing", "interview",
                                                # "offer", "hired", "rejected", "withdrawn".
                                                # Company users can set any stage.
                                                # Candidates can only set "withdrawn".
    rejection_reason: Optional[str] = None     # Optional. Required when stage is "rejected". Max 500 chars.
```

### Example Request (Company advancing a candidate)

```bash
curl -X PATCH https://api.kova.sh/v1/applications/app_def456 \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "stage": "interview"
  }'
```

### Example Request (Candidate withdrawing)

```bash
curl -X PATCH https://api.kova.sh/v1/applications/app_def456 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "stage": "withdrawn"
  }'
```

### Response Body (200 OK)

Returns the updated `ApplicationResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid stage value, missing rejection_reason when rejecting. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Candidate trying to set a stage other than "withdrawn". Company user without `applications:write` scope. |
| 404 | `NOT_FOUND` | Application does not exist. |
| 422 | `UNPROCESSABLE` | Invalid stage transition (e.g., moving from "hired" back to "applied"). |

---

# 9. Messages Endpoints

Messages are scoped to an application context. Every message thread is between a candidate and a company, in the context of a specific application.

## 9.1 GET /applications/{application_id}/messages

List all messages in an application thread.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:read`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `application_id` -- the application ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 50. |
| `order` | `string` | No | `asc` (oldest first, default) or `desc` (newest first). |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/applications/app_def456/messages?limit=50&order=asc" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class MessageListResponse(BaseModel):
    data: List[MessageResponse]
    pagination: PaginationMeta
    application_id: str

class MessageResponse(BaseModel):
    id: str                              # Message ID (e.g., "msg_abc123").
    application_id: str
    sender_type: str                     # "company", "candidate", "system".
    sender_id: Optional[str]             # User ID of sender. Null for system messages.
    sender_name: Optional[str]           # Display name of sender.
    body: str                            # Message content. Markdown supported.
    attachments: List[Attachment]
    is_email: bool                       # True if this message was sent/received via email.
    read_at: Optional[datetime]          # Null if unread.
    created_at: datetime

class Attachment(BaseModel):
    filename: str
    url: str                             # Signed download URL. Expires in 1 hour.
    size: int                            # File size in bytes.
    content_type: str                    # MIME type.
```

### Example Response

```json
{
  "data": [
    {
      "id": "msg_001",
      "application_id": "app_def456",
      "sender_type": "system",
      "sender_id": null,
      "sender_name": "Kova",
      "body": "Sarah Chen applied for Senior Backend Engineer. Match score: 96%.",
      "attachments": [],
      "is_email": false,
      "read_at": "2026-03-29T14:35:00Z",
      "created_at": "2026-03-29T14:30:00Z"
    },
    {
      "id": "msg_002",
      "application_id": "app_def456",
      "sender_type": "company",
      "sender_id": "usr_hiring123",
      "sender_name": "Alex from Acme",
      "body": "Hi Sarah! Thanks for applying. We'd love to schedule a call. Are you available this week?",
      "attachments": [],
      "is_email": false,
      "read_at": "2026-03-29T16:00:00Z",
      "created_at": "2026-03-29T15:00:00Z"
    },
    {
      "id": "msg_003",
      "application_id": "app_def456",
      "sender_type": "candidate",
      "sender_id": "usr_abc123",
      "sender_name": "Sarah Chen",
      "body": "Thanks Alex! I'm available Thursday or Friday afternoon.",
      "attachments": [],
      "is_email": true,
      "read_at": null,
      "created_at": "2026-03-29T16:30:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "application_id": "app_def456",
  "request_id": "req_msl_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not the applicant or a member of the job's workspace. |
| 404 | `NOT_FOUND` | Application does not exist. |

---

## 9.2 POST /applications/{application_id}/messages

Send a message in an application thread. The message is delivered in-app and via email to the recipient.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:write`) |
| **Rate limit** | 60 requests per minute |
| **Path parameter** | `application_id` -- the application ID |

### Request Body

```python
class CreateMessageRequest(BaseModel):
    body: str                                    # Required. Min 1 char, max 10000 chars. Markdown supported.
    attachments: Optional[List[AttachmentUpload]] = None  # Optional. Max 5 attachments.

class AttachmentUpload(BaseModel):
    filename: str                                # Max 200 chars.
    content_type: str                            # MIME type. Allowed: pdf, docx, png, jpg, txt.
    size: int                                    # File size in bytes. Max 10 MB per file.
    upload_url: str                              # Pre-signed upload URL (obtained via a separate upload endpoint).
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/applications/app_def456/messages \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "body": "Hi Sarah! Thanks for applying. We'\''d love to schedule a call. Are you available this week?"
  }'
```

### Response Body (201 Created)

Returns the created `MessageResponse` (see section 9.1).

### Example Response

```json
{
  "id": "msg_new456",
  "application_id": "app_def456",
  "sender_type": "company",
  "sender_id": "usr_hiring123",
  "sender_name": "Alex from Acme",
  "body": "Hi Sarah! Thanks for applying. We'd love to schedule a call. Are you available this week?",
  "attachments": [],
  "is_email": false,
  "read_at": null,
  "created_at": "2026-03-29T15:00:00Z",
  "request_id": "req_msc_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Empty body, body too long, too many attachments, attachment too large. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not the applicant or a member of the job's workspace. |
| 404 | `NOT_FOUND` | Application does not exist. |

---

## 9.3 PATCH /messages/{message_id}/read

Mark a message as read.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token |
| **Rate limit** | 300 requests per minute |
| **Path parameter** | `message_id` -- the message ID |

### Request Body

None required.

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/messages/msg_003/read \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```json
{
  "id": "msg_003",
  "read_at": "2026-03-29T17:00:00Z",
  "request_id": "req_msr_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Message does not belong to an application the user is involved in. |
| 404 | `NOT_FOUND` | Message does not exist. |

---

# 10. Interviews Endpoints

Manage interviews (async video, written assessments, AI live) tied to applications.

## 10.1 POST /interviews

Create a new interview for an application.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:write`) |
| **Rate limit** | 30 requests per minute |

### Request Body

```python
class CreateInterviewRequest(BaseModel):
    application_id: str                            # Required. The application this interview is for.
    type: str                                      # Required. "async_video", "written", "ai_live".
    questions: List[InterviewQuestion]              # Required. Min 1, max 10 questions.
    expires_in_hours: int = 168                    # Optional. How many hours the candidate has to complete.
                                                    # Default: 168 (7 days). Range: 1-720 (30 days).
    instructions: Optional[str] = None             # Optional. Instructions shown to the candidate. Max 2000 chars.

class InterviewQuestion(BaseModel):
    question: str                                  # Required. The question text. Max 1000 chars.
    time_limit_seconds: Optional[int] = None       # Optional. Per-question time limit. For async_video: max 120.
                                                    # For written: no hard limit (informational).
    rubric: Optional[str] = None                   # Optional. Evaluation rubric for AI scoring. Max 500 chars.
                                                    # Not shown to candidate.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/interviews \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "application_id": "app_def456",
    "type": "async_video",
    "questions": [
      {
        "question": "Tell us about a challenging technical problem you solved recently.",
        "time_limit_seconds": 120,
        "rubric": "Look for: problem decomposition, technical depth, communication clarity."
      },
      {
        "question": "Why are you interested in joining Acme?",
        "time_limit_seconds": 90,
        "rubric": "Look for: genuine interest, research done on company, alignment with role."
      },
      {
        "question": "Describe your experience with distributed systems.",
        "time_limit_seconds": 120,
        "rubric": "Look for: specific technologies, scale, real-world examples."
      }
    ],
    "expires_in_hours": 120,
    "instructions": "Please find a quiet place with good lighting. Each answer has a time limit shown on screen. You can re-record each answer once."
  }'
```

### Response Body (201 Created)

```python
class InterviewResponse(BaseModel):
    id: str                              # Interview ID (e.g., "int_abc123").
    application_id: str
    type: str                            # "async_video", "written", "ai_live".
    status: str                          # "pending", "in_progress", "completed", "expired".
    questions: List[InterviewQuestionResponse]
    responses: Optional[List[InterviewResponseItem]]  # Null until candidate responds.
    ai_report: Optional[AIInterviewReport]            # Null until AI processes responses.
    instructions: Optional[str]
    started_at: Optional[datetime]
    completed_at: Optional[datetime]
    expires_at: datetime
    created_at: datetime
    request_id: str

class InterviewQuestionResponse(BaseModel):
    index: int                           # 0-based question index.
    question: str
    time_limit_seconds: Optional[int]

class InterviewResponseItem(BaseModel):
    question_index: int
    video_url: Optional[str]             # Signed URL for video responses. Null for written type.
    transcript: Optional[str]            # AI-generated transcript of video. Null until processed.
    text_response: Optional[str]         # Written response text. Null for video type.
    duration_seconds: Optional[int]      # Duration of video response.
    submitted_at: datetime

class AIInterviewReport(BaseModel):
    overall_recommendation: str          # "strong_yes", "yes", "maybe", "no", "strong_no".
    overall_score: int                   # 0-100.
    summary: str                         # 2-3 sentence summary of candidate performance.
    per_question: List[QuestionAnalysis]
    strengths: List[str]                 # Key strengths identified.
    concerns: List[str]                  # Concerns or gaps identified.
    suggested_follow_ups: List[str]      # Suggested follow-up questions for next round.
    processed_at: datetime

class QuestionAnalysis(BaseModel):
    question_index: int
    score: int                           # 0-100 score for this question.
    summary: str                         # 2-3 sentence summary of the answer.
    key_points: List[str]                # Extracted talking points.
    rubric_evaluation: Optional[str]     # Evaluation against the provided rubric.
```

### Example Response

```json
{
  "id": "int_new789",
  "application_id": "app_def456",
  "type": "async_video",
  "status": "pending",
  "questions": [
    {
      "index": 0,
      "question": "Tell us about a challenging technical problem you solved recently.",
      "time_limit_seconds": 120
    },
    {
      "index": 1,
      "question": "Why are you interested in joining Acme?",
      "time_limit_seconds": 90
    },
    {
      "index": 2,
      "question": "Describe your experience with distributed systems.",
      "time_limit_seconds": 120
    }
  ],
  "responses": null,
  "ai_report": null,
  "instructions": "Please find a quiet place with good lighting...",
  "started_at": null,
  "completed_at": null,
  "expires_at": "2026-04-03T14:30:00Z",
  "created_at": "2026-03-29T14:30:00Z",
  "request_id": "req_ic_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing application_id, no questions, too many questions, invalid type, time limit out of range. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Application belongs to a different workspace. |
| 404 | `NOT_FOUND` | Application does not exist. |
| 409 | `CONFLICT` | An interview of this type already exists for this application and is not expired. |
| 422 | `UNPROCESSABLE` | Application is in a stage that does not support interviews (e.g., rejected, withdrawn). Video interviews not enabled for this license. |

---

## 10.2 GET /interviews/{interview_id}

Retrieve a single interview with its responses and AI report.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:read`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `interview_id` -- the interview ID |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/interviews/int_abc123 \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

Returns the full `InterviewResponse` model (see section 10.1). When the interview is completed, `responses` and `ai_report` are populated.

### Example Response (completed interview)

```json
{
  "id": "int_abc123",
  "application_id": "app_def456",
  "type": "async_video",
  "status": "completed",
  "questions": [
    { "index": 0, "question": "Tell us about a challenging technical problem...", "time_limit_seconds": 120 },
    { "index": 1, "question": "Why are you interested in joining Acme?", "time_limit_seconds": 90 },
    { "index": 2, "question": "Describe your experience with distributed systems.", "time_limit_seconds": 120 }
  ],
  "responses": [
    {
      "question_index": 0,
      "video_url": "https://cdn.kova.sh/interviews/int_abc123/q0.mp4?sig=...",
      "transcript": "Sure, one of the most challenging problems I worked on was...",
      "text_response": null,
      "duration_seconds": 108,
      "submitted_at": "2026-03-30T10:05:00Z"
    },
    {
      "question_index": 1,
      "video_url": "https://cdn.kova.sh/interviews/int_abc123/q1.mp4?sig=...",
      "transcript": "I've been following Acme's work on...",
      "text_response": null,
      "duration_seconds": 72,
      "submitted_at": "2026-03-30T10:08:00Z"
    },
    {
      "question_index": 2,
      "video_url": "https://cdn.kova.sh/interviews/int_abc123/q2.mp4?sig=...",
      "transcript": "At Stripe, I built and maintained...",
      "text_response": null,
      "duration_seconds": 115,
      "submitted_at": "2026-03-30T10:12:00Z"
    }
  ],
  "ai_report": {
    "overall_recommendation": "strong_yes",
    "overall_score": 92,
    "summary": "Sarah demonstrated deep technical expertise in distributed systems with concrete examples from Stripe. Her communication is clear and structured. Strong alignment with the role requirements.",
    "per_question": [
      {
        "question_index": 0,
        "score": 90,
        "summary": "Described a complex data pipeline migration at Stripe with clear problem-solution structure.",
        "key_points": ["Led migration of 2TB pipeline", "Zero-downtime approach", "Used Kafka for event sourcing"],
        "rubric_evaluation": "Strong problem decomposition and technical depth. Excellent communication."
      },
      {
        "question_index": 1,
        "score": 88,
        "summary": "Showed genuine research on Acme's product and clear alignment with infrastructure challenges.",
        "key_points": ["Familiar with Acme's open-source tools", "Excited about scale challenges", "Culture fit signals"],
        "rubric_evaluation": "Genuine interest with specific examples. Good research."
      },
      {
        "question_index": 2,
        "score": 95,
        "summary": "Extensive hands-on experience with distributed systems at scale, including specific technologies.",
        "key_points": ["Built systems handling 1M+ req/s", "Experience with Kafka, gRPC, Kubernetes", "Designed multi-region failover"],
        "rubric_evaluation": "Exceptional depth. Real-world examples at significant scale."
      }
    ],
    "strengths": [
      "Deep distributed systems expertise with real scale experience",
      "Clear, structured communication style",
      "Strong alignment with role requirements"
    ],
    "concerns": [
      "No mention of Go experience (primary language at Acme)"
    ],
    "suggested_follow_ups": [
      "Ask about experience with Go specifically",
      "Discuss leadership experience and mentoring",
      "Explore salary expectations"
    ],
    "processed_at": "2026-03-30T10:15:00Z"
  },
  "instructions": "Please find a quiet place with good lighting...",
  "started_at": "2026-03-30T10:00:00Z",
  "completed_at": "2026-03-30T10:12:00Z",
  "expires_at": "2026-04-03T14:30:00Z",
  "created_at": "2026-03-29T14:30:00Z",
  "request_id": "req_ig_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not the candidate or a member of the job's workspace. |
| 404 | `NOT_FOUND` | Interview does not exist. |

---

## 10.3 PATCH /interviews/{interview_id}

Update an interview. Companies can cancel or extend the deadline. Candidates submit responses through this endpoint.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:write`) |
| **Rate limit** | 30 requests per minute |
| **Path parameter** | `interview_id` -- the interview ID |

### Request Body

```python
class UpdateInterviewRequest(BaseModel):
    # Company actions:
    status: Optional[str] = None                   # "expired" to cancel the interview.
    extend_hours: Optional[int] = None             # Add more time. Range: 1-720.

    # Candidate actions (submitting responses):
    responses: Optional[List[SubmitResponse]] = None

class SubmitResponse(BaseModel):
    question_index: int                            # Which question this answers.
    video_upload_id: Optional[str] = None          # Upload ID for video response (from upload endpoint).
    text_response: Optional[str] = None            # Written response. Max 5000 chars.
```

### Example Request (Candidate submitting a written response)

```bash
curl -X PATCH https://api.kova.sh/v1/interviews/int_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "responses": [
      {
        "question_index": 0,
        "text_response": "One of the most challenging problems I solved was..."
      }
    ]
  }'
```

### Example Request (Company extending deadline)

```bash
curl -X PATCH https://api.kova.sh/v1/interviews/int_abc123 \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "extend_hours": 48
  }'
```

### Response Body (200 OK)

Returns the updated `InterviewResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid question_index, missing both video and text response, text too long. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not the candidate (for responses) or company member (for status/extend). |
| 404 | `NOT_FOUND` | Interview does not exist. |
| 422 | `UNPROCESSABLE` | Interview has expired, already completed, or already cancelled. Candidate submitting video for a written interview or vice versa. |

---

# 11. Board Sync Endpoints

These endpoints power the bidirectional sync between the OSS job board and Kova Cloud. Authenticated via license key.

## 11.1 POST /sync/jobs

Push job changes from the OSS board to Kova Cloud. Called by the board whenever a job is created, updated, or archived.

| Attribute | Value |
|-----------|-------|
| **Auth required** | License key |
| **Rate limit** | 10,000 requests per minute per key |

### Request Body

```python
class SyncJobsRequest(BaseModel):
    events: List[SyncJobEvent]                     # Required. Min 1, max 100 events per request.
    idempotency_key: str                           # Required. Unique key per batch. Max 64 chars.

class SyncJobEvent(BaseModel):
    event_type: str                                # "job.created", "job.updated", "job.archived",
                                                    # "company.updated", "application.stage_changed",
                                                    # "board.heartbeat", "board.visibility_changed".
    event_id: str                                  # Unique event ID. Used for deduplication.
    timestamp: datetime                            # When the event occurred on the board.
    data: Dict[str, Any]                           # Event-specific payload. See below.

# Event payloads:
# job.created: Full job object (title, description, salary, skills, etc.)
# job.updated: { job_id, changed_fields: { field: new_value, ... }, updated_at }
# job.archived: { job_id, status: "archived" }
# company.updated: { changed_fields: { field: new_value, ... } }
# application.stage_changed: { application_id, new_stage, changed_at }
# board.heartbeat: { board_url, job_count, uptime_seconds }
# board.visibility_changed: { visibility: "all_jobs" | "selected_jobs" | "none" }
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/sync/jobs \
  -H "X-License-Key: KOVA-A1B2C-D3E4F-G5H6I-J7K8L" \
  -H "Content-Type: application/json" \
  -d '{
    "events": [
      {
        "event_type": "job.created",
        "event_id": "evt_board_001",
        "timestamp": "2026-03-29T14:30:00Z",
        "data": {
          "title": "Platform Engineer",
          "description": "Join our platform team...",
          "department": "engineering",
          "seniority": "senior",
          "employment_type": "full_time",
          "salary_min": 170000,
          "salary_max": 220000,
          "salary_currency": "USD",
          "location": "Remote",
          "remote_type": "remote",
          "skills": ["Go", "Kubernetes", "Terraform"],
          "show_on_platform": true
        }
      }
    ],
    "idempotency_key": "idem_board_batch_20260329_001"
  }'
```

### Response Body (200 OK)

```python
class SyncJobsResponse(BaseModel):
    accepted: int                          # Number of events accepted.
    rejected: int                          # Number of events rejected (e.g., duplicates).
    results: List[SyncEventResult]
    request_id: str

class SyncEventResult(BaseModel):
    event_id: str
    status: str                            # "accepted", "duplicate", "rejected".
    resource_id: Optional[str]             # Cloud-side resource ID (e.g., job_id).
    error: Optional[str]                   # Error message if rejected.
```

### Example Response

```json
{
  "accepted": 1,
  "rejected": 0,
  "results": [
    {
      "event_id": "evt_board_001",
      "status": "accepted",
      "resource_id": "job_cloud_456",
      "error": null
    }
  ],
  "request_id": "req_sj_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Empty events array, too many events, missing idempotency_key. |
| 401 | `UNAUTHORIZED` | Invalid or revoked license key. |
| 429 | `RATE_LIMITED` | Too many sync requests. |

---

## 11.2 POST /sync/pull

Pull any missed updates from Kova Cloud. Called by the board every 5 minutes as a fallback for missed webhook deliveries.

| Attribute | Value |
|-----------|-------|
| **Auth required** | License key |
| **Rate limit** | 10,000 requests per minute per key |

### Request Body

```python
class SyncPullRequest(BaseModel):
    since: datetime                        # Required. Pull events since this timestamp. ISO 8601.
    event_types: Optional[List[str]] = None  # Optional. Filter by event type. Default: all types.
    limit: int = 100                       # Optional. Max events to return. Range: 1-500.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/sync/pull \
  -H "X-License-Key: KOVA-A1B2C-D3E4F-G5H6I-J7K8L" \
  -H "Content-Type: application/json" \
  -d '{
    "since": "2026-03-29T14:00:00Z",
    "event_types": ["application.created", "application.updated", "candidate.matched"],
    "limit": 100
  }'
```

### Response Body (200 OK)

```python
class SyncPullResponse(BaseModel):
    events: List[SyncPullEvent]
    has_more: bool                         # True if there are more events to pull.
    next_since: Optional[datetime]         # Use this as the `since` parameter for the next pull.
    request_id: str

class SyncPullEvent(BaseModel):
    event_type: str                        # "application.created", "application.updated", "candidate.matched".
    event_id: str
    timestamp: datetime
    data: Dict[str, Any]                   # Event-specific payload.
```

### Example Response

```json
{
  "events": [
    {
      "event_type": "application.created",
      "event_id": "evt_cloud_001",
      "timestamp": "2026-03-29T14:15:00Z",
      "data": {
        "application_id": "app_xyz789",
        "job_id": "job_cloud_456",
        "candidate_name": "David Rodriguez",
        "candidate_email": "david@example.com",
        "resume_url": "https://cdn.kova.sh/resumes/cand_xyz/resume.pdf?sig=...",
        "match_score": 88,
        "custom_answers": {},
        "source": "aggregated"
      }
    }
  ],
  "has_more": false,
  "next_since": "2026-03-29T14:15:00Z",
  "request_id": "req_sp_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing `since`, invalid datetime, limit out of range. |
| 401 | `UNAUTHORIZED` | Invalid license key. |
| 429 | `RATE_LIMITED` | Too many pull requests. |

---

## 11.3 POST /boards/register

Register a new board instance. Called once when the board first connects to Kova Cloud. Handles company claiming and profile merging.

| Attribute | Value |
|-----------|-------|
| **Auth required** | License key |
| **Rate limit** | 10 requests per minute per key |

### Request Body

```python
class BoardRegisterRequest(BaseModel):
    company_name: str                      # Required. Max 200 chars.
    website: HttpUrl                       # Required. Used for company matching/claiming.
    company_description: Optional[str] = None  # Max 5000 chars.
    company_logo: Optional[HttpUrl] = None
    company_industry: Optional[str] = None     # Max 100 chars.
    company_size: Optional[int] = None         # Employee count.
    board_url: HttpUrl                     # Required. Where the board is deployed.
    board_version: str                     # Required. Semantic version.
    platform_visibility: str = "all_jobs"  # "all_jobs", "selected_jobs", "none".
    accept_platform_applications: bool = True
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/boards/register \
  -H "X-License-Key: KOVA-A1B2C-D3E4F-G5H6I-J7K8L" \
  -H "Content-Type: application/json" \
  -d '{
    "company_name": "Acme Inc",
    "website": "https://acme.com",
    "company_description": "Building the future of infrastructure.",
    "company_logo": "https://acme.com/logo.png",
    "company_industry": "Developer Tools",
    "company_size": 45,
    "board_url": "https://careers.acme.com",
    "board_version": "1.2.0",
    "platform_visibility": "all_jobs",
    "accept_platform_applications": true
  }'
```

### Response Body (201 Created)

```python
class BoardRegisterResponse(BaseModel):
    board_id: str
    company_id: str
    company_claimed: bool                  # True if an existing scraped company was matched and claimed.
    company_source: str                    # "connected" (new or claimed).
    workspace_id: str
    sync_endpoint: str
    features: LicenseFeatures
    request_id: str
```

### Example Response

```json
{
  "board_id": "brd_new123",
  "company_id": "co_xyz789",
  "company_claimed": true,
  "company_source": "connected",
  "workspace_id": "ws_xyz789",
  "sync_endpoint": "wss://sync.kova.sh/v1/boards/brd_new123",
  "features": {
    "job_distribution": true,
    "ai_matching": true,
    "platform_applications": true,
    "analytics": true,
    "email_delegation": true,
    "video_interviews": false
  },
  "request_id": "req_br_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing company_name or website or board_url. |
| 401 | `UNAUTHORIZED` | Invalid license key. |
| 409 | `CONFLICT` | A board is already registered with this license key. Use `POST /licenses/validate` to reconnect. |

---

# 12. Analytics Endpoints

Read-only endpoints for analytics data. All analytics are computed asynchronously and cached.

## 12.1 GET /analytics/jobs/{job_id}

Get analytics for a specific job.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `analytics:read`) |
| **Rate limit** | 100 requests per minute |
| **Path parameter** | `job_id` -- the job ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `period` | `string` | No | `7d`, `30d`, `90d`, `all`. Default: `30d`. |
| `granularity` | `string` | No | `day`, `week`, `month`. Default: `day`. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/analytics/jobs/job_abc123?period=30d&granularity=day" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class JobAnalyticsResponse(BaseModel):
    job_id: str
    period: str
    summary: JobAnalyticsSummary
    timeseries: List[JobAnalyticsDataPoint]
    sources: List[SourceBreakdown]
    request_id: str

class JobAnalyticsSummary(BaseModel):
    total_views: int
    total_clicks: int
    total_applies: int
    conversion_rate: float                 # applies / views as a percentage.
    avg_match_score: Optional[float]       # Average match score of applicants.
    top_match_score: Optional[int]

class JobAnalyticsDataPoint(BaseModel):
    date: str                              # ISO 8601 date.
    views: int
    clicks: int
    applies: int

class SourceBreakdown(BaseModel):
    source: str                            # "direct" (board traffic), "platform" (kova.sh), "search_engine", "social", "referral".
    views: int
    clicks: int
    applies: int
```

### Example Response

```json
{
  "job_id": "job_abc123",
  "period": "30d",
  "summary": {
    "total_views": 1247,
    "total_clicks": 312,
    "total_applies": 28,
    "conversion_rate": 2.24,
    "avg_match_score": 78.5,
    "top_match_score": 96
  },
  "timeseries": [
    { "date": "2026-03-01", "views": 42, "clicks": 11, "applies": 1 },
    { "date": "2026-03-02", "views": 38, "clicks": 9, "applies": 0 },
    { "date": "2026-03-03", "views": 55, "clicks": 14, "applies": 2 }
  ],
  "sources": [
    { "source": "platform", "views": 843, "clicks": 215, "applies": 19 },
    { "source": "direct", "views": 287, "clicks": 68, "applies": 7 },
    { "source": "search_engine", "views": 98, "clicks": 24, "applies": 2 },
    { "source": "social", "views": 14, "clicks": 4, "applies": 0 },
    { "source": "referral", "views": 5, "clicks": 1, "applies": 0 }
  ],
  "request_id": "req_anj_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Job belongs to a different workspace. |
| 404 | `NOT_FOUND` | Job does not exist. |

---

## 12.2 GET /analytics/board

Get aggregate analytics across all jobs for the current workspace/board.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `analytics:read`) |
| **Rate limit** | 60 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `period` | `string` | No | `7d`, `30d`, `90d`, `all`. Default: `30d`. |
| `granularity` | `string` | No | `day`, `week`, `month`. Default: `day`. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/analytics/board?period=30d" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class BoardAnalyticsResponse(BaseModel):
    workspace_id: str
    period: str
    summary: BoardAnalyticsSummary
    timeseries: List[BoardAnalyticsDataPoint]
    top_jobs: List[TopJobAnalytics]            # Top 10 jobs by views.
    funnel: HiringFunnel
    request_id: str

class BoardAnalyticsSummary(BaseModel):
    total_jobs: int                            # Active jobs.
    total_views: int
    total_applies: int
    total_candidates: int                      # Unique candidates.
    avg_time_to_first_response_hours: Optional[float]
    conversion_rate: float

class BoardAnalyticsDataPoint(BaseModel):
    date: str
    views: int
    applies: int
    new_candidates: int

class TopJobAnalytics(BaseModel):
    job_id: str
    title: str
    views: int
    applies: int
    conversion_rate: float

class HiringFunnel(BaseModel):
    applied: int
    reviewing: int
    interview: int
    offer: int
    hired: int
    rejected: int
    withdrawn: int
```

### Example Response

```json
{
  "workspace_id": "ws_xyz789",
  "period": "30d",
  "summary": {
    "total_jobs": 6,
    "total_views": 4832,
    "total_applies": 156,
    "total_candidates": 142,
    "avg_time_to_first_response_hours": 18.5,
    "conversion_rate": 3.23
  },
  "timeseries": [
    { "date": "2026-03-01", "views": 167, "applies": 5, "new_candidates": 4 },
    { "date": "2026-03-02", "views": 152, "applies": 4, "new_candidates": 3 }
  ],
  "top_jobs": [
    { "job_id": "job_abc123", "title": "Senior Backend Engineer", "views": 1247, "applies": 28, "conversion_rate": 2.24 },
    { "job_id": "job_def456", "title": "Platform Engineer", "views": 982, "applies": 21, "conversion_rate": 2.14 }
  ],
  "funnel": {
    "applied": 156,
    "reviewing": 42,
    "interview": 18,
    "offer": 5,
    "hired": 3,
    "rejected": 87,
    "withdrawn": 12
  },
  "request_id": "req_anb_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | API key lacks `analytics:read` scope. |

---

## 12.3 GET /analytics/platform

Platform-wide analytics. Admin only.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 30 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `period` | `string` | No | `7d`, `30d`, `90d`, `all`. Default: `30d`. |
| `granularity` | `string` | No | `day`, `week`, `month`. Default: `day`. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/analytics/platform?period=30d" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class PlatformAnalyticsResponse(BaseModel):
    period: str
    summary: PlatformSummary
    timeseries: List[PlatformDataPoint]
    conversion_funnel: ConversionFunnel
    source_breakdown: SourceStats
    request_id: str

class PlatformSummary(BaseModel):
    total_jobs: int
    total_companies: int
    total_candidates: int
    total_boards: int
    total_applications: int
    active_boards_7d: int                  # Boards that synced in the last 7 days.
    new_today: PlatformDailyNew

class PlatformDailyNew(BaseModel):
    companies: int
    jobs: int
    candidates: int
    boards: int
    applications: int

class PlatformDataPoint(BaseModel):
    date: str
    new_companies: int
    new_jobs: int
    new_candidates: int
    new_boards: int
    new_applications: int

class ConversionFunnel(BaseModel):
    discovered: int                        # Companies found by scrapers.
    contacted: int                         # Companies entered outreach.
    replied: int                           # Companies that replied.
    deployed: int                          # Companies that deployed a board.
    active: int                            # Boards active in last 7 days.
    conversion_rate: float                 # discovered to deployed percentage.

class SourceStats(BaseModel):
    connected_jobs: int
    scraped_jobs: int
    manual_jobs: int
    connected_percentage: float
```

### Example Response

```json
{
  "period": "30d",
  "summary": {
    "total_jobs": 12847,
    "total_companies": 2341,
    "total_candidates": 48392,
    "total_boards": 847,
    "total_applications": 156283,
    "active_boards_7d": 623,
    "new_today": {
      "companies": 42,
      "jobs": 187,
      "candidates": 923,
      "boards": 12,
      "applications": 3421
    }
  },
  "timeseries": [
    {
      "date": "2026-03-01",
      "new_companies": 38,
      "new_jobs": 172,
      "new_candidates": 845,
      "new_boards": 10,
      "new_applications": 3102
    }
  ],
  "conversion_funnel": {
    "discovered": 14382,
    "contacted": 8291,
    "replied": 1204,
    "deployed": 847,
    "active": 623,
    "conversion_rate": 5.9
  },
  "source_breakdown": {
    "connected_jobs": 7708,
    "scraped_jobs": 3852,
    "manual_jobs": 1287,
    "connected_percentage": 60.0
  },
  "request_id": "req_anp_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

# 13. Webhooks Endpoints

Subscribe to events and receive HTTP POST callbacks when they occur.

## 13.1 POST /webhooks

Create a webhook subscription.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key (scope: `applications:write` or `jobs:write`) |
| **Rate limit** | 10 requests per minute |

### Request Body

```python
class CreateWebhookRequest(BaseModel):
    url: HttpUrl                           # Required. The endpoint that will receive webhook events.
                                            # Must be HTTPS in production.
    events: List[str]                      # Required. Non-empty list of event types to subscribe to.
                                            # Valid values:
                                            # "job.created", "job.updated", "job.archived",
                                            # "application.created", "application.updated",
                                            # "application.stage_changed",
                                            # "candidate.created", "candidate.matched",
                                            # "interview.completed", "interview.scored",
                                            # "board.connected", "board.disconnected",
                                            # "message.created".
    description: Optional[str] = None      # Optional. Max 200 chars.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/webhooks \
  -H "Authorization: Bearer kova_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://yourapp.com/hooks/kova",
    "events": ["application.created", "application.stage_changed", "interview.completed"],
    "description": "Production webhook for ATS integration"
  }'
```

### Response Body (201 Created)

```python
class WebhookResponse(BaseModel):
    id: str                                # Webhook ID (e.g., "wh_abc123").
    url: str
    events: List[str]
    secret: str                            # HMAC signing secret. Shown ONLY ONCE at creation time.
                                            # Use to verify webhook payloads.
    description: Optional[str]
    status: str                            # "active".
    workspace_id: str
    created_at: datetime
    request_id: str
```

### Example Response

```json
{
  "id": "wh_new456",
  "url": "https://yourapp.com/hooks/kova",
  "events": ["application.created", "application.stage_changed", "interview.completed"],
  "secret": "whsec_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "description": "Production webhook for ATS integration",
  "status": "active",
  "workspace_id": "ws_xyz789",
  "created_at": "2026-03-29T14:30:00Z",
  "request_id": "req_whc_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing URL, URL not HTTPS, empty events list, invalid event type. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Insufficient scope. |

---

## 13.2 GET /webhooks

List all webhook subscriptions for the current workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key |
| **Rate limit** | 100 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `string` | No | Filter: `active`, `disabled`. Default: all. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/webhooks?status=active" \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```python
class WebhookListResponse(BaseModel):
    data: List[WebhookListItem]
    pagination: PaginationMeta

class WebhookListItem(BaseModel):
    id: str
    url: str
    events: List[str]
    description: Optional[str]
    status: str
    last_triggered_at: Optional[datetime]
    last_status_code: Optional[int]        # HTTP status code of last delivery attempt.
    failure_count: int                     # Consecutive delivery failures. Webhook disabled at 10.
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "wh_abc123",
      "url": "https://yourapp.com/hooks/kova",
      "events": ["application.created", "application.stage_changed"],
      "description": "Production webhook",
      "status": "active",
      "last_triggered_at": "2026-03-29T14:00:00Z",
      "last_status_code": 200,
      "failure_count": 0,
      "created_at": "2026-02-01T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_whl_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |

---

## 13.3 DELETE /webhooks/{webhook_id}

Delete a webhook subscription.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token or API key |
| **Rate limit** | 10 requests per minute |
| **Path parameter** | `webhook_id` -- the webhook ID |

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/webhooks/wh_abc123 \
  -H "Authorization: Bearer kova_live_sk_..."
```

### Response Body (200 OK)

```json
{
  "id": "wh_abc123",
  "status": "deleted",
  "request_id": "req_whd_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 404 | `NOT_FOUND` | Webhook does not exist or belongs to a different workspace. |

---

# 14. Admin Endpoints

Internal endpoints for platform administration. All require `platform_admin` role or `admin:*` API key scope.

## 14.1 Scraper Management

### GET /admin/scrapers

List all scraper sources and their health status.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 30 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `string` | No | Filter: `healthy`, `degraded`, `failed`, `paused`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/admin/scrapers" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class ScraperListResponse(BaseModel):
    data: List[ScraperSource]
    pagination: PaginationMeta

class ScraperSource(BaseModel):
    id: str
    name: str                              # "crunchbase", "linkedin", "yc", "greenhouse", etc.
    source_type: str                       # "company_discovery", "job_scraping".
    status: str                            # "healthy", "degraded", "failed", "paused".
    frequency: str                         # "hourly", "every_6_hours", "daily", "weekly".
    last_run_at: Optional[datetime]
    last_run_status: Optional[str]         # "success", "partial", "failed".
    last_run_duration_seconds: Optional[int]
    success_rate_7d: float                 # Percentage success rate over last 7 days.
    items_discovered_7d: int               # Companies or jobs discovered in last 7 days.
    error_count_24h: int
    config: Dict[str, Any]                 # Source-specific configuration.
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "scr_crunchbase",
      "name": "crunchbase",
      "source_type": "company_discovery",
      "status": "healthy",
      "frequency": "daily",
      "last_run_at": "2026-03-29T06:00:00Z",
      "last_run_status": "success",
      "last_run_duration_seconds": 342,
      "success_rate_7d": 98.5,
      "items_discovered_7d": 127,
      "error_count_24h": 0,
      "config": {
        "rate_limit_per_second": 1,
        "proxy_enabled": true,
        "target_stages": ["seed", "series_a", "series_b"]
      },
      "created_at": "2025-10-01T10:00:00Z"
    },
    {
      "id": "scr_greenhouse",
      "name": "greenhouse",
      "source_type": "job_scraping",
      "status": "degraded",
      "frequency": "every_6_hours",
      "last_run_at": "2026-03-29T12:00:00Z",
      "last_run_status": "partial",
      "last_run_duration_seconds": 1205,
      "success_rate_7d": 82.3,
      "items_discovered_7d": 843,
      "error_count_24h": 7,
      "config": {
        "rate_limit_per_second": 2,
        "proxy_enabled": true,
        "max_companies_per_run": 500
      },
      "created_at": "2025-10-01T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_asc_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

### PATCH /admin/scrapers/{scraper_id}

Update scraper configuration, pause, or resume a source.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 10 requests per minute |
| **Path parameter** | `scraper_id` -- the scraper source ID |

### Request Body

```python
class UpdateScraperRequest(BaseModel):
    status: Optional[str] = None           # "paused" to pause, "healthy" to resume.
    frequency: Optional[str] = None        # "hourly", "every_6_hours", "daily", "weekly".
    config: Optional[Dict[str, Any]] = None  # Merge into existing config.
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/admin/scrapers/scr_greenhouse \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "status": "paused"
  }'
```

### Response Body (200 OK)

Returns the updated `ScraperSource`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid status or frequency. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |
| 404 | `NOT_FOUND` | Scraper source does not exist. |

---

### POST /admin/scrapers/{scraper_id}/run

Manually trigger a scraper run.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 5 requests per minute |
| **Path parameter** | `scraper_id` -- the scraper source ID |

### Request Body

```python
class TriggerScraperRequest(BaseModel):
    target_url: Optional[str] = None       # Optional. Specific URL to scrape (overrides default).
    company_id: Optional[str] = None       # Optional. Only scrape this company.
    full_run: bool = False                 # If true, ignore caching and re-scrape everything.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/admin/scrapers/scr_greenhouse/run \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{ "full_run": false }'
```

### Response Body (202 Accepted)

```json
{
  "scraper_job_id": "sj_abc123",
  "scraper_id": "scr_greenhouse",
  "status": "pending",
  "message": "Scraper run queued successfully.",
  "request_id": "req_asr_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |
| 404 | `NOT_FOUND` | Scraper source does not exist. |
| 409 | `CONFLICT` | A run for this scraper is already in progress. |

---

## 14.2 Outreach Management

### GET /admin/outreach/sequences

List all outreach email sequences.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 30 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `string` | No | `active`, `paused`, `archived`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/admin/outreach/sequences?status=active" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class OutreachSequenceListResponse(BaseModel):
    data: List[OutreachSequence]
    pagination: PaginationMeta

class OutreachSequence(BaseModel):
    id: str
    name: str
    trigger: str                           # "new_funded", "high_job_count", "manual".
    status: str                            # "active", "paused", "archived".
    steps: List[SequenceStep]
    stats: SequenceStats
    created_at: datetime

class SequenceStep(BaseModel):
    step_number: int
    delay_days: int                        # Days after previous step.
    subject_template: str
    body_template: str
    ai_personalize: bool                   # Whether AI generates a personalized opening line.

class SequenceStats(BaseModel):
    total_contacts: int
    sent: int
    delivered: int
    opened: int
    clicked: int
    replied: int
    converted: int                         # Deployed a board.
    unsubscribed: int
    bounced: int
    open_rate: float
    reply_rate: float
    conversion_rate: float
```

### Example Response

```json
{
  "data": [
    {
      "id": "seq_funded",
      "name": "New Funded Startup",
      "trigger": "new_funded",
      "status": "active",
      "steps": [
        {
          "step_number": 1,
          "delay_days": 0,
          "subject_template": "Congrats on the raise, {founder_name}",
          "body_template": "Hi {founder_name},\n\nSaw that {company_name} just raised...",
          "ai_personalize": true
        },
        {
          "step_number": 2,
          "delay_days": 3,
          "subject_template": "{company_name} has {open_role_count} open roles",
          "body_template": "Hi {founder_name},\n\nI noticed {company_name} has...",
          "ai_personalize": true
        }
      ],
      "stats": {
        "total_contacts": 2341,
        "sent": 8291,
        "delivered": 8102,
        "opened": 3892,
        "clicked": 1204,
        "replied": 487,
        "converted": 147,
        "unsubscribed": 89,
        "bounced": 189,
        "open_rate": 48.0,
        "reply_rate": 6.0,
        "conversion_rate": 6.3
      },
      "created_at": "2025-11-01T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_aos_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

### POST /admin/outreach/sequences

Create a new outreach sequence.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 10 requests per minute |

### Request Body

```python
class CreateOutreachSequenceRequest(BaseModel):
    name: str                              # Required. Max 200 chars.
    trigger: str                           # Required. "new_funded", "high_job_count", "manual".
    steps: List[SequenceStepInput]         # Required. Min 1, max 10 steps.
    status: str = "paused"                 # Default: "paused". Set to "active" to start immediately.

class SequenceStepInput(BaseModel):
    delay_days: int                        # Days after previous step. Step 1: days after trigger. Range: 0-30.
    subject_template: str                  # Max 200 chars. Supports merge fields.
    body_template: str                     # Max 5000 chars. Supports merge fields and markdown.
    ai_personalize: bool = True
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/admin/outreach/sequences \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "YC Batch Follow-up",
    "trigger": "manual",
    "steps": [
      {
        "delay_days": 0,
        "subject_template": "Hey {founder_name}, fellow YC founder here",
        "body_template": "Hi {founder_name},\n\nCongrats on launching {company_name}...",
        "ai_personalize": true
      }
    ],
    "status": "paused"
  }'
```

### Response Body (201 Created)

Returns the created `OutreachSequence` (see above).

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing name, empty steps, invalid trigger. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

## 14.3 Moderation Queue

### GET /admin/moderation

List flagged content in the moderation queue.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 60 requests per minute |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `type` | `string` | No | `job`, `company`, `candidate`. Default: all. |
| `status` | `string` | No | `pending`, `approved`, `rejected`. Default: `pending`. |
| `reason` | `string` | No | Filter by flag reason: `spam`, `duplicate`, `low_quality`, `suspicious`, `reported`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 20. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/admin/moderation?status=pending&type=job" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class ModerationQueueResponse(BaseModel):
    data: List[ModerationItem]
    pagination: PaginationMeta
    counts: ModerationCounts

class ModerationItem(BaseModel):
    id: str                                # Moderation item ID.
    resource_type: str                     # "job", "company", "candidate".
    resource_id: str                       # ID of the flagged resource.
    resource_summary: Dict[str, Any]       # Key fields of the resource for quick review.
    reason: str                            # "spam", "duplicate", "low_quality", "suspicious", "reported".
    quality_score: Optional[int]           # 0-100 quality score (for jobs).
    ai_assessment: Optional[str]           # AI explanation of why it was flagged.
    reported_by: Optional[str]             # User ID if reported by a user.
    status: str                            # "pending", "approved", "rejected".
    reviewed_by: Optional[str]
    reviewed_at: Optional[datetime]
    created_at: datetime

class ModerationCounts(BaseModel):
    pending: int
    approved_today: int
    rejected_today: int
```

### Example Response

```json
{
  "data": [
    {
      "id": "mod_abc123",
      "resource_type": "job",
      "resource_id": "job_flagged456",
      "resource_summary": {
        "title": "AMAZING OPPORTUNITY!!!",
        "company_name": "Unknown Corp",
        "description_preview": "Make $10k/week working from home...",
        "source": "scraped"
      },
      "reason": "spam",
      "quality_score": 12,
      "ai_assessment": "Title uses excessive punctuation and all-caps. Description matches known scam patterns (unrealistic pay claims, vague responsibilities). No verifiable company website.",
      "reported_by": null,
      "status": "pending",
      "reviewed_by": null,
      "reviewed_at": null,
      "created_at": "2026-03-29T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6Im1vZF9kZWYifQ=="
  },
  "counts": {
    "pending": 23,
    "approved_today": 14,
    "rejected_today": 8
  },
  "request_id": "req_amq_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

### PATCH /admin/moderation/{moderation_id}

Approve or reject a flagged item.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 60 requests per minute |
| **Path parameter** | `moderation_id` -- the moderation item ID |

### Request Body

```python
class ModerationDecisionRequest(BaseModel):
    decision: str                          # Required. "approved" or "rejected".
    reason: Optional[str] = None           # Optional. Explanation for the decision. Max 500 chars.
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/admin/moderation/mod_abc123 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "decision": "rejected",
    "reason": "Confirmed scam posting. Company does not exist."
  }'
```

### Response Body (200 OK)

```json
{
  "id": "mod_abc123",
  "status": "rejected",
  "reviewed_by": "usr_admin001",
  "reviewed_at": "2026-03-29T15:00:00Z",
  "request_id": "req_amd_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid decision value. |
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |
| 404 | `NOT_FOUND` | Moderation item does not exist. |

---

## 14.4 Platform Stats

### GET /admin/stats

Real-time platform statistics for the admin dashboard.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: `platform_admin`) or API key (scope: `admin:*`) |
| **Rate limit** | 30 requests per minute |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/admin/stats \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class PlatformStatsResponse(BaseModel):
    totals: PlatformTotals
    today: DailyStats
    system_health: SystemHealth
    queue_stats: QueueStats
    request_id: str

class PlatformTotals(BaseModel):
    jobs: int
    companies: int
    candidates: int
    boards: int
    applications: int

class DailyStats(BaseModel):
    new_companies: int
    new_jobs: int
    new_candidates: int
    new_boards: int
    new_applications: int

class SystemHealth(BaseModel):
    api_latency_p50_ms: int
    api_latency_p95_ms: int
    api_latency_p99_ms: int
    api_error_rate: float                  # Percentage of 5xx responses.
    search_latency_p95_ms: int
    ai_service_status: str                 # "healthy", "degraded", "down".
    database_status: str                   # "healthy", "degraded", "down".
    cache_status: str                      # "healthy", "degraded", "down".

class QueueStats(BaseModel):
    pending_tasks: int
    active_workers: int
    failed_24h: int
    dead_letter_count: int
    avg_task_duration_ms: int
```

### Example Response

```json
{
  "totals": {
    "jobs": 12847,
    "companies": 2341,
    "candidates": 48392,
    "boards": 847,
    "applications": 156283
  },
  "today": {
    "new_companies": 42,
    "new_jobs": 187,
    "new_candidates": 923,
    "new_boards": 12,
    "new_applications": 3421
  },
  "system_health": {
    "api_latency_p50_ms": 45,
    "api_latency_p95_ms": 230,
    "api_latency_p99_ms": 890,
    "api_error_rate": 0.12,
    "search_latency_p95_ms": 142,
    "ai_service_status": "healthy",
    "database_status": "healthy",
    "cache_status": "healthy"
  },
  "queue_stats": {
    "pending_tasks": 142,
    "active_workers": 8,
    "failed_24h": 3,
    "dead_letter_count": 0,
    "avg_task_duration_ms": 1250
  },
  "request_id": "req_aps_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid auth. |
| 403 | `FORBIDDEN` | Not a platform admin. |

---

# 15. Workspace Endpoints

Manage workspaces (company accounts) and their team members. A user can belong to multiple workspaces.

## 15.1 GET /workspaces

List all workspaces the authenticated user belongs to.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token |
| **Rate limit** | 100 requests per minute |

### Example Request

```bash
curl -X GET https://api.kova.sh/v1/workspaces \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class WorkspaceListResponse(BaseModel):
    data: List[WorkspaceResponse]

class WorkspaceResponse(BaseModel):
    id: str                                # Workspace ID (e.g., "ws_xyz789").
    name: str                              # Workspace/company display name.
    slug: str                              # URL slug.
    logo_url: Optional[str]
    company_id: str                        # Linked company record ID.
    member_count: int
    active_job_count: int
    board_connected: bool                  # Whether a board is connected via license key.
    my_role: str                           # The authenticated user's role: "owner", "admin",
                                            # "hiring_manager", "viewer".
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "ws_xyz789",
      "name": "Acme Inc",
      "slug": "acme-inc",
      "logo_url": "https://cdn.kova.sh/logos/co_xyz789.png",
      "company_id": "co_xyz789",
      "member_count": 5,
      "active_job_count": 6,
      "board_connected": true,
      "my_role": "owner",
      "created_at": "2026-01-15T10:00:00Z"
    },
    {
      "id": "ws_foo456",
      "name": "Foo Corp",
      "slug": "foo-corp",
      "logo_url": null,
      "company_id": "co_foo456",
      "member_count": 3,
      "active_job_count": 2,
      "board_connected": false,
      "my_role": "hiring_manager",
      "created_at": "2026-02-20T10:00:00Z"
    }
  ],
  "request_id": "req_wsl_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |

---

## 15.2 POST /workspaces

Create a new workspace. The authenticated user becomes the owner.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token |
| **Rate limit** | 5 requests per minute |

### Request Body

```python
class CreateWorkspaceRequest(BaseModel):
    name: str                              # Required. Min 1 char, max 200 chars.
    website: Optional[HttpUrl] = None      # Optional. Company website.
    industry: Optional[str] = None         # Max 100 chars.
    employee_count: Optional[int] = None   # Must be >= 1.
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/workspaces \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Bar Labs",
    "website": "https://barlabs.io",
    "industry": "AI/ML",
    "employee_count": 12
  }'
```

### Response Body (201 Created)

```python
class CreateWorkspaceResponse(BaseModel):
    workspace: WorkspaceResponse
    license_key: str                       # The initial license key. Shown ONLY ONCE.
    request_id: str
```

### Example Response

```json
{
  "workspace": {
    "id": "ws_new123",
    "name": "Bar Labs",
    "slug": "bar-labs",
    "logo_url": null,
    "company_id": "co_new456",
    "member_count": 1,
    "active_job_count": 0,
    "board_connected": false,
    "my_role": "owner",
    "created_at": "2026-03-29T14:30:00Z"
  },
  "license_key": "KOVA-M4N5O-P6Q7R-S8T9U-V0W1X",
  "request_id": "req_wsc_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Missing name, name too long. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 409 | `CONFLICT` | A workspace with this name already exists for this user. |

---

## 15.3 PATCH /workspaces/{workspace_id}

Update workspace settings.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin in this workspace) |
| **Rate limit** | 30 requests per minute |
| **Path parameter** | `workspace_id` -- the workspace ID |

### Request Body

```python
class UpdateWorkspaceRequest(BaseModel):
    name: Optional[str] = None             # Max 200 chars.
    logo_url: Optional[HttpUrl] = None
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/workspaces/ws_xyz789 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Acme Inc (Hiring)"
  }'
```

### Response Body (200 OK)

Returns the updated `WorkspaceResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Name too long. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not an owner or admin in this workspace. |
| 404 | `NOT_FOUND` | Workspace does not exist or user is not a member. |

---

## 15.4 GET /workspaces/{workspace_id}/members

List all members of a workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (must be a member of the workspace) |
| **Rate limit** | 60 requests per minute |
| **Path parameter** | `workspace_id` -- the workspace ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `role` | `string` | No | Filter by role: `owner`, `admin`, `hiring_manager`, `viewer`. |
| `cursor` | `string` | No | Pagination cursor. |
| `limit` | `int` | No | 1-100. Default: 50. |

### Example Request

```bash
curl -X GET "https://api.kova.sh/v1/workspaces/ws_xyz789/members" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```python
class MemberListResponse(BaseModel):
    data: List[MemberResponse]
    pagination: PaginationMeta

class MemberResponse(BaseModel):
    id: str                                # Membership ID.
    user_id: str
    email: str
    name: Optional[str]
    avatar_url: Optional[str]
    role: str                              # "owner", "admin", "hiring_manager", "viewer".
    invited_by: Optional[str]              # User ID of who invited them.
    accepted_at: Optional[datetime]        # Null if invite is pending.
    created_at: datetime
```

### Example Response

```json
{
  "data": [
    {
      "id": "mem_001",
      "user_id": "usr_abc123",
      "email": "sarah@acme.com",
      "name": "Sarah Chen",
      "avatar_url": "https://cdn.kova.sh/avatars/usr_abc123.jpg",
      "role": "owner",
      "invited_by": null,
      "accepted_at": "2026-01-15T10:00:00Z",
      "created_at": "2026-01-15T10:00:00Z"
    },
    {
      "id": "mem_002",
      "user_id": "usr_def456",
      "email": "alex@acme.com",
      "name": "Alex Martinez",
      "avatar_url": null,
      "role": "hiring_manager",
      "invited_by": "usr_abc123",
      "accepted_at": "2026-02-01T14:00:00Z",
      "created_at": "2026-01-20T10:00:00Z"
    },
    {
      "id": "mem_003",
      "user_id": null,
      "email": "new.person@acme.com",
      "name": null,
      "avatar_url": null,
      "role": "viewer",
      "invited_by": "usr_abc123",
      "accepted_at": null,
      "created_at": "2026-03-29T10:00:00Z"
    }
  ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  },
  "request_id": "req_wsm_abc123"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not a member of this workspace. |
| 404 | `NOT_FOUND` | Workspace does not exist. |

---

## 15.5 POST /workspaces/{workspace_id}/members

Invite a new member to the workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin in this workspace) |
| **Rate limit** | 20 requests per minute |
| **Path parameter** | `workspace_id` -- the workspace ID |

### Request Body

```python
class InviteMemberRequest(BaseModel):
    email: EmailStr                        # Required. Email of the person to invite.
    role: str                              # Required. "admin", "hiring_manager", "viewer".
                                            # Cannot invite as "owner" (ownership is transferred, not invited).
```

### Example Request

```bash
curl -X POST https://api.kova.sh/v1/workspaces/ws_xyz789/members \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{
    "email": "new.person@acme.com",
    "role": "hiring_manager"
  }'
```

### Response Body (201 Created)

```json
{
  "id": "mem_new789",
  "email": "new.person@acme.com",
  "role": "hiring_manager",
  "invited_by": "usr_abc123",
  "accepted_at": null,
  "invite_expires_at": "2026-04-05T14:30:00Z",
  "message": "Invite sent to new.person@acme.com. The invite expires in 7 days.",
  "request_id": "req_wsi_def456"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid email, invalid role, attempting to invite as "owner". |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Not an owner or admin. |
| 404 | `NOT_FOUND` | Workspace does not exist. |
| 409 | `CONFLICT` | User is already a member of this workspace. |

---

## 15.6 PATCH /workspaces/{workspace_id}/members/{member_id}

Change a member's role.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin; admins cannot modify the owner) |
| **Rate limit** | 20 requests per minute |
| **Path parameters** | `workspace_id`, `member_id` |

### Request Body

```python
class UpdateMemberRequest(BaseModel):
    role: str                              # New role. "admin", "hiring_manager", "viewer".
                                            # Only the owner can change a member to "admin".
                                            # To transfer ownership, use a separate endpoint.
```

### Example Request

```bash
curl -X PATCH https://api.kova.sh/v1/workspaces/ws_xyz789/members/mem_002 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  -H "Content-Type: application/json" \
  -d '{ "role": "admin" }'
```

### Response Body (200 OK)

Returns the updated `MemberResponse`.

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid role. |
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Insufficient permissions. Admin trying to change owner's role. Non-owner trying to promote to admin. |
| 404 | `NOT_FOUND` | Workspace or member does not exist. |

---

## 15.7 DELETE /workspaces/{workspace_id}/members/{member_id}

Remove a member from the workspace.

| Attribute | Value |
|-----------|-------|
| **Auth required** | Session token (role: owner or admin; admins cannot remove the owner or other admins) |
| **Rate limit** | 20 requests per minute |
| **Path parameters** | `workspace_id`, `member_id` |

### Example Request

```bash
curl -X DELETE https://api.kova.sh/v1/workspaces/ws_xyz789/members/mem_003 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

### Response Body (200 OK)

```json
{
  "id": "mem_003",
  "status": "removed",
  "message": "Member removed from workspace.",
  "request_id": "req_wsmd_ghi789"
}
```

### Error Responses

| Status | Code | Condition |
|--------|------|-----------|
| 401 | `UNAUTHORIZED` | Invalid session. |
| 403 | `FORBIDDEN` | Insufficient permissions. Cannot remove the workspace owner. Admin trying to remove another admin. |
| 404 | `NOT_FOUND` | Workspace or member does not exist. |

---

# 16. Pagination

All list endpoints use **cursor-based pagination**. This approach is more performant than offset-based pagination for large datasets and handles concurrent inserts correctly.

## 16.1 Request Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `cursor` | `string` | Opaque cursor from a previous response's `pagination.next_cursor`. Omit for the first page. |
| `limit` | `int` | Number of items per page. Range: 1-100. Default: 20. |

## 16.2 Response Format

Every paginated response includes a `pagination` object:

```python
class PaginationMeta(BaseModel):
    has_more: bool         # True if there are more results after this page.
    next_cursor: Optional[str]  # Cursor for the next page. Null if has_more is false.
```

## 16.3 Example

**First page:**

```bash
GET /v1/jobs?q=backend&limit=3
```

```json
{
  "data": [ ... 3 jobs ... ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6ImpvYl9kZWYiLCJzIjoiOTIifQ=="
  }
}
```

**Next page:**

```bash
GET /v1/jobs?q=backend&limit=3&cursor=eyJpZCI6ImpvYl9kZWYiLCJzIjoiOTIifQ==
```

```json
{
  "data": [ ... 3 more jobs ... ],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6ImpvYl9naGkiLCJzIjoiODcifQ=="
  }
}
```

**Last page:**

```json
{
  "data": [ ... 1 job ... ],
  "pagination": {
    "has_more": false,
    "next_cursor": null
  }
}
```

## 16.4 Cursor Format

Cursors are opaque to the client. Internally, they are base64-encoded JSON containing the sort key and ID of the last item. Clients must not construct or modify cursors. Cursors expire after 24 hours.

## 16.5 Total Count

Exact total counts are expensive for large datasets. Instead, list endpoints may include a `total_estimate` field (approximate count) when relevant (e.g., search results). This is computed via Typesense or PostgreSQL `EXPLAIN` estimates, not by counting all rows.

---

# 17. Rate Limiting

## 17.1 Limits Per Consumer Type

| Consumer | Limit | Window | Scope |
|----------|-------|--------|-------|
| **API key (standard)** | 1,000 requests | Per minute | Per key |
| **API key (board sync)** | 10,000 requests | Per minute | Per key |
| **License key** | 10,000 requests | Per minute | Per key |
| **Session token** | 1,000 requests | Per minute | Per user |
| **Unauthenticated** | 60 requests | Per minute | Per IP |

## 17.2 Per-Endpoint Limits

Some endpoints have additional, stricter limits:

| Endpoint | Limit | Window | Scope |
|----------|-------|--------|-------|
| `POST /auth/magic-link` | 5 requests | Per minute | Per email address |
| `POST /auth/verify` | 10 requests | Per minute | Per IP |
| `POST /auth/oauth/{provider}` | 10 requests | Per minute | Per IP |
| `GET /jobs` (search) | 100 requests | Per minute | Per IP or key |
| `POST /applications` | 20 applications | Per hour | Per candidate |
| `POST /candidates` (resume upload) | 10 uploads | Per hour | Per candidate |
| `POST /licenses/validate` | 60 requests | Per minute | Per key |
| `POST /licenses` | 10 requests | Per minute | Per user |
| `DELETE /auth/sessions` | 5 requests | Per minute | Per user |

## 17.3 Response Headers

Every response includes rate limit headers:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1711648800
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum number of requests allowed in the current window. |
| `X-RateLimit-Remaining` | Requests remaining in the current window. |
| `X-RateLimit-Reset` | Unix timestamp when the rate limit window resets. |

## 17.4 Rate Limit Exceeded Response (429)

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Try again in 23 seconds.",
    "retry_after": 23,
    "request_id": "req_rl_abc123"
  }
}
```

The `Retry-After` HTTP header is also set:

```
Retry-After: 23
```

## 17.5 Implementation

Rate limiting uses a Redis sliding window counter. The key format is `ratelimit:{identifier}:{window}` where the identifier is the API key prefix, user ID, license key prefix, or IP address. Increments are atomic via `INCR` with `EXPIRE` TTL.

---

# 18. Webhook Event Payloads

When an event occurs, Kova sends an HTTP POST to every active webhook subscription that matches the event type.

## 18.1 Delivery Format

Every webhook delivery includes these headers:

```
Content-Type: application/json
X-Kova-Event: application.created
X-Kova-Delivery-Id: del_abc123def456
X-Kova-Signature: sha256=a1b2c3d4e5f6...
X-Kova-Timestamp: 1711648800
```

The signature is computed as `HMAC-SHA256(webhook_secret, timestamp + "." + body)`. Receivers should verify this signature to ensure the payload was sent by Kova and has not been tampered with.

## 18.2 Payload Structure

All webhook payloads follow this envelope:

```python
class WebhookPayload(BaseModel):
    event: str                             # Event type (e.g., "application.created").
    timestamp: datetime                    # When the event occurred.
    delivery_id: str                       # Unique delivery ID for deduplication.
    workspace_id: str                      # Workspace this event belongs to.
    data: Dict[str, Any]                   # Event-specific payload.
```

## 18.3 Event Payloads

### job.created

Fired when a new job is published.

```json
{
  "event": "job.created",
  "timestamp": "2026-03-29T14:30:00Z",
  "delivery_id": "del_jc_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "job_id": "job_abc123",
    "title": "Senior Backend Engineer",
    "company_id": "co_xyz789",
    "company_name": "Acme Inc",
    "department": "engineering",
    "seniority": "senior",
    "remote_type": "remote",
    "salary_min": 160000,
    "salary_max": 200000,
    "salary_currency": "USD",
    "created_at": "2026-03-29T14:30:00Z"
  }
}
```

### job.updated

Fired when a job is edited.

```json
{
  "event": "job.updated",
  "timestamp": "2026-03-29T15:00:00Z",
  "delivery_id": "del_ju_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "job_id": "job_abc123",
    "changed_fields": {
      "salary_min": 170000,
      "salary_max": 210000,
      "skills": ["Go", "Python", "PostgreSQL", "Kafka", "gRPC"]
    },
    "updated_at": "2026-03-29T15:00:00Z"
  }
}
```

### job.archived

Fired when a job is archived or closed.

```json
{
  "event": "job.archived",
  "timestamp": "2026-03-30T10:00:00Z",
  "delivery_id": "del_ja_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "job_id": "job_abc123",
    "status": "archived",
    "reason": "position_filled",
    "archived_at": "2026-03-30T10:00:00Z"
  }
}
```

### application.created

Fired when a candidate submits an application.

```json
{
  "event": "application.created",
  "timestamp": "2026-03-29T14:30:00Z",
  "delivery_id": "del_ac_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "application_id": "app_abc123",
    "job_id": "job_abc123",
    "job_title": "Senior Backend Engineer",
    "candidate": {
      "id": "cand_abc123",
      "name": "Sarah Chen",
      "headline": "Staff Engineer at Stripe",
      "match_score": 96
    },
    "source": "aggregated",
    "applied_at": "2026-03-29T14:30:00Z"
  }
}
```

### application.updated

Fired when any field on an application changes (excluding stage changes, which have their own event).

```json
{
  "event": "application.updated",
  "timestamp": "2026-03-29T15:00:00Z",
  "delivery_id": "del_au_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "application_id": "app_abc123",
    "changed_fields": {
      "match_score": 97
    },
    "updated_at": "2026-03-29T15:00:00Z"
  }
}
```

### application.stage_changed

Fired when a candidate moves to a new stage.

```json
{
  "event": "application.stage_changed",
  "timestamp": "2026-03-30T10:00:00Z",
  "delivery_id": "del_asc_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "application_id": "app_abc123",
    "job_id": "job_abc123",
    "candidate_id": "cand_abc123",
    "candidate_name": "Sarah Chen",
    "previous_stage": "applied",
    "new_stage": "interview",
    "changed_by": "usr_hiring123",
    "changed_at": "2026-03-30T10:00:00Z"
  }
}
```

### candidate.created

Fired when a new candidate profile is created.

```json
{
  "event": "candidate.created",
  "timestamp": "2026-03-29T14:30:00Z",
  "delivery_id": "del_cc_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "candidate_id": "cand_abc123",
    "name": "Sarah Chen",
    "headline": "Staff Engineer at Stripe",
    "skills": ["Go", "Python", "PostgreSQL"],
    "created_at": "2026-03-29T14:30:00Z"
  }
}
```

### candidate.matched

Fired when a high-score match is computed between a candidate and a job.

```json
{
  "event": "candidate.matched",
  "timestamp": "2026-03-29T14:45:00Z",
  "delivery_id": "del_cm_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "job_id": "job_abc123",
    "job_title": "Senior Backend Engineer",
    "candidate_id": "cand_abc123",
    "candidate_name": "Sarah Chen",
    "score": 96,
    "breakdown": {
      "skills": 95,
      "experience": 98,
      "seniority": 100,
      "logistics": 90,
      "salary": 92
    },
    "computed_at": "2026-03-29T14:45:00Z"
  }
}
```

### interview.completed

Fired when a candidate completes all questions in an interview.

```json
{
  "event": "interview.completed",
  "timestamp": "2026-03-30T10:12:00Z",
  "delivery_id": "del_ic_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "interview_id": "int_abc123",
    "application_id": "app_def456",
    "job_id": "job_abc123",
    "candidate_id": "cand_abc123",
    "candidate_name": "Sarah Chen",
    "type": "async_video",
    "question_count": 3,
    "completed_at": "2026-03-30T10:12:00Z"
  }
}
```

### interview.scored

Fired when the AI finishes analyzing interview responses and produces a report.

```json
{
  "event": "interview.scored",
  "timestamp": "2026-03-30T10:15:00Z",
  "delivery_id": "del_is_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "interview_id": "int_abc123",
    "application_id": "app_def456",
    "candidate_id": "cand_abc123",
    "candidate_name": "Sarah Chen",
    "overall_recommendation": "strong_yes",
    "overall_score": 92,
    "summary": "Sarah demonstrated deep technical expertise in distributed systems...",
    "scored_at": "2026-03-30T10:15:00Z"
  }
}
```

### board.connected

Fired when a board registers and connects via license key.

```json
{
  "event": "board.connected",
  "timestamp": "2026-03-29T14:30:00Z",
  "delivery_id": "del_bc_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "board_id": "brd_abc123",
    "board_url": "https://careers.acme.com",
    "company_id": "co_xyz789",
    "company_name": "Acme Inc",
    "company_claimed": true,
    "board_version": "1.2.0",
    "connected_at": "2026-03-29T14:30:00Z"
  }
}
```

### board.disconnected

Fired when a board has not synced for more than 24 hours or when a license key is revoked.

```json
{
  "event": "board.disconnected",
  "timestamp": "2026-03-30T14:30:00Z",
  "delivery_id": "del_bd_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "board_id": "brd_abc123",
    "board_url": "https://careers.acme.com",
    "reason": "no_heartbeat_24h",
    "last_sync_at": "2026-03-29T14:25:00Z",
    "disconnected_at": "2026-03-30T14:30:00Z"
  }
}
```

### message.created

Fired when a new message is sent in an application thread.

```json
{
  "event": "message.created",
  "timestamp": "2026-03-29T15:00:00Z",
  "delivery_id": "del_mc_001",
  "workspace_id": "ws_xyz789",
  "data": {
    "message_id": "msg_abc123",
    "application_id": "app_def456",
    "job_id": "job_abc123",
    "sender_type": "candidate",
    "sender_name": "Sarah Chen",
    "body_preview": "Thanks for the update! I'm available...",
    "has_attachments": false,
    "created_at": "2026-03-29T15:00:00Z"
  }
}
```

## 18.4 Delivery Behavior

| Aspect | Specification |
|--------|---------------|
| **Timeout** | Kova waits up to 10 seconds for a response from the webhook endpoint. |
| **Expected response** | Any 2xx HTTP status code is treated as a successful delivery. |
| **Retries** | Failed deliveries (timeout, non-2xx, network error) are retried 5 times with exponential backoff: 1 minute, 5 minutes, 30 minutes, 2 hours, 12 hours. |
| **Deduplication** | Each delivery has a unique `delivery_id`. Receivers should deduplicate by this ID. |
| **Ordering** | Events are delivered in order per resource, but not globally. Multiple events for different resources may arrive out of order. |
| **Disabling** | After 10 consecutive delivery failures, the webhook is automatically disabled. It can be re-enabled via the API. |
| **Idempotency** | Webhook handlers should be idempotent. The same event may be delivered more than once during retries. |

## 18.5 Signature Verification

To verify a webhook payload:

1. Extract the `X-Kova-Timestamp` and `X-Kova-Signature` headers.
2. Compute `HMAC-SHA256(webhook_secret, timestamp + "." + raw_body)`.
3. Compare the computed signature with the `sha256=` value from the header.
4. Reject if the timestamp is more than 5 minutes old (replay protection).

**Python example:**

```python
import hmac
import hashlib
import time

def verify_webhook(payload: bytes, signature: str, timestamp: str, secret: str) -> bool:
    if abs(time.time() - int(timestamp)) > 300:
        return False  # Reject if older than 5 minutes
    expected = hmac.new(
        secret.encode(),
        f"{timestamp}.".encode() + payload,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

**TypeScript example:**

```typescript
import { createHmac, timingSafeEqual } from 'crypto';

function verifyWebhook(payload: Buffer, signature: string, timestamp: string, secret: string): boolean {
  if (Math.abs(Date.now() / 1000 - parseInt(timestamp)) > 300) {
    return false;
  }
  const expected = createHmac('sha256', secret)
    .update(`${timestamp}.${payload.toString()}`)
    .digest('hex');
  const expectedSig = `sha256=${expected}`;
  return timingSafeEqual(Buffer.from(expectedSig), Buffer.from(signature));
}
```

---

# 19. OpenAPI Metadata

## 19.1 Specification Endpoint

The OpenAPI 3.1 specification is served at:

```
GET https://api.kova.sh/openapi.json
```

This spec is auto-generated from FastAPI's Pydantic model definitions and is always in sync with the running API.

## 19.2 Interactive Documentation

| URL | Tool | Description |
|-----|------|-------------|
| `https://api.kova.sh/docs` | Swagger UI | Interactive API explorer. Try endpoints directly in the browser. |
| `https://api.kova.sh/redoc` | ReDoc | Clean, readable API reference documentation. |

## 19.3 OpenAPI Metadata

```python
app = FastAPI(
    title="Kova API",
    description="API for the Kova job marketplace platform. Connects companies, job boards, and candidates through AI-powered matching.",
    version="1.0.0",
    terms_of_service="https://kova.sh/terms",
    contact={
        "name": "Kova API Support",
        "url": "https://kova.sh/docs",
        "email": "api@kova.sh"
    },
    license_info={
        "name": "BSL 1.1",
        "url": "https://github.com/kova-sh/kova/blob/main/LICENSE"
    },
    servers=[
        {"url": "https://api.kova.sh/v1", "description": "Production"},
        {"url": "https://api.staging.kova.sh/v1", "description": "Staging"},
        {"url": "http://localhost:4000/v1", "description": "Local development"}
    ],
    openapi_tags=[
        {"name": "Authentication", "description": "User authentication and session management."},
        {"name": "Licenses", "description": "License key management for OSS board connections."},
        {"name": "API Keys", "description": "API key management for programmatic access."},
        {"name": "Jobs", "description": "Job listing CRUD, search, and AI matching."},
        {"name": "Companies", "description": "Company profiles and management."},
        {"name": "Candidates", "description": "Candidate profiles, resumes, and AI matching."},
        {"name": "Applications", "description": "Job application management and stage tracking."},
        {"name": "Messages", "description": "Candidate-company messaging within application threads."},
        {"name": "Interviews", "description": "Async video, written, and AI live interviews."},
        {"name": "Sync", "description": "Board-to-cloud sync protocol endpoints."},
        {"name": "Analytics", "description": "Job, board, and platform analytics."},
        {"name": "Webhooks", "description": "Webhook subscription management."},
        {"name": "Admin", "description": "Platform administration (scraping, outreach, moderation)."},
        {"name": "Workspaces", "description": "Workspace and team member management."}
    ]
)
```

## 19.4 SDK Generation

The OpenAPI spec drives automatic SDK generation:

| SDK | Generator | Output |
|-----|-----------|--------|
| **TypeScript** | `openapi-typescript-codegen` | `packages/sdk-typescript/` -- published as `@kova/sdk` on npm. |
| **Python** | Pydantic models exported from FastAPI | `packages/sdk-python/` -- published as `kova` on PyPI. |
| **CLI** | Hand-written, backed by TypeScript SDK | `packages/cli/` -- published as `@kova/cli` on npm. |

The generation pipeline:

```bash
# 1. API is running (or use saved spec)
curl https://api.kova.sh/openapi.json > openapi.json

# 2. Generate TypeScript SDK
pnpm generate:sdk

# 3. Python SDK uses the same Pydantic models directly (no generation needed)
```

## 19.5 Security Schemes

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: "Session token (JWT) or API key (kova_live_sk_...)"
    LicenseKey:
      type: apiKey
      in: header
      name: X-License-Key
      description: "License key for OSS board connections (KOVA-XXXXX-XXXXX-XXXXX-XXXXX)"
```

## 19.6 Common Response Schema

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message, request_id]
          properties:
            code:
              type: string
              enum: [VALIDATION_ERROR, UNAUTHORIZED, FORBIDDEN, NOT_FOUND, CONFLICT, UNPROCESSABLE, RATE_LIMITED, INTERNAL_ERROR, SERVICE_UNAVAILABLE]
            message:
              type: string
            details:
              type: array
              nullable: true
              items:
                type: object
                properties:
                  field: { type: string }
                  message: { type: string }
                  received: {}
            request_id:
              type: string

    PaginationMeta:
      type: object
      required: [has_more]
      properties:
        has_more:
          type: boolean
        next_cursor:
          type: string
          nullable: true
```
