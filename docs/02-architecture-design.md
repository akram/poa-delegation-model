# Architecture Design: PoA Delegation System

## Table of Contents

1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [Distributed PoA Server Infrastructure](#distributed-poa-server-infrastructure)
4. [Data Flow](#data-flow)
5. [Security Architecture](#security-architecture)
6. [Scalability and Performance](#scalability-and-performance)
7. [Implementation Technologies](#implementation-technologies)

## System Overview

The PoA delegation system consists of hierarchical components that work together to provide secure, scalable agent delegation:

```mermaid
graph TB
    subgraph "Trust Layer"
        ROOT[Root CA]
        ORGAUTH[Organization PoA Authority]
    end
    
    subgraph "Regional Layer"
        REGAUTH1[Regional PoA Authority US]
        REGAUTH2[Regional PoA Authority EU]
    end
    
    subgraph "Local Layer"
        LOCAL1[Local PoA Server us-east-1]
        LOCAL2[Local PoA Server us-west-2]
        LOCAL3[Local PoA Server eu-west-1]
    end
    
    subgraph "Service Layer"
        GK1[Service A Gatekeeper]
        GK2[Service B Gatekeeper]
        GK3[Service C Gatekeeper]
    end
    
    subgraph "Agent Layer"
        AGENT1[Agent A]
        AGENT2[Agent B]
        AGENT3[Agent C]
    end
    
    ROOT --> ORGAUTH
    ORGAUTH --> REGAUTH1
    ORGAUTH --> REGAUTH2
    REGAUTH1 --> LOCAL1
    REGAUTH1 --> LOCAL2
    REGAUTH2 --> LOCAL3
    
    LOCAL1 --> GK1
    LOCAL1 --> GK2
    LOCAL2 --> GK3
    
    AGENT1 --> GK1
    AGENT2 --> GK2
    AGENT3 --> GK3
    
    style ROOT fill:#f99,stroke:#333,stroke-width:4px
    style ORGAUTH fill:#9f9,stroke:#333,stroke-width:3px
    style REGAUTH1 fill:#99f,stroke:#333,stroke-width:2px
    style LOCAL1 fill:#ff9,stroke:#333,stroke-width:2px
    style GK1 fill:#f9f,stroke:#333,stroke-width:1px
    style AGENT1 fill:#9ff,stroke:#333,stroke-width:1px
```

### Design Goals

1. **Decentralized Validation**: Local PoA servers provide low-latency validation without central bottleneck
2. **Hierarchical Trust**: Certificate chains establish trust from root to leaf
3. **Real-time Revocation**: Revocations propagate immediately to all validators
4. **Scalability**: Caching and distribution support high request volumes
5. **Security**: Cryptographic guarantees at every layer
6. **Auditability**: Complete trail of all delegations and operations

## Component Architecture

### 1. Root Certificate Authority (Root CA)

**Purpose**: Establishes the root of trust for the entire PoA system.

**Responsibilities**:
- Issue certificates to Organization PoA Authorities
- Maintain root certificate (self-signed)
- Publish certificate revocation lists (CRL)
- Provide OCSP responder for certificate validation

**Technology**:
- Standard X.509 PKI
- HSM (Hardware Security Module) for key storage
- Offline root CA (air-gapped for security)

**Interface**:
```
Certificate Issuance (manual, secured process):
  POST /ca/issue
  {
    "subject": "CN=example.com PoA Authority",
    "validity": "10 years",
    "key_usage": ["cert_sign", "crl_sign"]
  }
  
Certificate Validation:
  GET /ca/cert/{cert_id}
  GET /ca/crl
  GET /ca/ocsp (OCSP responder)
```

### 2. Organization PoA Authority

**Purpose**: Manages PoA issuance, validation, and revocation for an organization.

**Responsibilities**:
- Issue PoAs to agents within the organization
- Validate PoA requests (scope, principal authority, agent identity)
- Sign PoAs with organizational private key
- Maintain PoA registry (all issued PoAs)
- Process revocation requests
- Broadcast revocations to regional/local servers
- Delegate authority to regional authorities

**Components**:

```mermaid
graph LR
    API[API Gateway]
    AUTH[Authentication]
    AUTHZ[Authorization Engine]
    SIGNER[PoA Signer]
    REGISTRY[PoA Registry]
    REVOKE[Revocation Service]
    NOTIFY[Notification Service]
    
    API --> AUTH
    AUTH --> AUTHZ
    AUTHZ --> SIGNER
    SIGNER --> REGISTRY
    AUTHZ --> REVOKE
    REVOKE --> NOTIFY
    NOTIFY --> REGIONAL[Regional Authorities]
    
    style SIGNER fill:#f99,stroke:#333,stroke-width:2px
    style REGISTRY fill:#9f9,stroke:#333,stroke-width:2px
    style NOTIFY fill:#99f,stroke:#333,stroke-width:2px
```

**Data Stores**:
- **PoA Registry**: All issued PoAs (PostgreSQL/CockroachDB)
- **Revocation List**: Revoked PoA IDs (Redis/Valkey for fast lookup)
- **Audit Log**: All operations (append-only log, S3/Kafka)

**APIs**:

```yaml
# PoA Issuance
POST /poa/issue
Authorization: Bearer {principal_token}
Content-Type: application/json

{
  "agent_id": "agent-42@cs.example.com",
  "scope": {
    "permissions": [...],
    "constraints": {...}
  },
  "duration": "30d",
  "parent_poa_id": null  # or parent PoA for sub-delegation
}

Response:
{
  "poa_id": "poa-550e8400-...",
  "poa_token": "eyJ...",  # signed JWT or Biscuit
  "expires_at": "2026-05-23T10:00:00Z"
}

# PoA Validation
GET /poa/validate/{poa_id}
Response:
{
  "valid": true,
  "expires_at": "2026-05-23T10:00:00Z",
  "scope": {...},
  "ttl": 3600  # seconds until next validation required
}

# PoA Revocation
POST /poa/revoke
Authorization: Bearer {principal_token}
{
  "poa_id": "poa-550e8400-...",
  "reason": "Agent misbehavior detected"
}

Response:
{
  "revoked": true,
  "revoked_at": "2026-04-23T12:00:00Z",
  "propagated_to": ["us-east-1", "us-west-2", "eu-west-1"]
}

# PoA Query
GET /poa/search?agent_id=agent-42@cs.example.com
GET /poa/search?principal_id=alice@example.com
GET /poa/chain/{poa_id}  # get full delegation chain
```

### 3. Regional PoA Authority

**Purpose**: Manages PoA operations for a geographic region or organizational division.

**Responsibilities**:
- Delegate from Organization Authority
- Issue PoAs within regional scope
- Coordinate with local PoA servers
- Aggregate revocation notifications
- Provide regional failover

**Deployment**:
- Deployed in each major region (US, EU, APAC, etc.)
- Receives delegated authority from Org Authority
- Can issue PoAs only within regional scope

### 4. Local PoA Server

**Purpose**: Provide low-latency PoA validation for services within a cluster/zone.

**Key Design**: Similar to DNS resolvers – distributed caching layer.

**Responsibilities**:
- Cache PoA validations (with TTL)
- Query upstream authority when cache miss or expired
- Receive real-time revocation notifications
- Provide fast validation for gatekeepers
- Handle high query volume (thousands/sec)

**Cache Strategy**:

```
┌─────────────────────────────────────┐
│ Local PoA Server Cache              │
├─────────────────────────────────────┤
│ PoA ID          | Valid | TTL       │
├─────────────────────────────────────┤
│ poa-550e8400... | true  | 3600s     │
│ poa-660f9511... | false | -         │ (revoked, cached as invalid)
│ poa-770g0622... | true  | 1800s     │
└─────────────────────────────────────┘

Validation Flow:
1. Service queries: "Is poa-550e8400... valid?"
2. Check cache:
   - If cached and TTL > 0: Return cached result (fast path)
   - If expired or not cached: Query upstream authority
3. Upstream query:
   - Query Regional/Org Authority
   - Cache response with TTL
4. Return result to service
```

**Revocation Notification**:

```
PoA Authority → Local PoA Server (WebSocket/gRPC stream):
{
  "event": "revocation",
  "poa_id": "poa-550e8400-...",
  "revoked_at": "2026-04-23T12:00:00Z",
  "cascade": true  # revoke child PoAs too
}

Local PoA Server:
- Immediately invalidate cache entry
- Mark as revoked (cache negative result)
- If cascade: invalidate all child PoAs
```

**Critical Operations (RequiredTTL: 0)**:

```
Service → Local PoA Server:
{
  "poa_id": "poa-550e8400-...",
  "operation": "transfer",
  "amount": 10000,
  "required_ttl": 0  # must validate in real-time
}

Local PoA Server:
- Bypass cache
- Query upstream authority immediately
- Return fresh validation result
```

**Implementation**:

```go
type LocalPoAServer struct {
    cache       *TTLCache
    upstream    PoAAuthorityClient
    revocations *RevocationListener
}

func (s *LocalPoAServer) Validate(ctx context.Context, req *ValidationRequest) (*ValidationResponse, error) {
    // Critical operation: bypass cache
    if req.RequiredTTL == 0 {
        return s.upstream.Validate(ctx, req.PoAID)
    }
    
    // Check cache
    if cached, ok := s.cache.Get(req.PoAID); ok {
        if cached.TTL > time.Now() {
            return cached.Response, nil
        }
    }
    
    // Cache miss or expired: query upstream
    resp, err := s.upstream.Validate(ctx, req.PoAID)
    if err != nil {
        return nil, err
    }
    
    // Cache result
    s.cache.Set(req.PoAID, resp, time.Duration(resp.TTL)*time.Second)
    
    return resp, nil
}

func (s *LocalPoAServer) HandleRevocation(rev *RevocationEvent) {
    // Invalidate cache
    s.cache.Delete(rev.PoAID)
    
    // Cache as revoked (negative caching)
    s.cache.SetRevoked(rev.PoAID)
    
    // Cascade to children
    if rev.Cascade {
        children := s.cache.GetChildren(rev.PoAID)
        for _, child := range children {
            s.HandleRevocation(&RevocationEvent{PoAID: child, Cascade: true})
        }
    }
}
```

### 5. Gatekeeper / Guardrail

**Purpose**: Validate PoAs and enforce scopes at service boundaries.

**Placement**:
- API Gateway (north-south traffic)
- Service Mesh Sidecar (east-west traffic)
- Database Proxy
- Message Queue Consumer

**Validation Process**:

```mermaid
sequenceDiagram
    participant Agent
    participant Gatekeeper
    participant LocalPoA
    participant Service
    
    Agent->>Gatekeeper: Request + PoA Token
    
    Gatekeeper->>Gatekeeper: 1. Verify signature
    Gatekeeper->>Gatekeeper: 2. Check expiration
    
    Gatekeeper->>LocalPoA: 3. Validate PoA
    LocalPoA-->>Gatekeeper: Valid + Scope
    
    Gatekeeper->>Gatekeeper: 4. Check scope<br/>Is operation allowed?
    Gatekeeper->>Gatekeeper: 5. Check conditions<br/>Are constraints met?
    Gatekeeper->>Gatekeeper: 6. Intent validation<br/>(optional)
    
    alt Valid
        Gatekeeper->>Service: Forward request
        Service-->>Gatekeeper: Response
        Gatekeeper-->>Agent: Response
        Gatekeeper->>Gatekeeper: Log success
    else Invalid
        Gatekeeper-->>Agent: 403 Forbidden
        Gatekeeper->>Gatekeeper: Log failure
    end
```

**Gatekeeper Logic**:

```go
type Gatekeeper struct {
    poaServer    LocalPoAServerClient
    scopeChecker ScopeEnforcer
    intentChecker IntentValidator
    auditor      AuditLogger
}

func (g *Gatekeeper) ValidateRequest(ctx context.Context, req *ServiceRequest) error {
    // Extract PoA from request
    poa, err := ExtractPoA(req)
    if err != nil {
        return fmt.Errorf("missing or invalid PoA: %w", err)
    }
    
    // 1. Verify cryptographic signature
    if err := poa.VerifySignature(); err != nil {
        g.auditor.Log("signature_invalid", poa.ID, req)
        return fmt.Errorf("invalid signature: %w", err)
    }
    
    // 2. Check expiration
    if poa.IsExpired() {
        g.auditor.Log("poa_expired", poa.ID, req)
        return fmt.Errorf("PoA expired")
    }
    
    // 3. Query Local PoA Server for revocation check
    validation, err := g.poaServer.Validate(ctx, &ValidationRequest{
        PoAID:       poa.ID,
        RequiredTTL: req.CriticalOperation ? 0 : 60,
    })
    if err != nil || !validation.Valid {
        g.auditor.Log("poa_invalid", poa.ID, req)
        return fmt.Errorf("PoA not valid: %w", err)
    }
    
    // 4. Scope enforcement: Is this operation allowed?
    if !g.scopeChecker.IsAllowed(poa.Scope, req.Operation, req.Resource) {
        g.auditor.Log("scope_violation", poa.ID, req)
        return fmt.Errorf("operation not in scope")
    }
    
    // 5. Condition checking: Are constraints met?
    if !g.scopeChecker.CheckConditions(poa.Scope.Constraints, req) {
        g.auditor.Log("condition_violation", poa.ID, req)
        return fmt.Errorf("constraints not met")
    }
    
    // 6. Intent validation (optional, for advanced security)
    if poa.Intent != nil {
        anomaly := g.intentChecker.DetectAnomaly(poa.Intent, req)
        if anomaly != nil {
            g.auditor.Log("intent_anomaly", poa.ID, req, anomaly)
            return fmt.Errorf("request does not match stated intent: %s", anomaly)
        }
    }
    
    // All checks passed
    g.auditor.Log("access_granted", poa.ID, req)
    return nil
}
```

**Integration Points**:

1. **Envoy Filter** (Service Mesh):
```yaml
http_filters:
  - name: poa-gatekeeper
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
      grpc_service:
        envoy_grpc:
          cluster_name: poa-gatekeeper
      failure_mode_allow: false
```

2. **API Gateway** (Kong, Ambassador, etc.):
```yaml
plugins:
  - name: poa-gatekeeper
    config:
      poa_server: http://local-poa-server:8080
      enforce_intent: true
      audit_log: true
```

3. **Application-Level Middleware**:
```go
func PoAMiddleware(poaServer LocalPoAServerClient) func(http.Handler) http.Handler {
    gatekeeper := NewGatekeeper(poaServer)
    
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            if err := gatekeeper.ValidateRequest(r.Context(), ParseRequest(r)); err != nil {
                http.Error(w, "Forbidden: "+err.Error(), http.StatusForbidden)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

### 6. Intent Validation Engine

**Purpose**: Validate that agent behavior matches stated intent.

**Techniques**:

1. **Pattern Matching**:
```go
type IntentPattern struct {
    Description string
    ExpectedSequence []string  // e.g., ["lookup_customer", "fetch_order", "send_email"]
    MaxOperations int
    AllowedResources []string
}

func (e *IntentValidator) ValidatePattern(intent *Intent, history []*Operation) *Anomaly {
    // Check if operation sequence matches expected pattern
    if !MatchesSequence(history, intent.ExpectedSequence) {
        return &Anomaly{Type: "pattern_mismatch", Severity: "high"}
    }
    
    // Check operation count
    if len(history) > intent.MaxOperations {
        return &Anomaly{Type: "excessive_operations", Severity: "medium"}
    }
    
    return nil
}
```

2. **Volume Analysis**:
```go
func (e *IntentValidator) DetectVolumeAnomaly(intent *Intent, operations []*Operation) *Anomaly {
    // Compare with baseline
    baseline := e.learner.GetBaseline(intent.Description)
    
    current := CountOperations(operations)
    if current > baseline.Mean + 3*baseline.StdDev {
        return &Anomaly{
            Type: "volume_anomaly",
            Severity: "high",
            Details: fmt.Sprintf("Expected ~%d ops, got %d", baseline.Mean, current),
        }
    }
    
    return nil
}
```

3. **Semantic Similarity** (ML-based):
```go
func (e *IntentValidator) CheckSemanticSimilarity(intent *Intent, request *Request) *Anomaly {
    // Embed stated intent
    intentEmbedding := e.embedder.Embed(intent.Description)
    
    // Embed actual request
    requestEmbedding := e.embedder.Embed(request.String())
    
    // Compute cosine similarity
    similarity := CosineSimilarity(intentEmbedding, requestEmbedding)
    
    if similarity < 0.7 {  // threshold
        return &Anomaly{
            Type: "semantic_mismatch",
            Severity: "high",
            Details: fmt.Sprintf("Similarity: %.2f", similarity),
        }
    }
    
    return nil
}
```

## Distributed PoA Server Infrastructure

### Deployment Architecture

```mermaid
graph TB
    subgraph "Organization PoA Authority (Primary)"
        ORG_PRIMARY[Org Authority Primary]
        ORG_REPLICA[Org Authority Replica]
        ORG_DB[(PoA Registry DB)]
    end
    
    subgraph "Region: US"
        REG_US[Regional Authority US]
        LOCAL_US_EAST[Local PoA us-east-1]
        LOCAL_US_WEST[Local PoA us-west-2]
        CACHE_US_EAST[(Cache)]
        CACHE_US_WEST[(Cache)]
    end
    
    subgraph "Region: EU"
        REG_EU[Regional Authority EU]
        LOCAL_EU_WEST[Local PoA eu-west-1]
        LOCAL_EU_CENTRAL[Local PoA eu-central-1]
        CACHE_EU_WEST[(Cache)]
        CACHE_EU_CENTRAL[(Cache)]
    end
    
    subgraph "Services in us-east-1"
        SVC1[Service A]
        SVC2[Service B]
    end
    
    ORG_PRIMARY --> ORG_REPLICA
    ORG_PRIMARY --> ORG_DB
    ORG_PRIMARY --> REG_US
    ORG_PRIMARY --> REG_EU
    
    REG_US --> LOCAL_US_EAST
    REG_US --> LOCAL_US_WEST
    
    REG_EU --> LOCAL_EU_WEST
    REG_EU --> LOCAL_EU_CENTRAL
    
    LOCAL_US_EAST --> CACHE_US_EAST
    LOCAL_US_WEST --> CACHE_US_WEST
    LOCAL_EU_WEST --> CACHE_EU_WEST
    LOCAL_EU_CENTRAL --> CACHE_EU_CENTRAL
    
    SVC1 --> LOCAL_US_EAST
    SVC2 --> LOCAL_US_EAST
    
    style ORG_PRIMARY fill:#f99,stroke:#333,stroke-width:3px
    style REG_US fill:#99f,stroke:#333,stroke-width:2px
    style LOCAL_US_EAST fill:#ff9,stroke:#333,stroke-width:2px
```

### Revocation Propagation

**Challenge**: Revocations must propagate to all validators immediately.

**Solution**: Pub/Sub + WebSocket streams

```mermaid
sequenceDiagram
    participant Principal
    participant OrgAuth as Org Authority
    participant PubSub as Revocation PubSub
    participant LocalUS as Local PoA (US)
    participant LocalEU as Local PoA (EU)
    participant Service
    
    Principal->>OrgAuth: Revoke PoA
    OrgAuth->>OrgAuth: Add to revocation list
    OrgAuth->>PubSub: Publish revocation event
    
    par Broadcast to all local servers
        PubSub->>LocalUS: Revocation event
        PubSub->>LocalEU: Revocation event
    end
    
    LocalUS->>LocalUS: Invalidate cache
    LocalEU->>LocalEU: Invalidate cache
    
    Note over LocalUS,LocalEU: Future requests will fail
    
    Service->>LocalUS: Validate revoked PoA
    LocalUS-->>Service: Invalid (revoked)
```

**Implementation**:

```go
// Org Authority: Publish revocation
func (auth *OrgAuthority) RevokePoA(ctx context.Context, poaID string, reason string) error {
    // Add to revocation list
    if err := auth.db.AddRevocation(poaID, reason); err != nil {
        return err
    }
    
    // Publish to all subscribers
    event := &RevocationEvent{
        PoAID:     poaID,
        RevokedAt: time.Now(),
        Reason:    reason,
        Cascade:   true,
    }
    
    return auth.pubsub.Publish("revocations", event)
}

// Local PoA Server: Subscribe to revocations
func (local *LocalPoAServer) Start() {
    sub := local.pubsub.Subscribe("revocations")
    
    go func() {
        for msg := range sub {
            var event RevocationEvent
            json.Unmarshal(msg.Data, &event)
            
            local.HandleRevocation(&event)
        }
    }()
}
```

### Caching Strategy

**Multi-Layer Cache**:

```
┌──────────────────────────────────────┐
│ Layer 1: In-Memory (Local PoA Server)│  <-- Millisecond latency
├──────────────────────────────────────┤
│ TTL: 1-60 minutes (configurable)     │
│ Storage: Redis/Valkey                │
└──────────────────────────────────────┘
           ↕ (cache miss)
┌──────────────────────────────────────┐
│ Layer 2: Regional Authority          │  <-- Sub-second latency
├──────────────────────────────────────┤
│ TTL: 5-60 minutes                    │
│ Storage: Distributed cache           │
└──────────────────────────────────────┘
           ↕ (cache miss)
┌──────────────────────────────────────┐
│ Layer 3: Org Authority (Source)      │  <-- ~1 second latency
├──────────────────────────────────────┤
│ Storage: PostgreSQL/CockroachDB      │
└──────────────────────────────────────┘
```

**Cache Invalidation**:

1. **Time-based**: TTL expires, must revalidate
2. **Event-based**: Revocation event invalidates immediately
3. **Manual**: Admin can purge cache

**Cache Key Design**:

```
poa:{poa_id}:validation → {valid: bool, ttl: timestamp, scope: {...}}
poa:{poa_id}:revoked → {revoked: true, at: timestamp}
poa:{agent_id}:list → [poa_id1, poa_id2, ...]
```

## Data Flow

### 1. PoA Issuance Flow

```mermaid
sequenceDiagram
    participant Principal
    participant OrgAuth as Org PoA Authority
    participant Registry as PoA Registry
    participant Agent
    
    Principal->>OrgAuth: 1. Request PoA<br/>{agent_id, scope, duration}
    OrgAuth->>OrgAuth: 2. Authenticate Principal
    OrgAuth->>OrgAuth: 3. Authorize<br/>(Principal has authority?)
    OrgAuth->>OrgAuth: 4. Validate scope
    OrgAuth->>OrgAuth: 5. Generate PoA ID
    OrgAuth->>OrgAuth: 6. Sign PoA
    OrgAuth->>Registry: 7. Store PoA
    OrgAuth-->>Principal: 8. Return PoA token
    Principal->>Agent: 9. Deliver PoA (secure channel)
    Agent->>Agent: 10. Store PoA securely
```

### 2. Agent Request Flow with PoA Validation

```mermaid
sequenceDiagram
    participant Agent
    participant Gatekeeper
    participant LocalPoA as Local PoA Server
    participant RegAuth as Regional Authority
    participant Service
    
    Agent->>Gatekeeper: 1. Request + PoA Token
    Gatekeeper->>Gatekeeper: 2. Verify signature
    Gatekeeper->>LocalPoA: 3. Validate PoA
    
    alt Cache hit
        LocalPoA-->>Gatekeeper: Valid (cached)
    else Cache miss
        LocalPoA->>RegAuth: Query upstream
        RegAuth-->>LocalPoA: Valid + TTL
        LocalPoA->>LocalPoA: Cache result
        LocalPoA-->>Gatekeeper: Valid
    end
    
    Gatekeeper->>Gatekeeper: 4. Enforce scope
    Gatekeeper->>Gatekeeper: 5. Check conditions
    Gatekeeper->>Service: 6. Forward request
    Service-->>Gatekeeper: 7. Response
    Gatekeeper-->>Agent: 8. Response
    Gatekeeper->>Gatekeeper: 9. Audit log
```

### 3. Sub-Delegation Flow

```mermaid
sequenceDiagram
    participant Principal
    participant AgentA as Agent A
    participant OrgAuth as Org Authority
    participant AgentB as Agent B
    participant Service
    
    Note over Principal,AgentA: Agent A has PoA from Principal
    
    AgentA->>OrgAuth: 1. Request sub-delegation<br/>{agent_b_id, narrowed_scope, parent_poa_id}
    OrgAuth->>OrgAuth: 2. Validate Agent A's PoA
    OrgAuth->>OrgAuth: 3. Check scope attenuation<br/>(B's scope ⊆ A's scope?)
    OrgAuth->>OrgAuth: 4. Check delegation depth
    OrgAuth->>OrgAuth: 5. Sign new PoA for Agent B
    OrgAuth-->>AgentA: 6. Return PoA for B
    AgentA->>AgentB: 7. Deliver PoA
    
    Note over AgentB,Service: Agent B uses sub-delegated PoA
    
    AgentB->>Service: Request + PoA
    Service->>Service: Validate PoA chain<br/>(B ← A ← Principal)
```

### 4. Revocation Flow

```mermaid
sequenceDiagram
    participant Principal
    participant OrgAuth as Org Authority
    participant PubSub
    participant LocalUS as Local PoA (US)
    participant LocalEU as Local PoA (EU)
    participant Service
    participant Agent
    
    Principal->>OrgAuth: 1. Revoke PoA
    OrgAuth->>OrgAuth: 2. Add to revocation list
    OrgAuth->>PubSub: 3. Publish event
    
    par Broadcast
        PubSub->>LocalUS: Revocation event
        PubSub->>LocalEU: Revocation event
    end
    
    LocalUS->>LocalUS: Invalidate cache
    LocalEU->>LocalEU: Invalidate cache
    
    Note over Agent,Service: Agent attempts to use revoked PoA
    
    Agent->>Service: Request + PoA
    Service->>LocalUS: Validate PoA
    LocalUS-->>Service: Invalid (revoked)
    Service-->>Agent: 403 Forbidden
```

## Security Architecture

### Cryptographic Foundation

**Key Hierarchy**:

```
Root CA Private Key (offline, HSM-protected)
  ├── Org Authority Certificate (10 year validity)
  │   ├── Regional Authority Certificate (5 year validity)
  │   │   ├── PoA Signing Key (1 year validity, rotated)
  │   │   │   └── Individual PoA Signatures
```

**Signature Chain Verification**:

```go
func VerifyPoAChain(poa *PoA, rootCert *x509.Certificate) error {
    // 1. Verify PoA signature with issuer's public key
    if !VerifySignature(poa.Signature, poa.Payload, poa.IssuerPublicKey) {
        return errors.New("invalid PoA signature")
    }
    
    // 2. Verify issuer's certificate chain up to root
    certChain := poa.CertificateChain
    for i := 0; i < len(certChain)-1; i++ {
        cert := certChain[i]
        issuerCert := certChain[i+1]
        
        if !VerifyCertificate(cert, issuerCert) {
            return fmt.Errorf("invalid certificate at depth %d", i)
        }
    }
    
    // 3. Verify final certificate is signed by root
    finalCert := certChain[len(certChain)-1]
    if !VerifyCertificate(finalCert, rootCert) {
        return errors.New("certificate chain does not root to trusted CA")
    }
    
    return nil
}
```

### Threat Model and Mitigations

| Threat | Mitigation |
|--------|------------|
| **Agent impersonation** | Agent must prove possession of private key corresponding to agent_id |
| **PoA forgery** | Cryptographic signatures prevent unauthorized PoA creation |
| **Scope escalation** | Gatekeepers enforce scope; each delegation must narrow scope |
| **Replay attacks** | PoAs include nonces and timestamps; requests include nonces |
| **Revocation bypass** | Real-time revocation propagation; critical ops require fresh validation |
| **Man-in-the-middle** | TLS for all communication; certificate pinning for PoA servers |
| **Cache poisoning** | Cache entries signed by PoA server; verify signatures on cache retrieval |
| **Insider threat (compromised agent)** | Intent validation detects anomalous behavior; immediate revocation |
| **DDoS on PoA servers** | Rate limiting; distributed local servers; caching reduces upstream load |

### Defense in Depth Layers

1. **Network Layer**: TLS 1.3, mTLS for service-to-service
2. **Authentication Layer**: Strong agent authentication (client certificates, tokens)
3. **Authorization Layer**: PoA validation and scope enforcement
4. **Semantic Layer**: Intent validation and anomaly detection
5. **Audit Layer**: Comprehensive logging of all operations
6. **Detection Layer**: ML-based behavioral analysis
7. **Response Layer**: Automatic PoA revocation on anomaly detection

## Scalability and Performance

### Performance Targets

| Metric | Target |
|--------|--------|
| **Validation latency (cached)** | < 10ms (p99) |
| **Validation latency (uncached)** | < 100ms (p99) |
| **Validation throughput (local server)** | > 10,000 req/sec |
| **Revocation propagation time** | < 5 seconds (p99) |
| **PoA issuance latency** | < 500ms |
| **Cache hit rate** | > 95% |

### Scaling Strategies

1. **Horizontal Scaling**:
   - Deploy multiple Local PoA Servers per region
   - Load balance across servers
   - Stateless design (shared cache backend)

2. **Caching**:
   - Multi-layer caching (local, regional, org)
   - High TTL for stable PoAs (minutes to hours)
   - Negative caching for revoked PoAs

3. **Batching**:
   - Batch validation requests to upstream
   - Batch revocation notifications

4. **Geographic Distribution**:
   - Local PoA Servers in every cluster/zone
   - Regional Authorities for geographic coverage
   - CDN-like distribution model

5. **Read Replicas**:
   - Org Authority has read replicas for validation queries
   - Write operations (issuance, revocation) go to primary

### Capacity Planning

**Example: 1000 agents, 1M requests/day**

```
Requests: 1,000,000 / day = ~12 req/sec average, ~120 req/sec peak

With 95% cache hit rate:
- Cached validations: 11.4 req/sec (< 1ms each)
- Upstream validations: 0.6 req/sec (< 100ms each)

Single Local PoA Server capacity: 10,000 req/sec
→ 1 server can handle 833x current peak load
→ Deploy 2 servers for redundancy

Cache size:
- 1000 agents × average 2 PoAs per agent = 2000 PoAs
- Each cache entry: ~1KB
- Total cache: 2 MB (negligible)
```

## Implementation Technologies

### Recommended Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **PoA Authority** | Go or Rust | Performance, security, strong typing |
| **Token Format** | Biscuit or JWT | Cryptographic attenuation (Biscuit preferred) |
| **Database** | PostgreSQL or CockroachDB | ACID guarantees, relational model for PoA registry |
| **Cache** | Redis or Valkey | High-performance, TTL support |
| **Pub/Sub** | NATS or Kafka | Real-time revocation notifications |
| **Service Mesh** | Istio or Linkerd | Gatekeeper integration via Envoy filters |
| **API Gateway** | Kong or Envoy Gateway | North-south traffic validation |
| **Monitoring** | Prometheus + Grafana | Metrics and alerting |
| **Logging** | Loki or OpenSearch | Centralized audit logs |
| **Tracing** | Jaeger or Tempo | Request tracing across components |

### Open Source Foundations

- **AAuth**: Use as protocol foundation (IETF draft)
- **Biscuit**: Token format for attenuation
- **SpiceDB**: Relationship-based authorization engine
- **Envoy**: Service proxy for gatekeeper integration
- **SPIRE**: Workload identity for agent authentication

## Summary

The PoA delegation system architecture provides:

1. **Hierarchical trust** through certificate chains
2. **Distributed validation** via local PoA servers (DNS-like)
3. **Real-time revocation** through pub/sub propagation
4. **High performance** through multi-layer caching
5. **Strong security** through cryptographic signatures and intent validation
6. **Scalability** through horizontal scaling and geographic distribution
7. **Composability** by leveraging existing standards (PKI, OAuth, AAuth, Biscuit)

The architecture balances security, performance, and operational simplicity to provide a practical foundation for agent delegation at scale.
