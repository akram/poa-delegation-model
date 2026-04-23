# Diagrams: Visual Reference

This document contains visual diagrams for all key aspects of the PoA delegation model.

## Table of Contents

1. [System Architecture](#system-architecture)
2. [PoA Issuance Flow](#poa-issuance-flow)
3. [Request Validation Flow](#request-validation-flow)
4. [Delegation Chain](#delegation-chain)
5. [Revocation Propagation](#revocation-propagation)
6. [Distributed Infrastructure](#distributed-infrastructure)
7. [Trust Hierarchy](#trust-hierarchy)
8. [Component Interactions](#component-interactions)
9. [State Diagrams](#state-diagrams)

## System Architecture

### High-Level Overview

```mermaid
graph TB
    subgraph "Principals"
        USER[Human User]
        SERVICE[Service/System]
    end
    
    subgraph "PoA Authority Layer"
        ORGAUTH[Organization PoA Authority]
        REGAUTH[Regional PoA Authority]
    end
    
    subgraph "Validation Layer"
        LOCAL1[Local PoA Server us-east-1]
        LOCAL2[Local PoA Server us-west-2]
        LOCAL3[Local PoA Server eu-west-1]
    end
    
    subgraph "Enforcement Layer"
        GK1[Gatekeeper: API Gateway]
        GK2[Gatekeeper: Service Mesh]
        GK3[Gatekeeper: DB Proxy]
    end
    
    subgraph "Services"
        SVC1[Customer API]
        SVC2[Order API]
        SVC3[Database]
    end
    
    subgraph "Agents"
        AGENT1[AI Agent A]
        AGENT2[AI Agent B]
        AGENT3[AI Agent C]
    end
    
    USER --> ORGAUTH
    SERVICE --> ORGAUTH
    
    ORGAUTH --> REGAUTH
    REGAUTH --> LOCAL1
    REGAUTH --> LOCAL2
    REGAUTH --> LOCAL3
    
    LOCAL1 --> GK1
    LOCAL2 --> GK2
    LOCAL3 --> GK3
    
    AGENT1 --> GK1
    AGENT2 --> GK2
    AGENT3 --> GK3
    
    GK1 --> SVC1
    GK2 --> SVC2
    GK3 --> SVC3
    
    style ORGAUTH fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    style LOCAL1 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style GK1 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style AGENT1 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
```

## PoA Issuance Flow

### Complete Issuance Process

```mermaid
sequenceDiagram
    participant Principal
    participant PoAAuth as PoA Authority
    participant Registry
    participant Agent
    participant Notifier
    participant LocalPoA as Local PoA Servers
    
    Principal->>PoAAuth: 1. Request PoA<br/>{agent_id, scope, duration, intent}
    
    PoAAuth->>PoAAuth: 2. Authenticate Principal<br/>(verify identity)
    
    PoAAuth->>PoAAuth: 3. Authorize Principal<br/>(has authority to delegate?)
    
    PoAAuth->>PoAAuth: 4. Validate Scope<br/>(within principal's permissions?)
    
    alt Parent PoA exists (sub-delegation)
        PoAAuth->>Registry: 5a. Fetch parent PoA
        Registry-->>PoAAuth: Parent PoA details
        PoAAuth->>PoAAuth: 5b. Validate attenuation<br/>(child scope ⊆ parent scope?)
    end
    
    PoAAuth->>PoAAuth: 6. Generate PoA ID
    
    PoAAuth->>PoAAuth: 7. Create PoA document<br/>(Biscuit or JWT)
    
    PoAAuth->>PoAAuth: 8. Sign PoA<br/>(with authority private key)
    
    PoAAuth->>Registry: 9. Store PoA<br/>(with metadata)
    Registry-->>PoAAuth: Stored
    
    PoAAuth->>Notifier: 10. Notify local servers<br/>(new PoA issued)
    Notifier-->>LocalPoA: PoA issuance event
    
    PoAAuth-->>Principal: 11. Return PoA token<br/>{poa_id, token, expires_at}
    
    Principal->>Agent: 12. Deliver PoA<br/>(secure channel)
    
    Agent->>Agent: 13. Store PoA securely
```

### PoA Token Structure (Biscuit)

```mermaid
graph LR
    subgraph "Authority Block (signed by PoA Authority)"
        A1[principal: alice@example.com]
        A2[agent: agent-42@cs.example.com]
        A3[poa_id: poa-550e8400-...]
        A4[issued_at: 2026-04-23T10:00:00Z]
        A5[expires_at: 2026-05-23T10:00:00Z]
        A6[rights: read:/api/customers/*]
        A7[conditions: amount < 500]
    end
    
    subgraph "Attenuation Block 1 (added by agent-42)"
        B1[agent: agent-b@example.com]
        B2[check: resource starts_with /api/customers/us/]
        B3[check: operation != delete]
    end
    
    subgraph "Attenuation Block 2 (added by agent-b)"
        C1[agent: agent-c@example.com]
        C2[check: operation == read]
    end
    
    A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
    A7 --> B1
    B1 --> B2 --> B3
    B3 --> C1
    C1 --> C2
    
    style A1 fill:#e1f5ff
    style B1 fill:#fff3e0
    style C1 fill:#f3e5f5
```

## Request Validation Flow

### Agent Request with PoA

```mermaid
sequenceDiagram
    participant Agent
    participant Gateway as API Gateway<br/>(Gatekeeper)
    participant LocalPoA as Local PoA Server
    participant RegAuth as Regional Authority
    participant Service
    participant IntentAI as Intent Validator
    participant Audit
    
    Agent->>Gateway: 1. Request + PoA Token<br/>GET /api/customers/12345
    
    Gateway->>Gateway: 2. Extract PoA from header
    
    Gateway->>Gateway: 3. Verify signature<br/>(cryptographic validation)
    
    Gateway->>Gateway: 4. Check expiration<br/>(TTL not exceeded?)
    
    Gateway->>LocalPoA: 5. Validate PoA<br/>{poa_id, required_ttl}
    
    alt Cache hit
        LocalPoA->>LocalPoA: Check cache
        LocalPoA-->>Gateway: Valid (cached)
    else Cache miss or expired
        LocalPoA->>RegAuth: Query upstream
        RegAuth-->>LocalPoA: Valid + scope + TTL
        LocalPoA->>LocalPoA: Cache result
        LocalPoA-->>Gateway: Valid + scope
    end
    
    Gateway->>Gateway: 6. Enforce scope<br/>(is operation allowed?)
    
    Gateway->>Gateway: 7. Check conditions<br/>(constraints met?)
    
    alt Intent validation enabled
        Gateway->>IntentAI: 8. Validate intent<br/>{stated_intent, actual_request}
        IntentAI->>IntentAI: Check pattern, volume, semantics
        IntentAI-->>Gateway: Valid / Anomaly detected
    end
    
    alt All validations pass
        Gateway->>Service: 9. Forward request<br/>(add context headers)
        Service-->>Gateway: Response
        Gateway->>Audit: 10. Log success
        Gateway-->>Agent: Response
    else Validation fails
        Gateway->>Audit: 10. Log failure
        Gateway-->>Agent: 403 Forbidden
    end
```

### Scope Enforcement Logic

```mermaid
graph TD
    START[Request arrives]
    
    START --> EXTRACT[Extract operation & resource]
    
    EXTRACT --> CHECK_OP{Operation in<br/>allowed list?}
    CHECK_OP -->|No| DENY1[Deny: insufficient_scope]
    CHECK_OP -->|Yes| CHECK_RES{Resource matches<br/>pattern?}
    
    CHECK_RES -->|No| DENY2[Deny: resource_not_allowed]
    CHECK_RES -->|Yes| CHECK_COND{Conditions<br/>met?}
    
    CHECK_COND -->|No| DENY3[Deny: condition_not_met]
    CHECK_COND -->|Yes| CHECK_CONST{Constraints<br/>satisfied?}
    
    CHECK_CONST -->|No| DENY4[Deny: constraint_violated]
    CHECK_CONST -->|Yes| CHECK_RATE{Rate limit<br/>OK?}
    
    CHECK_RATE -->|No| DENY5[Deny: rate_limit_exceeded]
    CHECK_RATE -->|Yes| ALLOW[Allow request]
    
    DENY1 --> LOG[Log denial]
    DENY2 --> LOG
    DENY3 --> LOG
    DENY4 --> LOG
    DENY5 --> LOG
    ALLOW --> LOG2[Log success]
    
    style DENY1 fill:#ffcdd2,stroke:#c62828
    style DENY2 fill:#ffcdd2,stroke:#c62828
    style DENY3 fill:#ffcdd2,stroke:#c62828
    style DENY4 fill:#ffcdd2,stroke:#c62828
    style DENY5 fill:#ffcdd2,stroke:#c62828
    style ALLOW fill:#c8e6c9,stroke:#2e7d32
```

## Delegation Chain

### Multi-Level Delegation

```mermaid
graph TD
    PRINCIPAL[Principal: alice@example.com<br/>Full access to /api/**]
    
    AGENT_A[Agent A: workflow-manager<br/>PoA-1: read/write /api/**<br/>Constraint: amount < 10000]
    
    AGENT_B[Agent B: payment-processor<br/>PoA-2: read/write /api/orders/**<br/>Constraint: amount < 5000]
    
    AGENT_C[Agent C: payment-executor<br/>PoA-3: write /api/payments/**<br/>Constraint: amount < 2000]
    
    SERVICE[Service: Payment API]
    
    PRINCIPAL -->|Issues PoA-1<br/>Scope: /api/**| AGENT_A
    AGENT_A -->|Issues PoA-2<br/>Attenuated: /api/orders/**| AGENT_B
    AGENT_B -->|Issues PoA-3<br/>Attenuated: /api/payments/**| AGENT_C
    AGENT_C -->|Request with PoA-3| SERVICE
    
    SERVICE -->|Validates chain<br/>C ← B ← A ← Principal| VALIDATION{Chain valid?}
    VALIDATION -->|Yes| ALLOW[Process payment<br/>if amount < 2000]
    VALIDATION -->|No| DENY[Reject]
    
    style PRINCIPAL fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    style AGENT_A fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style AGENT_B fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style AGENT_C fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style ALLOW fill:#c8e6c9,stroke:#2e7d32
    style DENY fill:#ffcdd2,stroke:#c62828
```

### Scope Attenuation Visualization

```mermaid
graph LR
    subgraph "Principal Scope"
        P1[Resources: /api/**]
        P2[Operations: create, read, update, delete]
        P3[Conditions: none]
        P4[Max amount: unlimited]
    end
    
    subgraph "Agent A Scope (Level 1)"
        A1[Resources: /api/**]
        A2[Operations: read, update, delete]
        A3[Conditions: none]
        A4[Max amount: 10000]
    end
    
    subgraph "Agent B Scope (Level 2)"
        B1[Resources: /api/orders/**]
        B2[Operations: read, update]
        B3[Conditions: none]
        B4[Max amount: 5000]
    end
    
    subgraph "Agent C Scope (Level 3)"
        C1[Resources: /api/payments/**]
        C2[Operations: update]
        C3[Conditions: status=pending]
        C4[Max amount: 2000]
    end
    
    P1 --> A1
    P2 --> A2
    P3 --> A3
    P4 --> A4
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
    B4 --> C4
    
    style P1 fill:#e1f5ff
    style A1 fill:#fff3e0
    style B1 fill:#f3e5f5
    style C1 fill:#e8f5e9
```

## Revocation Propagation

### Real-Time Revocation Flow

```mermaid
sequenceDiagram
    participant Principal
    participant PoAAuth as PoA Authority
    participant Registry
    participant PubSub
    participant Local1 as Local PoA<br/>us-east-1
    participant Local2 as Local PoA<br/>us-west-2
    participant Local3 as Local PoA<br/>eu-west-1
    participant Agent
    participant Service
    
    Principal->>PoAAuth: 1. Revoke PoA<br/>{poa_id, reason, cascade}
    
    PoAAuth->>PoAAuth: 2. Verify Principal<br/>(authorized to revoke?)
    
    PoAAuth->>Registry: 3. Mark as revoked
    Registry-->>PoAAuth: Updated
    
    PoAAuth->>PubSub: 4. Publish revocation event<br/>{poa_id, timestamp, cascade}
    
    par Broadcast to all local servers
        PubSub->>Local1: Revocation event
        PubSub->>Local2: Revocation event
        PubSub->>Local3: Revocation event
    end
    
    Local1->>Local1: 5. Invalidate cache
    Local2->>Local2: 5. Invalidate cache
    Local3->>Local3: 5. Invalidate cache
    
    alt Cascade enabled
        Local1->>Local1: Revoke child PoAs
        Local2->>Local2: Revoke child PoAs
        Local3->>Local3: Revoke child PoAs
    end
    
    PoAAuth-->>Principal: 6. Confirmation<br/>{revoked, propagated_to: [...]}
    
    Note over Agent,Service: Agent attempts to use revoked PoA
    
    Agent->>Service: Request + PoA
    Service->>Local1: Validate PoA
    Local1-->>Service: Invalid (revoked)
    Service-->>Agent: 403 Forbidden
```

### Revocation State Propagation

```mermaid
stateDiagram-v2
    [*] --> Active: PoA issued
    
    Active --> Revoked: Principal revokes
    Active --> Expired: TTL reached
    Active --> CascadeRevoked: Parent revoked<br/>(cascade=true)
    
    Revoked --> PropagatingRevocation: Broadcast to local servers
    PropagatingRevocation --> FullyRevoked: All servers ack
    
    CascadeRevoked --> PropagatingRevocation
    
    Expired --> [*]
    FullyRevoked --> [*]
    
    note right of Active
        - Cached by local servers
        - Validated on each request
        - Can be sub-delegated
    end note
    
    note right of FullyRevoked
        - All caches invalidated
        - Future requests denied
        - Audit trail preserved
    end note
```

## Distributed Infrastructure

### DNS-like Architecture

```mermaid
graph TB
    subgraph "Organization Level"
        ROOT[Root PoA Authority<br/>org.example.com]
        REPLICA[Replica<br/>(Failover)]
    end
    
    subgraph "Regional Level - Americas"
        REG_US[Regional Authority<br/>us.poa.example.com]
    end
    
    subgraph "Regional Level - Europe"
        REG_EU[Regional Authority<br/>eu.poa.example.com]
    end
    
    subgraph "Regional Level - Asia"
        REG_APAC[Regional Authority<br/>apac.poa.example.com]
    end
    
    subgraph "Local Level - US East"
        LOCAL_USE1[Local PoA Server<br/>us-east-1a]
        LOCAL_USE2[Local PoA Server<br/>us-east-1b]
    end
    
    subgraph "Local Level - US West"
        LOCAL_USW1[Local PoA Server<br/>us-west-2a]
    end
    
    subgraph "Local Level - EU"
        LOCAL_EU1[Local PoA Server<br/>eu-west-1a]
        LOCAL_EU2[Local PoA Server<br/>eu-west-1b]
    end
    
    subgraph "Services - us-east-1a"
        SVC1[API Gateway]
        SVC2[Service Mesh]
    end
    
    ROOT -.->|Replicates| REPLICA
    ROOT --> REG_US
    ROOT --> REG_EU
    ROOT --> REG_APAC
    
    REG_US --> LOCAL_USE1
    REG_US --> LOCAL_USE2
    REG_US --> LOCAL_USW1
    
    REG_EU --> LOCAL_EU1
    REG_EU --> LOCAL_EU2
    
    LOCAL_USE1 --> SVC1
    LOCAL_USE1 --> SVC2
    
    style ROOT fill:#e1f5ff,stroke:#01579b,stroke-width:4px
    style REG_US fill:#fff3e0,stroke:#e65100,stroke-width:3px
    style LOCAL_USE1 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style SVC1 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
```

### Cache Hierarchy

```mermaid
graph TB
    REQUEST[Service Request:<br/>"Validate poa-550e8400-..."]
    
    L1[Layer 1: In-Memory Cache<br/>Local PoA Server<br/>TTL: 60s, Latency: ~1ms]
    
    L2[Layer 2: Regional Cache<br/>Regional Authority<br/>TTL: 300s, Latency: ~10ms]
    
    L3[Layer 3: Source of Truth<br/>Org Authority DB<br/>Permanent, Latency: ~50ms]
    
    RESPONSE[Response:<br/>{valid: true, scope: {...}}]
    
    REQUEST --> L1
    L1 -->|Cache hit| RESPONSE
    L1 -->|Cache miss| L2
    L2 -->|Cache hit| L1
    L2 -->|Cache miss| L3
    L3 --> L2
    L2 --> RESPONSE
    
    style L1 fill:#c8e6c9,stroke:#2e7d32
    style L2 fill:#fff9c4,stroke:#f57f17
    style L3 fill:#ffccbc,stroke:#bf360c
```

## Trust Hierarchy

### Certificate Chain

```mermaid
graph TD
    ROOT[Root CA Certificate<br/>Self-signed<br/>Validity: 20 years<br/>Offline, HSM-protected]
    
    ORG[Organization PoA Authority Cert<br/>Signed by Root CA<br/>Validity: 10 years<br/>Key Usage: Cert Sign, Digital Signature]
    
    REG_US[Regional Authority Cert - US<br/>Signed by Org Authority<br/>Validity: 5 years]
    
    REG_EU[Regional Authority Cert - EU<br/>Signed by Org Authority<br/>Validity: 5 years]
    
    POA1[PoA Token 1<br/>Signed by Regional US<br/>Validity: 30 days<br/>Agent: agent-42]
    
    POA2[PoA Token 2<br/>Signed by Regional EU<br/>Validity: 7 days<br/>Agent: agent-99]
    
    ROOT -->|Signs| ORG
    ORG -->|Signs| REG_US
    ORG -->|Signs| REG_EU
    REG_US -->|Signs| POA1
    REG_EU -->|Signs| POA2
    
    style ROOT fill:#ffcdd2,stroke:#c62828,stroke-width:4px
    style ORG fill:#f8bbd0,stroke:#880e4f,stroke-width:3px
    style REG_US fill:#e1bee7,stroke:#4a148c,stroke-width:2px
    style REG_EU fill:#e1bee7,stroke:#4a148c,stroke-width:2px
    style POA1 fill:#c5cae9,stroke:#1a237e,stroke-width:1px
    style POA2 fill:#c5cae9,stroke:#1a237e,stroke-width:1px
```

### Trust Verification

```mermaid
sequenceDiagram
    participant Service
    participant Gatekeeper
    participant PoA as PoA Token
    participant RegCert as Regional Cert
    participant OrgCert as Org Cert
    participant RootCert as Root CA Cert
    
    Service->>Gatekeeper: Request + PoA Token
    
    Gatekeeper->>PoA: 1. Extract certificate chain
    PoA-->>Gatekeeper: [PoA, RegCert, OrgCert, RootCert]
    
    Gatekeeper->>Gatekeeper: 2. Verify PoA signature<br/>using RegCert public key
    
    Gatekeeper->>RegCert: 3. Verify RegCert signature<br/>using OrgCert public key
    
    Gatekeeper->>OrgCert: 4. Verify OrgCert signature<br/>using RootCert public key
    
    Gatekeeper->>RootCert: 5. Verify RootCert<br/>is trusted root (in trust store)
    
    alt All signatures valid
        Gatekeeper-->>Service: ✅ Trust chain verified
    else Any signature invalid
        Gatekeeper-->>Service: ❌ Trust chain broken
    end
```

## Component Interactions

### Complete System Interaction

```mermaid
graph TB
    subgraph "External"
        PRINCIPAL[Principal]
        AGENT[AI Agent]
    end
    
    subgraph "PoA Authority"
        ISSUE[Issuance Service]
        VALIDATE[Validation Service]
        REVOKE[Revocation Service]
        REGISTRY[(PoA Registry)]
    end
    
    subgraph "Distribution"
        PUBSUB[Pub/Sub<br/>Revocations]
        CACHE[Distributed Cache]
    end
    
    subgraph "Local Validation"
        LOCAL[Local PoA Server]
        LOCALCACHE[(Local Cache)]
    end
    
    subgraph "Enforcement"
        GATEKEEPER[Gatekeeper]
        INTENT[Intent Validator]
        SCOPE[Scope Enforcer]
    end
    
    subgraph "Backend"
        SERVICE[Service/API]
        DB[(Database)]
    end
    
    subgraph "Observability"
        AUDIT[Audit Logger]
        METRICS[Metrics Collector]
        ALERTS[Alerting]
    end
    
    PRINCIPAL -->|1. Request PoA| ISSUE
    ISSUE -->|2. Store| REGISTRY
    ISSUE -->|3. Return token| PRINCIPAL
    PRINCIPAL -->|4. Deliver| AGENT
    
    AGENT -->|5. Request + PoA| GATEKEEPER
    GATEKEEPER -->|6. Validate| LOCAL
    LOCAL -->|7. Check cache| LOCALCACHE
    LOCAL -->|8. Query if miss| VALIDATE
    VALIDATE -->|9. Query| REGISTRY
    
    GATEKEEPER -->|10. Enforce scope| SCOPE
    GATEKEEPER -->|11. Validate intent| INTENT
    
    GATEKEEPER -->|12. Forward if valid| SERVICE
    SERVICE -->|13. Query| DB
    
    GATEKEEPER -->|14. Log all actions| AUDIT
    GATEKEEPER -->|15. Send metrics| METRICS
    
    PRINCIPAL -->|Revoke| REVOKE
    REVOKE -->|Update| REGISTRY
    REVOKE -->|Broadcast| PUBSUB
    PUBSUB -->|Notify| LOCAL
    LOCAL -->|Invalidate| LOCALCACHE
    
    INTENT -->|Anomaly detected| ALERTS
    
    style PRINCIPAL fill:#e1f5ff
    style AGENT fill:#e8f5e9
    style ISSUE fill:#fff3e0
    style GATEKEEPER fill:#f3e5f5
    style SERVICE fill:#e0f2f1
```

## State Diagrams

### PoA Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> Requested: Principal requests
    
    Requested --> Validating: Authority receives
    Validating --> Rejected: Validation fails
    Validating --> Issued: Validation passes
    
    Issued --> Active: Agent receives token
    
    Active --> InUse: Agent makes request
    InUse --> Active: Request completed
    
    Active --> NearExpiry: TTL < 24h
    NearExpiry --> Active: Renewed
    NearExpiry --> Expired: TTL reached
    
    Active --> Revoked: Principal/Authority revokes
    InUse --> Revoked: Revoked during use
    NearExpiry --> Revoked: Revoked
    
    Expired --> [*]
    Rejected --> [*]
    Revoked --> [*]
    
    note right of Active
        Normal operating state
        - Cached by local servers
        - Validated on requests
        - Can be sub-delegated
    end note
    
    note right of Revoked
        Terminal state
        - Propagated to all servers
        - Cache invalidated
        - Child PoAs revoked (if cascade)
    end note
```

### Agent Request States

```mermaid
stateDiagram-v2
    [*] --> Received: Request arrives
    
    Received --> ExtractingPoA: Extract PoA token
    ExtractingPoA --> MissingPoA: No PoA found
    ExtractingPoA --> VerifyingSignature: PoA found
    
    VerifyingSignature --> InvalidSignature: Signature invalid
    VerifyingSignature --> CheckingExpiry: Signature valid
    
    CheckingExpiry --> Expired: TTL exceeded
    CheckingExpiry --> ValidatingPoA: Not expired
    
    ValidatingPoA --> PoAInvalid: PoA revoked/invalid
    ValidatingPoA --> EnforcingScope: PoA valid
    
    EnforcingScope --> ScopeViolation: Operation not allowed
    EnforcingScope --> CheckingConditions: In scope
    
    CheckingConditions --> ConditionFailed: Conditions not met
    CheckingConditions --> ValidatingIntent: Conditions met
    
    ValidatingIntent --> IntentViolation: Anomaly detected
    ValidatingIntent --> Allowed: All checks pass
    
    Allowed --> ForwardingToService: Proceed
    ForwardingToService --> [*]: Response sent
    
    MissingPoA --> Rejected
    InvalidSignature --> Rejected
    Expired --> Rejected
    PoAInvalid --> Rejected
    ScopeViolation --> Rejected
    ConditionFailed --> Rejected
    IntentViolation --> Rejected
    
    Rejected --> LoggingFailure: Log & alert
    LoggingFailure --> [*]: 403 Forbidden sent
    
    style Allowed fill:#c8e6c9,stroke:#2e7d32
    style Rejected fill:#ffcdd2,stroke:#c62828
```

## Summary

These diagrams illustrate:

1. **System Architecture**: Hierarchical, distributed components
2. **PoA Issuance**: Complete flow from request to delivery
3. **Request Validation**: Multi-layer checking with caching
4. **Delegation Chain**: Scope attenuation across levels
5. **Revocation**: Real-time propagation to all validators
6. **Distributed Infrastructure**: DNS-like local servers
7. **Trust Hierarchy**: Certificate chains and verification
8. **Component Interactions**: How all pieces work together
9. **State Diagrams**: Lifecycle of PoAs and requests

The visual representation makes the PoA model easier to understand and implement.
