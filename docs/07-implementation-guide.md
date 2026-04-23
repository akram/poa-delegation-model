# Implementation Guide

This guide provides practical steps for implementing the PoA delegation model in your organization.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Phase 1: Foundation](#phase-1-foundation)
3. [Phase 2: Core Implementation](#phase-2-core-implementation)
4. [Phase 3: Advanced Features](#phase-3-advanced-features)
5. [Reference Implementations](#reference-implementations)
6. [Testing Strategy](#testing-strategy)
7. [Production Deployment](#production-deployment)
8. [Migration from Existing Systems](#migration-from-existing-systems)

## Getting Started

### Prerequisites

**Technical Skills**:
- Understanding of PKI, certificates, and cryptographic signatures
- Familiarity with authorization concepts (OAuth, RBAC, ABAC)
- Experience with distributed systems
- Knowledge of your programming language of choice (Go, Rust, Python, Java)

**Infrastructure**:
- Certificate authority (existing or new)
- Database for PoA registry (PostgreSQL, CockroachDB)
- Cache infrastructure (Redis, Valkey)
- Message bus for revocations (NATS, Kafka, Redis Streams)
- Service mesh or API gateway (optional but recommended)

**Team**:
- Security engineer (PKI, cryptography)
- Backend engineer (services, APIs)
- Platform engineer (infrastructure, deployment)
- Product/Business stakeholder (scope definitions, policies)

### Architecture Decision Records

Before implementing, document key decisions:

1. **Token Format**: Biscuit vs JWT
   - **Recommendation**: Biscuit for full features, JWT for simplicity
   
2. **Database**: PostgreSQL vs CockroachDB
   - **Recommendation**: PostgreSQL for single-region, CockroachDB for multi-region
   
3. **Cache**: Redis vs Valkey
   - **Recommendation**: Valkey (Redis fork, open source)
   
4. **Message Bus**: NATS vs Kafka
   - **Recommendation**: NATS for simplicity, Kafka for enterprise scale
   
5. **Programming Language**: Go vs Rust vs Java
   - **Recommendation**: Go for balance of performance and productivity

## Phase 1: Foundation

**Goal**: Set up basic infrastructure and identity

**Duration**: 2-4 weeks

### Step 1.1: Set Up Certificate Authority

**Option A: Use Existing CA** (e.g., Let's Encrypt, internal CA)

```bash
# Generate root CA (if creating new)
openssl genrsa -out root-ca.key 4096
openssl req -x509 -new -nodes -key root-ca.key -sha256 -days 7300 -out root-ca.crt \
  -subj "/C=US/O=Example Org/CN=Example Root CA"

# Generate PoA Authority certificate
openssl genrsa -out poa-authority.key 3072
openssl req -new -key poa-authority.key -out poa-authority.csr \
  -subj "/C=US/O=Example Org/CN=Example PoA Authority"
openssl x509 -req -in poa-authority.csr -CA root-ca.crt -CAkey root-ca.key \
  -CAcreateserial -out poa-authority.crt -days 3650 -sha256
```

**Option B: Use SPIFFE/SPIRE** for workload identity

```bash
# Install SPIRE
curl -s -N -L https://github.com/spiffe/spire/releases/download/v1.6.0/spire-1.6.0-linux-x86_64-glibc.tar.gz | tar xz

# Configure SPIRE server
cat > server.conf <<EOF
server {
  bind_address = "0.0.0.0"
  bind_port = "8081"
  trust_domain = "example.com"
  data_dir = "/opt/spire/data/server"
  log_level = "DEBUG"
  ca_subject = {
    country = ["US"],
    organization = ["Example Org"],
    common_name = "PoA Authority",
  }
}
EOF

# Start SPIRE server
spire-server run -config server.conf
```

### Step 1.2: Set Up Database

**PostgreSQL Schema**:

```sql
-- PoA Registry Table
CREATE TABLE poas (
    poa_id UUID PRIMARY KEY,
    principal_id VARCHAR(255) NOT NULL,
    principal_type VARCHAR(50) NOT NULL, -- 'human', 'service', 'agent'
    agent_id VARCHAR(255) NOT NULL,
    agent_type VARCHAR(50) NOT NULL,
    
    scope JSONB NOT NULL, -- permissions, conditions, constraints
    intent JSONB, -- intent declaration (optional)
    
    parent_poa_id UUID REFERENCES poas(poa_id), -- for sub-delegation
    depth INTEGER NOT NULL DEFAULT 0,
    
    issued_at TIMESTAMP NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'active', -- 'active', 'revoked', 'expired'
    
    revoked_at TIMESTAMP,
    revocation_reason TEXT,
    
    token_type VARCHAR(20) NOT NULL, -- 'biscuit', 'jwt'
    token_hash VARCHAR(64) NOT NULL, -- SHA-256 hash of token for validation
    
    metadata JSONB, -- custom metadata
    
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_poas_principal ON poas(principal_id);
CREATE INDEX idx_poas_agent ON poas(agent_id);
CREATE INDEX idx_poas_status ON poas(status);
CREATE INDEX idx_poas_expires_at ON poas(expires_at);
CREATE INDEX idx_poas_parent ON poas(parent_poa_id);

-- Revocation List (for fast lookup)
CREATE TABLE poa_revocations (
    poa_id UUID PRIMARY KEY REFERENCES poas(poa_id),
    revoked_at TIMESTAMP NOT NULL DEFAULT NOW(),
    reason TEXT,
    cascade BOOLEAN NOT NULL DEFAULT false
);

CREATE INDEX idx_revocations_revoked_at ON poa_revocations(revoked_at);

-- Audit Log
CREATE TABLE poa_audit_log (
    id BIGSERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    event_type VARCHAR(50) NOT NULL, -- 'issued', 'validated', 'revoked', 'denied', etc.
    poa_id UUID,
    principal_id VARCHAR(255),
    agent_id VARCHAR(255),
    operation VARCHAR(100),
    resource VARCHAR(500),
    result VARCHAR(20), -- 'success', 'denied', 'error'
    reason TEXT,
    metadata JSONB
);

CREATE INDEX idx_audit_timestamp ON poa_audit_log(timestamp);
CREATE INDEX idx_audit_poa ON poa_audit_log(poa_id);
CREATE INDEX idx_audit_event_type ON poa_audit_log(event_type);
```

### Step 1.3: Set Up Cache

**Redis/Valkey Configuration**:

```bash
# Install Valkey
docker run -d -p 6379:6379 --name valkey valkey/valkey:latest

# Or use Redis
docker run -d -p 6379:6379 --name redis redis:latest
```

**Cache Schema**:

```
# PoA validation cache
Key: poa:{poa_id}:validation
Value: {
  "valid": true,
  "expires_at": "2026-05-23T10:00:00Z",
  "scope": {...},
  "ttl": 3600
}
TTL: 3600 seconds (or from authority response)

# Revocation cache (negative caching)
Key: poa:{poa_id}:revoked
Value: {
  "revoked": true,
  "revoked_at": "2026-04-23T12:00:00Z",
  "reason": "..."
}
TTL: Permanent until PoA would have expired

# Agent's PoAs list
Key: agent:{agent_id}:poas
Value: ["poa-1", "poa-2", "poa-3"]
TTL: 300 seconds
```

## Phase 2: Core Implementation

**Goal**: Implement PoA issuance, validation, and revocation

**Duration**: 6-8 weeks

### Step 2.1: Implement PoA Authority Service

**Directory Structure**:

```
poa-authority/
├── cmd/
│   └── poa-authority/
│       └── main.go
├── internal/
│   ├── api/
│   │   ├── issue.go
│   │   ├── validate.go
│   │   └── revoke.go
│   ├── auth/
│   │   └── principal_auth.go
│   ├── token/
│   │   ├── biscuit.go
│   │   └── jwt.go
│   ├── registry/
│   │   └── postgres.go
│   └── notifier/
│       └── pubsub.go
├── pkg/
│   ├── poa/
│   │   ├── types.go
│   │   └── validation.go
│   └── scope/
│       └── enforcer.go
├── go.mod
└── go.sum
```

**Example: Issue PoA (Go)**:

This endpoint is called by the **Principal** (not the agent) to request a PoA for an agent.

```go
package api

import (
    "context"
    "encoding/json"
    "net/http"
    "time"
    
    "github.com/google/uuid"
    "github.com/example/poa-authority/internal/registry"
    "github.com/example/poa-authority/internal/token"
    "github.com/example/poa-authority/pkg/poa"
)

type IssueRequest struct {
    AgentID       string          `json:"agent_id"` // e.g., "spiffe://example.com/agent/cs/bot-42"
    AgentCert     string          `json:"agent_cert,omitempty"` // Agent's X.509 cert (optional)
    Scope         poa.Scope       `json:"scope"`
    Duration      string          `json:"duration"` // e.g., "30d"
    Intent        *poa.Intent     `json:"intent,omitempty"`
    ParentPoAID   *uuid.UUID      `json:"parent_poa_id,omitempty"`
}

type IssueResponse struct {
    PoAID          uuid.UUID `json:"poa_id"`
    Token          string    `json:"token"`
    TokenType      string    `json:"token_type"`
    IssuedAt       time.Time `json:"issued_at"`
    ExpiresAt      time.Time `json:"expires_at"`
    RevocationID   uuid.UUID `json:"revocation_id"`
}

type IssueHandler struct {
    registry registry.Registry
    signer   token.Signer
}

func (h *IssueHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // 1. Authenticate PRINCIPAL (user/service requesting PoA for an agent)
    // Principal authenticates via OAuth token (humans) or mTLS (services)
    principal, err := h.authenticatePrincipal(r)
    if err != nil {
        http.Error(w, "Unauthorized", http.StatusUnauthorized)
        return
    }
    
    // 2. Parse request
    var req IssueRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }
    
    // 3. Validate agent_id format (but do NOT verify agent exists)
    // The PoA is a statement: "IF someone proves they are this agent_id, THEN they can act within scope"
    // Agent identity will be verified when agent USES the PoA (via mTLS)
    if err := validateAgentIDFormat(req.AgentID); err != nil {
        http.Error(w, "Invalid agent_id format: "+err.Error(), http.StatusBadRequest)
        return
    }
    
    // 4. Validate scope is within principal's authority
    if err := h.validatePrincipalAuthority(ctx, principal, req.Scope); err != nil {
        http.Error(w, "Insufficient authority: "+err.Error(), http.StatusForbidden)
        return
    }
    
    // 5. If sub-delegation, validate attenuation
    if req.ParentPoAID != nil {
        parentPoA, err := h.registry.GetPoA(ctx, *req.ParentPoAID)
        if err != nil {
            http.Error(w, "Parent PoA not found", http.StatusNotFound)
            return
        }
        
        if !req.Scope.IsSubsetOf(parentPoA.Scope) {
            http.Error(w, "Invalid attenuation: child scope must be subset of parent", http.StatusBadRequest)
            return
        }
    }
    
    // 6. Parse duration
    duration, err := parseDuration(req.Duration)
    if err != nil {
        http.Error(w, "Invalid duration", http.StatusBadRequest)
        return
    }
    
    // 7. Create PoA document
    now := time.Now()
    poaID := uuid.New()
    
    poaDoc := &poa.PoA{
        ID:          poaID,
        PrincipalID: principal.ID,
        PrincipalType: principal.Type,
        AgentID:     req.AgentID,
        Scope:       req.Scope,
        Intent:      req.Intent,
        ParentPoAID: req.ParentPoAID,
        IssuedAt:    now,
        ExpiresAt:   now.Add(duration),
        Status:      "active",
    }
    
    // 8. Sign PoA (Biscuit or JWT) with PoA Authority private key
    token, err := h.signer.Sign(ctx, poaDoc)
    if err != nil {
        http.Error(w, "Failed to sign PoA", http.StatusInternalServerError)
        return
    }
    
    // 9. Store in PoA registry
    if err := h.registry.StorePoA(ctx, poaDoc, token); err != nil {
        http.Error(w, "Failed to store PoA", http.StatusInternalServerError)
        return
    }
    
    // 10. Return PoA token to PRINCIPAL (who will deliver it to agent)
    resp := IssueResponse{
        PoAID:        poaID,
        Token:        token,
        TokenType:    "biscuit",
        IssuedAt:     now,
        ExpiresAt:    poaDoc.ExpiresAt,
        RevocationID: poaID, // same as PoA ID for simplicity
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}
```

### Step 2.2: Implement Local PoA Server

**Example: Validation Service (Go)**:

```go
package main

import (
    "context"
    "encoding/json"
    "net/http"
    "time"
    
    "github.com/go-redis/redis/v8"
    "github.com/google/uuid"
)

type ValidationRequest struct {
    PoAID       uuid.UUID `json:"poa_id"`
    RequiredTTL int       `json:"required_ttl"` // seconds, 0 = real-time
}

type ValidationResponse struct {
    Valid     bool       `json:"valid"`
    PoAID     uuid.UUID  `json:"poa_id"`
    Scope     *Scope     `json:"scope,omitempty"`
    ExpiresAt *time.Time `json:"expires_at,omitempty"`
    TTL       int        `json:"ttl,omitempty"` // remaining cache TTL
    Cached    bool       `json:"cached"`
    Reason    string     `json:"reason,omitempty"` // if invalid
}

type LocalPoAServer struct {
    cache    *redis.Client
    upstream PoAAuthorityClient
}

func (s *LocalPoAServer) Validate(ctx context.Context, req ValidationRequest) (*ValidationResponse, error) {
    // Critical operation: bypass cache
    if req.RequiredTTL == 0 {
        return s.validateUpstream(ctx, req.PoAID)
    }
    
    // Check cache for revocation
    revoked, err := s.cache.Get(ctx, fmt.Sprintf("poa:%s:revoked", req.PoAID)).Result()
    if err == nil {
        // Found in revocation cache
        return &ValidationResponse{
            Valid:  false,
            PoAID:  req.PoAID,
            Reason: revoked,
            Cached: true,
        }, nil
    }
    
    // Check validation cache
    cacheKey := fmt.Sprintf("poa:%s:validation", req.PoAID)
    cached, err := s.cache.Get(ctx, cacheKey).Result()
    if err == nil {
        // Cache hit
        var resp ValidationResponse
        if err := json.Unmarshal([]byte(cached), &resp); err == nil {
            resp.Cached = true
            
            // Check if remaining TTL is sufficient
            ttl, _ := s.cache.TTL(ctx, cacheKey).Result()
            resp.TTL = int(ttl.Seconds())
            
            if resp.TTL >= req.RequiredTTL {
                return &resp, nil
            }
        }
    }
    
    // Cache miss or insufficient TTL: query upstream
    resp, err := s.validateUpstream(ctx, req.PoAID)
    if err != nil {
        return nil, err
    }
    
    // Cache result
    if resp.Valid {
        data, _ := json.Marshal(resp)
        s.cache.Set(ctx, cacheKey, data, time.Duration(resp.TTL)*time.Second)
    } else if resp.Reason == "revoked" {
        // Negative caching for revocations
        s.cache.Set(ctx, fmt.Sprintf("poa:%s:revoked", req.PoAID), resp.Reason, 24*time.Hour)
    }
    
    resp.Cached = false
    return resp, nil
}

func (s *LocalPoAServer) validateUpstream(ctx context.Context, poaID uuid.UUID) (*ValidationResponse, error) {
    // Query PoA Authority
    resp, err := s.upstream.Validate(ctx, poaID)
    if err != nil {
        return nil, err
    }
    
    return resp, nil
}

// Handle revocation notifications
func (s *LocalPoAServer) HandleRevocation(ctx context.Context, poaID uuid.UUID, reason string) {
    // Invalidate validation cache
    s.cache.Del(ctx, fmt.Sprintf("poa:%s:validation", poaID))
    
    // Add to revocation cache
    s.cache.Set(ctx, fmt.Sprintf("poa:%s:revoked", poaID), reason, 24*time.Hour)
}
```

### Step 2.3: Implement Gatekeeper

**Example: Envoy External Auth Service**:

```go
package main

import (
    "context"
    
    envoy_api_v3_core "github.com/envoyproxy/go-control-plane/envoy/config/core/v3"
    envoy_service_auth_v3 "github.com/envoyproxy/go-control-plane/envoy/service/auth/v3"
    "google.golang.org/grpc"
)

type GatekeeperService struct {
    localPoA LocalPoAClient
    scopeEnforcer *ScopeEnforcer
}

func (s *GatekeeperService) Check(ctx context.Context, req *envoy_service_auth_v3.CheckRequest) (*envoy_service_auth_v3.CheckResponse, error) {
    // Extract PoA from headers
    poaToken := req.Attributes.Request.Http.Headers["x-poa-token"]
    if poaToken == "" {
        return s.deny("Missing PoA token"), nil
    }
    
    // Parse PoA
    poa, err := ParsePoA(poaToken)
    if err != nil {
        return s.deny("Invalid PoA token: " + err.Error()), nil
    }
    
    // Verify signature
    if err := poa.VerifySignature(); err != nil {
        return s.deny("Invalid signature"), nil
    }
    
    // Check expiration
    if poa.IsExpired() {
        return s.deny("PoA expired"), nil
    }
    
    // Validate with local PoA server
    validation, err := s.localPoA.Validate(ctx, ValidationRequest{
        PoAID:       poa.ID,
        RequiredTTL: 60,
    })
    if err != nil || !validation.Valid {
        return s.deny("PoA validation failed"), nil
    }
    
    // Enforce scope
    operation := req.Attributes.Request.Http.Method
    resource := req.Attributes.Request.Http.Path
    
    if !s.scopeEnforcer.IsAllowed(poa.Scope, operation, resource) {
        return s.deny("Operation not in scope"), nil
    }
    
    // All checks passed: allow
    return &envoy_service_auth_v3.CheckResponse{
        Status: &rpc.Status{Code: int32(rpc.OK)},
        HttpResponse: &envoy_service_auth_v3.CheckResponse_OkResponse{
            OkResponse: &envoy_service_auth_v3.OkHttpResponse{
                Headers: []*envoy_api_v3_core.HeaderValueOption{
                    {
                        Header: &envoy_api_v3_core.HeaderValue{
                            Key:   "x-poa-id",
                            Value: poa.ID.String(),
                        },
                    },
                    {
                        Header: &envoy_api_v3_core.HeaderValue{
                            Key:   "x-principal-id",
                            Value: poa.PrincipalID,
                        },
                    },
                },
            },
        },
    }, nil
}

func (s *GatekeeperService) deny(reason string) *envoy_service_auth_v3.CheckResponse {
    return &envoy_service_auth_v3.CheckResponse{
        Status: &rpc.Status{
            Code:    int32(rpc.PERMISSION_DENIED),
            Message: reason,
        },
    }
}
```

## Phase 3: Advanced Features

**Goal**: Add intent validation, anomaly detection, and advanced monitoring

**Duration**: 4-6 weeks

### Step 3.1: Intent Validation

**Example: Pattern-Based Intent Validator**:

```python
from typing import List, Optional
from dataclasses import dataclass

@dataclass
class IntentPattern:
    description: str
    expected_sequence: List[str]
    max_operations: int
    allowed_deviation: float = 0.2

@dataclass
class Anomaly:
    type: str
    severity: str
    description: str
    recommendation: str

class IntentValidator:
    def validate_pattern(self, intent: IntentPattern, operations: List[dict]) -> Optional[Anomaly]:
        # Check operation count
        if len(operations) > intent.max_operations:
            return Anomaly(
                type="excessive_operations",
                severity="high",
                description=f"Expected max {intent.max_operations} operations, got {len(operations)}",
                recommendation="Revoke PoA and investigate"
            )
        
        # Check sequence matching
        actual_sequence = [op['type'] for op in operations]
        similarity = self.sequence_similarity(intent.expected_sequence, actual_sequence)
        
        if similarity < (1 - intent.allowed_deviation):
            return Anomaly(
                type="pattern_mismatch",
                severity="medium",
                description=f"Operation sequence differs from expected pattern (similarity: {similarity:.2f})",
                recommendation="Review agent behavior"
            )
        
        return None  # No anomaly
    
    def sequence_similarity(self, expected: List[str], actual: List[str]) -> float:
        # Levenshtein distance or similar algorithm
        # Simplified for example
        matches = sum(1 for e, a in zip(expected, actual) if e == a)
        return matches / max(len(expected), len(actual))
```

### Step 3.2: Semantic Intent Validation (AI-based)

```python
import openai
from sentence_transformers import SentenceTransformer

class SemanticIntentValidator:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
    
    def validate_semantic_similarity(self, stated_intent: str, actual_request: str) -> float:
        # Embed both texts
        intent_embedding = self.model.encode([stated_intent])[0]
        request_embedding = self.model.encode([actual_request])[0]
        
        # Compute cosine similarity
        similarity = self.cosine_similarity(intent_embedding, request_embedding)
        
        return similarity
    
    def cosine_similarity(self, a, b):
        import numpy as np
        return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
    
    def detect_anomaly(self, intent: str, request: str, threshold: float = 0.7) -> Optional[Anomaly]:
        similarity = self.validate_semantic_similarity(intent, request)
        
        if similarity < threshold:
            return Anomaly(
                type="semantic_mismatch",
                severity="high",
                description=f"Request semantics differ from stated intent (similarity: {similarity:.2f})",
                recommendation="Deny request and alert security team"
            )
        
        return None
```

## Reference Implementations

### Minimal Example (Python Flask)

See `examples/minimal-poa-authority` directory for a complete minimal implementation.

### Production-Ready Example (Go)

See `examples/production-poa-system` directory for a scalable implementation with:
- PoA Authority service
- Local PoA Server
- Gatekeeper (Envoy external auth)
- Intent validator
- Monitoring and alerting

## Testing Strategy

### Unit Tests

```go
func TestScopeEnforcer_IsAllowed(t *testing.T) {
    enforcer := NewScopeEnforcer()
    
    scope := Scope{
        Permissions: []Permission{
            {
                Resource: "/api/customers/*",
                Operations: []string{"read"},
            },
        },
    }
    
    tests := []struct {
        operation string
        resource  string
        expected  bool
    }{
        {"read", "/api/customers/123", true},
        {"write", "/api/customers/123", false},
        {"read", "/api/orders/456", false},
    }
    
    for _, tt := range tests {
        result := enforcer.IsAllowed(scope, tt.operation, tt.resource)
        if result != tt.expected {
            t.Errorf("IsAllowed(%s, %s) = %v, want %v", tt.operation, tt.resource, result, tt.expected)
        }
    }
}
```

### Integration Tests

```bash
# Start test environment
docker-compose -f docker-compose.test.yml up -d

# Run tests
go test ./test/integration/...

# Scenarios:
# - Issue PoA and validate
# - Sub-delegation with attenuation
# - Revocation propagation
# - Cache invalidation
# - Scope enforcement
```

### Load Tests

```bash
# Use k6 or similar
k6 run load-test.js

# Test:
# - PoA validation throughput (target: 10k req/sec)
# - Cache hit rate (target: >95%)
# - P99 latency (target: <100ms)
```

## Production Deployment

### Kubernetes Deployment

```yaml
# poa-authority-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: poa-authority
spec:
  replicas: 3
  selector:
    matchLabels:
      app: poa-authority
  template:
    metadata:
      labels:
        app: poa-authority
    spec:
      containers:
      - name: poa-authority
        image: example.com/poa-authority:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: poa-secrets
              key: database-url
        - name: SIGNING_KEY
          valueFrom:
            secretKeyRef:
              name: poa-secrets
              key: signing-key
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 2000m
            memory: 2Gi
---
apiVersion: v1
kind: Service
metadata:
  name: poa-authority
spec:
  selector:
    app: poa-authority
  ports:
  - port: 8080
    targetPort: 8080
```

### Monitoring

```yaml
# prometheus-rules.yaml
groups:
- name: poa-alerts
  rules:
  - alert: PoAValidationLatencyHigh
    expr: histogram_quantile(0.99, poa_validation_duration_seconds_bucket) > 0.1
    for: 5m
    annotations:
      summary: "PoA validation P99 latency is high"
  
  - alert: PoACacheHitRateLow
    expr: poa_cache_hit_rate < 0.95
    for: 10m
    annotations:
      summary: "PoA cache hit rate dropped below 95%"
  
  - alert: PoARevocationDelayed
    expr: poa_revocation_propagation_seconds > 5
    for: 1m
    annotations:
      summary: "PoA revocation propagation taking too long"
```

## Migration from Existing Systems

### From OAuth 2.0

1. Keep OAuth for principal authentication
2. Add PoA layer for agent delegation
3. Gradual migration: Start with new agents, migrate existing

```
Before:
  Principal → OAuth token → Agent → Service

After:
  Principal → OAuth (auth) → PoA Authority → PoA token → Agent → Service
```

### From Traditional IAM

1. Map IAM roles to PoA scopes
2. Create PoAs for service accounts
3. Gradually enforce PoA validation

## Summary

Implementation checklist:

- [ ] Phase 1: Foundation (2-4 weeks)
  - [ ] Set up CA
  - [ ] Set up database
  - [ ] Set up cache
  - [ ] Set up message bus

- [ ] Phase 2: Core (6-8 weeks)
  - [ ] PoA Authority service
  - [ ] Local PoA Server
  - [ ] Gatekeeper integration
  - [ ] Basic monitoring

- [ ] Phase 3: Advanced (4-6 weeks)
  - [ ] Intent validation
  - [ ] Anomaly detection
  - [ ] Advanced analytics
  - [ ] Production hardening

Total estimated time: **3-4 months** for full implementation.

Start small, iterate, and gradually roll out to production!
