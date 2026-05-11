# Users Service (Identity & Auth) - Detailed Specification

## Service Overview

**Service ID:** I
**Language:** Go
**Primary Responsibilities:** Centralized authentication, RBAC (Role-Based Access Control), JWT token issuance/validation, user profile management, and session tracking.

## Core Objectives

1. **Security First:** Implement industry-standard password hashing (bcrypt/Argon2), JWT signing (HS256/RS256), and protection against common authentication vulnerabilities.
2. **High Performance:** Handle 1,000+ concurrent authentication requests with sub-50ms latency for token validation.
3. **Observability:** 100% OpenTelemetry instrumentation for all database queries, crypto operations, and API calls.
4. **Chaos Ready:** Support toggleable "PostgreSQL Connection Drop" injection for APM demonstrations.

## Functional Responsibilities

### 1. User Registration (`POST /api/v1/users/register`)

**Request Flow:**
```
1. Validate email format and password strength (min 8 chars, mixed case, number)
2. Check if email already exists in PostgreSQL (case-insensitive)
3. Generate bcrypt salt (cost factor 10) and hash password
4. Create user record with default role "customer"
5. Return 201 Created with user ID (no password in response)
```

**Data Model:**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'customer', -- 'customer' or 'admin'
    email_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

**OpenTelemetry Spans:**
- `users.db.query.check_existing` - Check for existing email
- `users.crypto.hash_password` - Password hashing duration
- `users.db.insert.user` - User creation insert

### 2. User Login (`POST /api/v1/users/login`)

**Request Flow:**
```
1. Lookup user by email in PostgreSQL
2. Compare provided password with stored hash using bcrypt.CompareHashAndPassword
3. If valid, generate JWT access token (expiry: 15 minutes)
4. Generate JWT refresh token (expiry: 7 days, stored in Redis)
5. Update last_login timestamp
6. Return tokens as JSON
```

**JWT Claims Structure:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "admin",
  "chaos_enabled": false,  // For chaos dashboard visibility
  "iat": 1700000000,
  "exp": 1700000900,
  "jti": "unique-token-id"
}
```

**Redis Session Storage:**
```redis
# Key: refresh_token:{token_id}
# TTL: 7 days
# Value: {"user_id": "uuid", "revoked": false}
```

**OpenTelemetry Spans:**
- `users.db.query.user_by_email` - Database lookup
- `users.crypto.verify_password` - Password comparison
- `users.jwt.generate` - Token generation
- `users.cache.store_refresh_token` - Redis write

### 3. Token Validation (Internal gRPC/HTTP Endpoint)

**Purpose:** Internal service called by API Gateway to validate JWT tokens.

**Request Flow:**
```
1. Extract JWT from Authorization: Bearer <token> header
2. Verify signature using pre-shared secret
3. Check expiration (exp claim)
4. Validate refresh token hasn't been revoked in Redis
5. Return user claims (ID, email, role)
```

**Performance Target:** <5ms for validation (excluding network)

**Cache Strategy:** 
- Cache validation results in Redis with 1-minute TTL for frequently validated tokens
- Cache key: `jwt:valid:{token_hash}`

### 4. Token Refresh (`POST /api/v1/users/refresh`)

**Request Flow:**
```
1. Validate refresh token signature and expiry
2. Check if token is revoked in Redis
3. Generate new access token (15 minutes)
4. Optionally rotate refresh token
5. Revoke old refresh token (if rotated)
```

### 5. Logout (`POST /api/v1/users/logout`)

**Request Flow:**
```
1. Extract refresh_token from request body
2. Mark token as revoked in Redis (immediate invalidation)
3. Optionally add access token to blacklist until natural expiry
```

### 6. RBAC for Chaos Dashboard (`GET /api/v1/users/me` + Admin Middleware)

**Role Definitions:**
- **customer:** Can access protected endpoints (cart, checkout, orders, reviews)
- **admin:** Can access all customer endpoints + `/api/v1/admin/*` chaos endpoints

**Admin Check Middleware:**
```go
func RequireAdmin(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        claims := GetClaimsFromContext(r.Context())
        if claims.Role != "admin" {
            http.Error(w, "Forbidden: admin access required", http.StatusForbidden)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

### 7. Profile Management (`GET/PUT /api/v1/users/profile`)

**Features:**
- Get user profile (excludes password_hash)
- Update full_name
- Change password (requires current password verification)
- Request email change (requires verification)

## Chaos Engineering Integration

### Toggle: "PostgreSQL Connection Drop"

**Implementation:**
```go
type ChaosState struct {
    Enabled bool
    // When enabled, the service will:
    // 1. Close all database connections
    // 2. Set db.SetMaxOpenConns(0) to prevent reconnection
    // 3. Return 500 errors for all database operations
    // 4. Log: "Chaos: Database connection pool dropped"
}
```

**Demonstration Impact:**
- Login/registration endpoints return 500
- APM dashboard shows database connection pool exhaustion
- Distributed traces show root cause immediately

### Monitoring State:
```go
func (s *UserService) checkChaosState() {
    // Subscribe to Redis channel: "chaos:users"
    // On state change, update internal atomic.Bool
    // Apply database connection changes accordingly
}
```

## API Endpoints Summary

| Method | Path | Auth Required | Admin Only | Description |
|--------|------|---------------|------------|-------------|
| POST | `/api/v1/users/register` | No | No | Create new account |
| POST | `/api/v1/users/login` | No | No | Authenticate, get tokens |
| POST | `/api/v1/users/refresh` | No (uses refresh token) | No | Get new access token |
| POST | `/api/v1/users/logout` | Yes (any) | No | Invalidate refresh token |
| GET | `/api/v1/users/me` | Yes (any) | No | Get current user profile |
| PUT | `/api/v1/users/me` | Yes (any) | No | Update profile |
| POST | `/api/v1/users/change-password` | Yes (any) | No | Change password |
| GET | `/api/v1/admin/users` | Yes | Yes | List all users (admin) |
| POST | `/api/v1/admin/chaos/users/connection-drop` | Yes | Yes | Toggle chaos injection |

## Database Schema (PostgreSQL)

### Full DDL:
```sql
-- Users table (as defined above)
CREATE TABLE users (...);

-- Audit logs for admin actions (security requirement)
CREATE TABLE admin_audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    admin_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    target_resource VARCHAR(255),
    details JSONB,
    ip_address INET,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Failed login attempts (rate limiting protection)
CREATE TABLE login_attempts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL,
    attempt_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    client_ip INET,
    success BOOLEAN DEFAULT FALSE,
    INDEX idx_login_attempts_email_time (email, attempt_time)
);
```

## Redis Keys Structure

```
# Session storage (refresh tokens)
refresh_token:{token_id} -> {"user_id": "uuid", "revoked": false} [TTL: 7d]

# JWT validation cache
jwt:valid:{token_hash} -> true [TTL: 60s]

# Rate limiting (login attempts)
rate:login:{email}:{client_ip} -> counter [TTL: 300s]

# Chaos state subscription
chaos:users -> {"connection_drop": true/false, "last_updated": timestamp}
```

## Observability Requirements

### Metrics (Prometheus):
```
# RED metrics
users_requests_total{method, endpoint, status}
users_request_duration_seconds{method, endpoint}
users_errors_total{method, endpoint, error_type}

# USE metrics
users_db_connections_in_use
users_db_connections_idle
users_db_connection_wait_duration_seconds
users_cache_hit_ratio{operation}

# Business metrics
users_active_sessions_total
users_login_success_total
users_login_failure_total{reason}
```

### Logging (JSON with trace correlation):
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "trace_id": "abc123",
  "span_id": "def456",
  "service": "users",
  "operation": "user.login",
  "user_id": "uuid",
  "email": "user@example.com",
  "duration_ms": 45,
  "chaos_active": false
}
```

## Dependencies & Integration Points

| Dependency | Purpose | Connection Pool | Chaos Toggle Target |
|------------|---------|----------------|---------------------|
| PostgreSQL | User storage, RBAC | MaxOpen: 20, MaxIdle: 10 | Connection Drop |
| Redis | Session storage, rate limiting | MaxActive: 50 | None (resilient path) |
| API Gateway | Receives JWT validation requests | HTTP/gRPC client | None |

## Deployment Configuration

### Environment Variables:
```yaml
# Docker Compose / K8s ConfigMap
USERS_DB_HOST: postgres.kivo-datastores.svc
USERS_DB_PORT: 5432
USERS_DB_NAME: kivo_users
USERS_DB_USER: kivo
USERS_DB_PASSWORD: ${DB_PASSWORD}

USERS_REDIS_ADDR: redis.kivo-datastores.svc:6379

JWT_SECRET: ${JWT_SECRET}  # At least 32 bytes, base64 encoded
JWT_ACCESS_TTL: 900  # 15 minutes in seconds
JWT_REFRESH_TTL: 604800  # 7 days

CHAOS_REDIS_CHANNEL: chaos:users

OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector.kivo-observability:4318
```

### Health Checks:
```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health/ready  # Checks DB and Redis connectivity
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

## Performance Requirements

| Operation | P95 Latency | Success Rate | Throughput |
|-----------|-------------|--------------|------------|
| Registration | 100ms | 99.9% | 100 req/s |
| Login (cache warm) | 50ms | 99.9% | 500 req/s |
| Login (cache cold) | 80ms | 99.9% | 500 req/s |
| Token Validation | 5ms | 99.99% | 2000 req/s |
| Profile Fetch | 20ms | 99.9% | 1000 req/s |

## Failure Scenarios & Resilience

| Scenario | Behavior | Recovery |
|----------|----------|----------|
| PostgreSQL down | Return 503 for all DB operations | Auto-reconnect when DB restores |
| Redis down | Continue with degraded session validation (JWT only) | Resume caching when Redis recovers |
| JWT secret rotated | Validate with old secret for 5 minutes grace period | Rotate via config update |
| Rate limit exceeded | Return 429 with Retry-After header | Automatic when window expires |

## Testing Requirements

### Unit Tests:
- Password hashing/verification
- JWT generation/validation
- Role hierarchy checks
- Email validation

### Integration Tests:
- Registration flow with DB
- Concurrent login attempts
- Token revocation propagation
- Chaos toggle activation

### Load Tests (k6):
```javascript
// 1000 concurrent users
// 70% token validation (API Gateway internal)
// 20% login attempts (10% failures)
// 10% registration
```

## Security Considerations

1. **Rate Limiting:** 5 login attempts per 5 minutes per email+IP combination
2. **Account Lockout:** After 10 failed attempts, lock for 15 minutes
3. **Password Requirements:** Minimum 8 chars, 1 uppercase, 1 number, 1 special
4. **JWT Best Practices:** Short-lived access tokens, refresh token rotation
5. **TLS:** All inter-service communication uses mTLS in K8s
6. **Audit Logging:** All admin actions logged with IP and user ID

---

This detailed specification provides developers with complete context to implement the Users Service, including its role within the larger Kivo architecture, all integration points, observability requirements, and chaos engineering capabilities.
