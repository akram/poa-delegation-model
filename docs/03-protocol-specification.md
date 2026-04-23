# Protocol Specification: PoA Delegation Protocol

## Table of Contents

1. [Protocol Overview](#protocol-overview)
2. [Token Format](#token-format)
3. [API Specifications](#api-specifications)
4. [Wire Protocol](#wire-protocol)
5. [Certificate and Key Management](#certificate-and-key-management)
6. [Scope Language](#scope-language)
7. [Intent Declaration](#intent-declaration)
8. [Error Handling](#error-handling)

## Protocol Overview

### Design Principles

1. **Based on Standards**: Builds on OAuth 2.0, AAuth, JWT, X.509, Biscuit
2. **Extensible**: Supports custom scope types and constraints
3. **Interoperable**: JSON for data exchange, standard cryptography
4. **Verifiable**: Cryptographic signatures for all critical data
5. **Explicit**: No ambient authority; everything is explicit and attenuated

### Protocol Layers

```
┌─────────────────────────────────────────┐
│ Application Layer                       │
│ (Intent Declaration, Scope Definitions) │
├─────────────────────────────────────────┤
│ Authorization Layer                     │
│ (PoA Token, Scope Enforcement)          │
├─────────────────────────────────────────┤
│ Authentication Layer                    │
│ (Agent Identity, Certificate Chains)    │
├─────────────────────────────────────────┤
│ Cryptographic Layer                     │
│ (Signatures, Encryption, PKI)           │
├─────────────────────────────────────────┤
│ Transport Layer                         │
│ (HTTPS, gRPC, WebSocket)                │
└─────────────────────────────────────────┘
```

## Token Format

### Option 1: Biscuit Tokens (Recommended)

**Why Biscuit**: Designed for delegation with built-in attenuation.

**Structure**:

```
Biscuit Token = Authority Block + [Attenuation Block]*

Authority Block (signed by PoA Authority):
  principal("alice@example.com")
  agent("agent-42@cs.example.com")
  right("alice@example.com", "read", "/api/customers/*")
  right("alice@example.com", "update", "/api/orders/*")
  constraint("order.amount", "<", 500)
  valid_until(2026-05-23T10:00:00Z)

Attenuation Block 1 (added by Agent A when delegating to Agent B):
  agent("agent-b@example.com")
  check if resource.starts_with("/api/customers/us/")  // narrows scope
  check if operation != "delete"  // removes delete permission

Verification:
  - Authority signature validates authenticity
  - Each attenuation block is signed by previous agent
  - Verifier checks all constraints
```

**Example (Biscuit Datalog syntax)**:

```datalog
// Authority block (issued by PoA Authority)
principal("alice@example.com");
agent("agent-42@cs.example.com");
poa_id("poa-550e8400-e29b-41d4-a716-446655440000");
issued_at(2026-04-23T10:00:00Z);
expires_at(2026-05-23T10:00:00Z);

right(#authority, "read", "/api/customers/*");
right(#authority, "write", "/api/orders/*");

check if time($time), $time < 2026-05-23T10:00:00Z;
check if operation($op), $op != "delete";
check if resource($res), order($res), amount($res, $amt), $amt < 500;

// Attenuation block (added by agent-42 when delegating)
agent("agent-b@example.com");
check if resource($res), $res.starts_with("/api/customers/us/");
check if operation($op), $op == "read";
```

**Verification in Code**:

```rust
use biscuit_auth::*;

fn verify_poa(token: &Biscuit, request: &Request) -> Result<(), Error> {
    let mut authorizer = token.authorizer()?;
    
    // Add facts from request
    authorizer.add_fact(fact("operation", &[string(&request.operation)]))?;
    authorizer.add_fact(fact("resource", &[string(&request.resource)]))?;
    authorizer.add_fact(fact("time", &[date(&Utc::now())]))?;
    
    // Add request-specific data
    if let Some(amount) = request.amount {
        authorizer.add_fact(fact("amount", &[string(&request.resource), int(amount)]))?;
    }
    
    // Verify all checks pass
    authorizer.authorize()?;
    
    Ok(())
}
```

### Option 2: JWT with Custom Claims

**Structure**:

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT",
    "kid": "poa-authority-2026-04"
  },
  "payload": {
    "iss": "https://poa-authority.example.com",
    "sub": "agent-42@cs.example.com",
    "aud": "https://api.example.com",
    "exp": 1748001600,
    "iat": 1745323200,
    "jti": "poa-550e8400-e29b-41d4-a716-446655440000",
    
    "poa": {
      "version": "1.0",
      "principal": {
        "id": "alice@example.com",
        "type": "human"
      },
      "agent": {
        "id": "agent-42@cs.example.com",
        "type": "service_agent"
      },
      "scope": {
        "permissions": [
          {
            "resource": "/api/customers/*",
            "operations": ["read"],
            "conditions": []
          },
          {
            "resource": "/api/orders/*",
            "operations": ["read", "update"],
            "conditions": [
              {"field": "amount", "op": "<", "value": 500}
            ]
          }
        ],
        "constraints": {
          "max_operations_per_minute": 100,
          "allowed_time_range": "09:00-17:00 UTC"
        }
      },
      "chain": {
        "parent_poa_id": null,
        "depth": 0,
        "max_depth": 3
      },
      "intent": {
        "description": "Respond to customer inquiries about order status",
        "expected_operations": ["read_customer", "read_order", "send_email"],
        "max_operations_per_invocation": 10
      }
    }
  },
  "signature": "..."
}
```

**Limitations of JWT for Delegation**:
- No built-in attenuation (must issue new JWT for each delegation)
- Cannot add constraints without re-signing
- Requires centralized re-issuance for sub-delegation

**Workaround: JWT Chain**:

```json
// Parent PoA (JWT 1)
{
  "jti": "poa-1",
  "sub": "agent-a",
  "scope": ["read:/api/customers/*", "write:/api/orders/*"]
}

// Child PoA (JWT 2) - references parent
{
  "jti": "poa-2",
  "sub": "agent-b",
  "parent_poa": "poa-1",
  "scope": ["read:/api/customers/us/*"]  // narrower
}

// Verification: Check that poa-2.scope ⊆ poa-1.scope
```

### Comparison

| Feature | Biscuit | JWT |
|---------|---------|-----|
| **Built-in attenuation** | ✅ Yes | ❌ No (requires reissuance) |
| **Offline verification** | ✅ Yes | ✅ Yes |
| **Constraint language** | ✅ Datalog (powerful) | ⚠️ Custom JSON |
| **Delegation support** | ✅ Native | ⚠️ Manual chain |
| **Tooling maturity** | ⚠️ Less mature | ✅ Very mature |
| **Size** | ⚠️ Larger | ✅ Compact |

**Recommendation**: Use **Biscuit** for full delegation features; use **JWT** for simpler use cases or existing JWT infrastructure.

## API Specifications

### PoA Authority API

#### 1. Issue PoA

**Who calls this**: Principal (human user, service, or parent agent)
**Authentication**: OAuth/OIDC token (for humans) or mTLS (for services/agents)

```http
POST /api/v1/poa/issue
Host: poa-authority.example.com
Authorization: Bearer {principal_access_token}
Content-Type: application/json

{
  "agent_id": "spiffe://example.com/agent/cs/bot-42",
  "agent_public_key_or_cert": "-----BEGIN CERTIFICATE-----\n..." (optional),
  "scope": {
    "permissions": [
      {
        "resource": "/api/customers/*",
        "operations": ["read"],
        "conditions": []
      }
    ],
    "constraints": {
      "max_operations_per_minute": 100
    }
  },
  "duration": "30d",
  "intent": {
    "description": "Respond to customer inquiries",
    "expected_operations": ["read_customer", "read_order", "send_email"]
  },
  "parent_poa_id": null,
  "metadata": {
    "purpose": "Customer service automation",
    "requester": "alice@example.com"
  }
}

Response 201 Created:
{
  "poa_id": "poa-550e8400-e29b-41d4-a716-446655440000",
  "token": "eyJ...",  // Biscuit or JWT
  "token_type": "biscuit",
  "issued_at": "2026-04-23T10:00:00Z",
  "expires_at": "2026-05-23T10:00:00Z",
  "revocation_id": "rev-550e8400-...",
  "validation_endpoint": "https://poa-authority.example.com/api/v1/poa/validate/poa-550e8400-...",
  "revocation_endpoint": "https://poa-authority.example.com/api/v1/poa/revoke"
}

Error 400 Bad Request:
{
  "error": "invalid_scope",
  "error_description": "Requested scope exceeds principal's authority",
  "details": {
    "invalid_permissions": ["/api/admin/*"]
  }
}

Error 403 Forbidden:
{
  "error": "insufficient_authority",
  "error_description": "Principal does not have permission to delegate this scope"
}
```

#### 2. Validate PoA

```http
GET /api/v1/poa/validate/{poa_id}
Host: poa-authority.example.com
Authorization: Bearer {local_poa_server_token}

Query Parameters:
  - required_ttl: integer (seconds) - if 0, bypass cache and validate in real-time

Response 200 OK:
{
  "poa_id": "poa-550e8400-...",
  "valid": true,
  "status": "active",
  "principal": {
    "id": "alice@example.com",
    "type": "human"
  },
  "agent": {
    "id": "agent-42@cs.example.com",
    "type": "service_agent"
  },
  "scope": { ... },
  "issued_at": "2026-04-23T10:00:00Z",
  "expires_at": "2026-05-23T10:00:00Z",
  "chain": {
    "depth": 0,
    "parent_poa_id": null
  },
  "ttl": 3600,  // seconds before revalidation required
  "validation_timestamp": "2026-04-23T12:00:00Z"
}

Response 200 OK (invalid):
{
  "poa_id": "poa-550e8400-...",
  "valid": false,
  "status": "revoked",
  "revoked_at": "2026-04-23T11:30:00Z",
  "revocation_reason": "Agent misbehavior detected"
}

Response 404 Not Found:
{
  "error": "poa_not_found",
  "error_description": "PoA with ID poa-550e8400-... does not exist"
}
```

#### 3. Revoke PoA

```http
POST /api/v1/poa/revoke
Host: poa-authority.example.com
Authorization: Bearer {principal_access_token}
Content-Type: application/json

{
  "poa_id": "poa-550e8400-...",
  "reason": "Agent exhibiting anomalous behavior",
  "cascade": true,  // revoke child PoAs too
  "immediate": true  // propagate immediately (default: true)
}

Response 200 OK:
{
  "revoked": true,
  "poa_id": "poa-550e8400-...",
  "revoked_at": "2026-04-23T12:00:00Z",
  "cascade_count": 3,  // number of child PoAs also revoked
  "propagation_status": {
    "total_servers": 5,
    "notified": 5,
    "acknowledged": 5,
    "propagation_time_ms": 234
  }
}

Error 404 Not Found:
{
  "error": "poa_not_found"
}

Error 403 Forbidden:
{
  "error": "not_authorized",
  "error_description": "Only the principal or PoA authority can revoke this PoA"
}
```

#### 4. Query PoAs

```http
GET /api/v1/poa/search
Host: poa-authority.example.com
Authorization: Bearer {access_token}

Query Parameters:
  - principal_id: string
  - agent_id: string
  - status: active|revoked|expired
  - limit: integer (default: 50, max: 500)
  - offset: integer

Response 200 OK:
{
  "poas": [
    {
      "poa_id": "poa-550e8400-...",
      "principal_id": "alice@example.com",
      "agent_id": "agent-42@cs.example.com",
      "status": "active",
      "issued_at": "2026-04-23T10:00:00Z",
      "expires_at": "2026-05-23T10:00:00Z",
      "scope_summary": "read:/api/customers/*, write:/api/orders/*"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

#### 5. Get PoA Chain

```http
GET /api/v1/poa/{poa_id}/chain
Host: poa-authority.example.com
Authorization: Bearer {access_token}

Response 200 OK:
{
  "poa_id": "poa-770g0622-...",
  "chain": [
    {
      "poa_id": "poa-550e8400-...",
      "depth": 0,
      "principal_id": "alice@example.com",
      "agent_id": "agent-a@example.com",
      "scope": { ... }
    },
    {
      "poa_id": "poa-660f9511-...",
      "depth": 1,
      "principal_id": "agent-a@example.com",
      "agent_id": "agent-b@example.com",
      "scope": { ... },  // narrower than parent
      "parent_poa_id": "poa-550e8400-..."
    },
    {
      "poa_id": "poa-770g0622-...",
      "depth": 2,
      "principal_id": "agent-b@example.com",
      "agent_id": "agent-c@example.com",
      "scope": { ... },  // narrower than parent
      "parent_poa_id": "poa-660f9511-..."
    }
  ]
}
```

### Local PoA Server API

#### 1. Validate (with Caching)

```http
POST /api/v1/validate
Host: local-poa-server.example.com
Content-Type: application/json

{
  "poa_token": "eyJ...",  // full token or just poa_id
  "operation": {
    "type": "read",
    "resource": "/api/customers/12345",
    "context": {
      "timestamp": "2026-04-23T12:00:00Z"
    }
  },
  "required_ttl": 60  // seconds; 0 = real-time validation
}

Response 200 OK:
{
  "valid": true,
  "poa_id": "poa-550e8400-...",
  "agent_id": "agent-42@cs.example.com",
  "principal_id": "alice@example.com",
  "scope_check": {
    "operation_allowed": true,
    "resource_allowed": true,
    "conditions_met": true
  },
  "ttl": 3540,  // remaining TTL in cache
  "cached": true,
  "validated_at": "2026-04-23T12:00:00Z"
}

Response 403 Forbidden:
{
  "valid": false,
  "reason": "poa_revoked",
  "poa_id": "poa-550e8400-...",
  "revoked_at": "2026-04-23T11:30:00Z",
  "details": "Agent misbehavior detected"
}
```

#### 2. Cache Stats

```http
GET /api/v1/stats
Host: local-poa-server.example.com

Response 200 OK:
{
  "cache": {
    "size": 1523,
    "hit_rate": 0.967,
    "evictions": 45,
    "hits": 98456,
    "misses": 3234
  },
  "validations": {
    "total": 101690,
    "cached": 98456,
    "upstream": 3234,
    "denied": 234
  },
  "latency": {
    "p50_ms": 2.3,
    "p95_ms": 8.1,
    "p99_ms": 45.2
  }
}
```

### Service Gatekeeper API

#### Request with PoA

**Option A: Bearer Token (JWT only)**

Simple but less secure - PoA token can be stolen and reused.

```http
GET /api/customers/12345
Host: api.example.com
Authorization: Bearer eyJ...  # PoA JWT token

Response 200 OK:
{
  "customer_id": "12345",
  "name": "John Doe",
  ...
}

# Gatekeeper validation:
# 1. Verify JWT signature
# 2. Check expiration and revocation
# 3. Validate scope
# 4. ✅ Allow if valid

# Gatekeeper adds headers to upstream service
X-PoA-ID: poa-550e8400-...
X-Principal-ID: alice@example.com
X-Agent-ID: spiffe://example.com/agent/cs/bot-42
X-PoA-Validated-At: 2026-04-23T12:00:00Z
```

**Option B: mTLS + JWT (Recommended for strong security)**

Agent proves identity via certificate AND presents PoA.

```http
# TLS handshake with agent's X.509 certificate
# Certificate contains: spiffe://example.com/agent/cs/bot-42

GET /api/customers/12345
Host: api.example.com
Authorization: Bearer eyJ...  # PoA JWT token

# Gatekeeper validation:
# 1. mTLS validates agent certificate (from trusted CA)
# 2. Extract agent_id from certificate
# 3. Verify JWT signature
# 4. CRITICAL: cert.identity == PoA.agent_id
#    → Prevents PoA theft
# 5. Validate scope
# 6. ✅ Allow if all checks pass

Response 200 OK
```

**Option C: DPoP (Proof-of-Possession)**

Agent proves key possession without full mTLS.

```http
GET /api/customers/12345
Host: api.example.com
Authorization: DPoP eyJ...  # PoA JWT
DPoP: eyJhbGc...  # Proof JWT signed by agent's private key

# DPoP JWT header includes agent's public key
# DPoP JWT payload includes hash of PoA token

# Gatekeeper validation:
# 1. Verify PoA JWT signature
# 2. Verify DPoP JWT signature (using public key in DPoP header)
# 3. Verify DPoP hash matches PoA token
# 4. Verify public key corresponds to agent_id
# 5. ✅ Allow if all checks pass

Response 200 OK
```

**Error Responses**:

```http
Response 403 Forbidden (scope violation):
{
  "error": "insufficient_scope",
  "error_description": "Operation not in scope",
  "poa_id": "poa-550e8400-...",
  "requested_operation": "delete",
  "allowed_operations": ["read", "update"]
}

Response 403 Forbidden (binding failure):
{
  "error": "identity_mismatch",
  "error_description": "Agent certificate identity does not match PoA",
  "cert_identity": "spiffe://example.com/agent/other/bot-99",
  "poa_agent_id": "spiffe://example.com/agent/cs/bot-42"
}

Response 401 Unauthorized (invalid certificate):
{
  "error": "invalid_certificate",
  "error_description": "Agent certificate not from trusted CA"
}
```

## Wire Protocol

### Transport

- **HTTP/2** or **gRPC** for PoA Authority APIs
- **HTTPS** (TLS 1.3) for all communication
- **WebSocket** or **gRPC streaming** for revocation notifications

### Content Types

```
application/json - Standard JSON payloads
application/jwt - JWT tokens
application/biscuit - Biscuit tokens (binary)
application/jose - JOSE (JWE/JWS) for encrypted tokens
```

### Authentication

**Principal Authentication** (when requesting PoA):
- OAuth 2.0 access token
- OIDC ID token
- mTLS (client certificate)

**Agent Authentication** (when using PoA):
- PoA token itself (proves delegation)
- Optional: Client certificate matching agent_id

**Service-to-Service** (Local PoA Server ↔ Authority):
- mTLS with service certificates
- API keys for less sensitive operations

### Revocation Notification Protocol

**Option 1: WebSocket**

```javascript
// Client (Local PoA Server)
const ws = new WebSocket('wss://poa-authority.example.com/revocations');

ws.on('message', (data) => {
  const event = JSON.parse(data);
  if (event.type === 'revocation') {
    handleRevocation(event.poa_id, event.cascade);
  }
});

// Server (PoA Authority)
function broadcastRevocation(poaId, cascade) {
  const event = {
    type: 'revocation',
    poa_id: poaId,
    revoked_at: new Date().toISOString(),
    cascade: cascade
  };
  
  // Broadcast to all connected local servers
  wsServer.clients.forEach(client => {
    client.send(JSON.stringify(event));
  });
}
```

**Option 2: Server-Sent Events (SSE)**

```http
GET /api/v1/revocations/stream
Host: poa-authority.example.com
Accept: text/event-stream

Response (streaming):
event: revocation
data: {"poa_id": "poa-550e8400-...", "revoked_at": "2026-04-23T12:00:00Z", "cascade": true}

event: ping
data: {"timestamp": "2026-04-23T12:01:00Z"}
```

**Option 3: gRPC Streaming**

```protobuf
service PoAAuthority {
  rpc StreamRevocations(stream RevocationSubscription) returns (stream RevocationEvent);
}

message RevocationEvent {
  string poa_id = 1;
  google.protobuf.Timestamp revoked_at = 2;
  bool cascade = 3;
  string reason = 4;
}
```

## Certificate and Key Management

### Certificate Hierarchy

```
Root CA Certificate (self-signed)
  Subject: CN=Example Root CA, O=Example Org
  Validity: 20 years
  Key Usage: Certificate Sign, CRL Sign
  
  ↓ signs
  
Organization PoA Authority Certificate
  Subject: CN=Example PoA Authority, O=Example Org
  Issuer: CN=Example Root CA
  Validity: 10 years
  Key Usage: Certificate Sign, Digital Signature
  Extended Key Usage: Code Signing (for PoA signing)
  
  ↓ signs
  
Regional PoA Authority Certificate
  Subject: CN=Example PoA Authority US, O=Example Org, C=US
  Issuer: CN=Example PoA Authority
  Validity: 5 years
  
  ↓ signs
  
PoA Token Signature
  (Not a certificate, just a signature using regional authority's private key)
```

### Key Types

| Purpose | Algorithm | Key Size | Rotation |
|---------|-----------|----------|----------|
| **Root CA** | RSA | 4096 bits | Never (offline) |
| **Org Authority** | RSA or ECDSA | 3072 bits / P-384 | 5 years |
| **Regional Authority** | ECDSA | P-256 | 2 years |
| **PoA Signing** | EdDSA (Ed25519) | 256 bits | 1 year |
| **Agent Identity** | ECDSA or EdDSA | P-256 / Ed25519 | Per-agent policy |

### Certificate Revocation

- **CRL (Certificate Revocation List)**: Published periodically
- **OCSP (Online Certificate Status Protocol)**: Real-time certificate validation
- **OCSP Stapling**: Servers cache OCSP responses

## Scope Language

### Scope Definition Format

```json
{
  "permissions": [
    {
      "resource": "resource_pattern",
      "operations": ["operation1", "operation2"],
      "conditions": [
        {
          "field": "field_name",
          "operator": "comparison_operator",
          "value": "comparison_value"
        }
      ]
    }
  ],
  "constraints": {
    "constraint_name": "constraint_value"
  }
}
```

### Resource Patterns

```
Exact match:
  /api/customers/12345

Wildcard (single level):
  /api/customers/*  → matches /api/customers/12345, not /api/customers/12345/orders

Glob (multi-level):
  /api/customers/**  → matches /api/customers/12345/orders/67890

Regex (advanced):
  /api/customers/[0-9]+  → matches /api/customers/12345

URI template:
  /api/customers/{customer_id}/orders/{order_id}
```

### Operations

```
Standard CRUD:
  create, read, update, delete

HTTP verbs:
  GET, POST, PUT, PATCH, DELETE

Custom domain operations:
  approve, reject, refund, send_email, generate_report
```

### Conditions

```json
{
  "field": "order.amount",
  "operator": "<",
  "value": 500
}

{
  "field": "customer.country",
  "operator": "in",
  "value": ["US", "CA", "MX"]
}

{
  "field": "timestamp",
  "operator": "between",
  "value": ["2026-04-01T00:00:00Z", "2026-04-30T23:59:59Z"]
}

{
  "field": "user.role",
  "operator": "!=",
  "value": "admin"
}
```

**Operators**:
- Comparison: `<`, `<=`, `>`, `>=`, `==`, `!=`
- Membership: `in`, `not_in`
- String: `starts_with`, `ends_with`, `contains`, `matches` (regex)
- Range: `between`
- Logical: `and`, `or`, `not`

### Constraints

```json
{
  "constraints": {
    "max_operations_per_minute": 100,
    "max_operations_per_hour": 1000,
    "max_amount_per_operation": 500,
    "max_total_amount_per_day": 10000,
    "allowed_time_range": "09:00-17:00 UTC",
    "allowed_days": ["Mon", "Tue", "Wed", "Thu", "Fri"],
    "ip_whitelist": ["192.168.1.0/24", "10.0.0.0/8"],
    "require_mfa": true,
    "max_delegation_depth": 3
  }
}
```

### Scope Attenuation Rules

```
Rule 1: Resources can only be narrowed
  Parent: /api/**
  Child: /api/customers/**  ✅
  Child: /admin/**  ❌ (outside parent scope)

Rule 2: Operations can only be removed
  Parent: [read, write, delete]
  Child: [read, write]  ✅
  Child: [read, admin]  ❌ (admin not in parent)

Rule 3: Conditions can only be tightened
  Parent: amount < 1000
  Child: amount < 500  ✅
  Child: amount < 2000  ❌ (looser than parent)

Rule 4: Constraints can only be stricter
  Parent: max_operations_per_minute = 100
  Child: max_operations_per_minute = 50  ✅
  Child: max_operations_per_minute = 200  ❌
```

### Scope Algebra

**Intersection** (attenuation):
```
Scope A: read:/api/** with amount < 1000
Scope B: read:/api/customers/** with amount < 500

Scope A ∩ Scope B = read:/api/customers/** with amount < 500
```

**Validation** (subset check):
```
IsValidAttenuation(parent, child):
  child.resources ⊆ parent.resources
  child.operations ⊆ parent.operations
  child.conditions ⊇ parent.conditions (stricter)
  child.constraints ⊇ parent.constraints (stricter)
```

## Intent Declaration

### Intent Structure

```json
{
  "intent": {
    "description": "Human-readable description of what the agent will do",
    "category": "customer_service | data_analysis | workflow_automation | ...",
    "expected_operations": [
      {
        "operation": "read_customer",
        "frequency": "once_per_invocation",
        "resources": ["/api/customers/{id}"]
      },
      {
        "operation": "read_orders",
        "frequency": "1-3_per_invocation",
        "resources": ["/api/orders?customer_id={id}"]
      },
      {
        "operation": "send_email",
        "frequency": "once_per_invocation",
        "resources": ["/api/email/send"]
      }
    ],
    "expected_pattern": {
      "type": "sequential",
      "steps": ["read_customer", "read_orders", "send_email"]
    },
    "expected_volume": {
      "invocations_per_day": "10-50",
      "operations_per_invocation": "3-10"
    },
    "anomaly_threshold": {
      "max_operations_per_invocation": 20,
      "max_data_volume_per_invocation": "1MB",
      "allowed_deviation_from_pattern": 0.2
    }
  }
}
```

### Intent Validation

```json
// Validation result from Intent Validator
{
  "intent_id": "intent-12345",
  "validation": {
    "pattern_match": {
      "score": 0.95,
      "expected": ["read_customer", "read_orders", "send_email"],
      "actual": ["read_customer", "read_orders", "send_email"],
      "deviation": 0.0
    },
    "volume_check": {
      "operations_count": 5,
      "expected_range": [3, 10],
      "within_range": true
    },
    "semantic_similarity": {
      "score": 0.88,
      "method": "embedding_cosine",
      "threshold": 0.7,
      "passed": true
    },
    "anomalies": [],
    "verdict": "pass"
  }
}

// Anomaly detected
{
  "validation": {
    "volume_check": {
      "operations_count": 1000,
      "expected_range": [3, 10],
      "within_range": false
    },
    "anomalies": [
      {
        "type": "excessive_operations",
        "severity": "high",
        "description": "Agent performed 1000 operations, expected 3-10",
        "recommendation": "Revoke PoA and investigate"
      }
    ],
    "verdict": "fail"
  }
}
```

## Error Handling

### Error Response Format

```json
{
  "error": "error_code",
  "error_description": "Human-readable description",
  "error_uri": "https://docs.example.com/errors/error_code",
  "poa_id": "poa-550e8400-...",
  "timestamp": "2026-04-23T12:00:00Z",
  "trace_id": "trace-abc123",
  "details": {
    // Error-specific additional information
  }
}
```

### Error Codes

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| `invalid_token` | 401 | PoA token is malformed or signature invalid |
| `token_expired` | 401 | PoA has expired (past expiration timestamp) |
| `token_revoked` | 403 | PoA has been revoked by principal or authority |
| `insufficient_scope` | 403 | Requested operation not in PoA scope |
| `condition_not_met` | 403 | PoA conditions not satisfied (e.g., amount > limit) |
| `rate_limit_exceeded` | 429 | Agent exceeded rate limit constraint |
| `intent_violation` | 403 | Operation does not match stated intent |
| `delegation_depth_exceeded` | 400 | Maximum delegation depth exceeded |
| `invalid_scope` | 400 | Requested scope is invalid or malformed |
| `invalid_attenuation` | 400 | Child scope is not a proper subset of parent |
| `poa_not_found` | 404 | PoA with given ID does not exist |
| `principal_not_authorized` | 403 | Principal lacks authority to delegate scope |
| `agent_not_found` | 404 | Agent with given ID is not registered |
| `server_error` | 500 | Internal server error |
| `upstream_error` | 502 | Error communicating with upstream authority |

### Retry Behavior

```
Retryable errors (client should retry with backoff):
  - 429 Rate Limit Exceeded
  - 500 Server Error
  - 502 Upstream Error
  - 503 Service Unavailable
  - 504 Gateway Timeout

Non-retryable errors (client should not retry):
  - 400 Bad Request (fix the request)
  - 401 Unauthorized (get new PoA)
  - 403 Forbidden (insufficient permissions)
  - 404 Not Found (resource doesn't exist)
```

**Retry Strategy**:
```
Exponential backoff with jitter:
  attempt 1: wait 1s + random(0-0.5s)
  attempt 2: wait 2s + random(0-1s)
  attempt 3: wait 4s + random(0-2s)
  max attempts: 5
```

## Summary

The PoA delegation protocol provides:

1. **Flexible Token Formats**: Biscuit for full delegation, JWT for simpler cases
2. **RESTful APIs**: Standard HTTP/JSON interfaces for all operations
3. **Real-time Notifications**: WebSocket/gRPC streams for revocation
4. **Rich Scope Language**: Expressive permissions, conditions, constraints
5. **Intent Declaration**: Semantic validation beyond mechanical authorization
6. **Standard Cryptography**: PKI, X.509, standard signature algorithms
7. **Comprehensive Error Handling**: Clear error codes and retry guidance

The protocol is designed for interoperability, extensibility, and security while building on established standards.
