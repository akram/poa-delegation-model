# Conceptual Design: Power of Attorney for AI Agents

## Table of Contents

1. [Introduction](#introduction)
2. [The Human PoA Analogy](#the-human-poa-analogy)
3. [Core Concepts](#core-concepts)
4. [Design Principles](#design-principles)
5. [Trust Model](#trust-model)
6. [Lifecycle Management](#lifecycle-management)

## Introduction

The Power of Attorney (PoA) delegation model for AI agents borrows from centuries-old legal frameworks that govern how humans delegate authority to act on their behalf. This model provides a comprehensive solution for agent authentication, authorization, and delegation that addresses the unique challenges of autonomous agents operating in distributed systems.

### Why PoA for Agents?

Current authentication and authorization systems were designed for human users:
- Interactive login flows
- Long-lived sessions
- Direct user consent at critical moments
- Ambient authority models

AI agents have different requirements:
- Autonomous operation without human intervention
- Chain of delegations (agent → agent → agent)
- Fine-grained, dynamic scoping
- Real-time revocation across distributed systems
- Accountability and audit trails
- Protection against agent misbehavior

## The Human PoA Analogy

### How Power of Attorney Works in Human Society

When a person (the **Principal**) grants power of attorney to another person (the **Agent**):

1. **Authority Delegation**: The Principal explicitly defines what the Agent can do
2. **Scope Limitation**: The PoA specifies exactly what actions are permitted
3. **Trusted Authority**: The PoA is witnessed/certified by a trusted third party (notary, government office)
4. **Verification**: Institutions check the PoA before honoring the Agent's actions
5. **Dual Identity**: The Agent acts in their own name but for the Principal's benefit
6. **Revocation**: The Principal can cancel the PoA at any time
7. **Attenuation**: The Agent can further delegate, but only with narrower scope
8. **Accountability**: The Agent is responsible for their actions
9. **Fraud Protection**: Additional checks for high-risk operations

### Types of Human PoA

Understanding human PoA types helps design agent delegation:

| Type | Scope | Duration | Use Case |
|------|-------|----------|----------|
| **General PoA** | Broad authority | Fixed term | Managing affairs while abroad |
| **Specific PoA** | Limited to specific actions | Single transaction | Real estate sale, bank transfer |
| **Lasting/Durable PoA** | Survives incapacitation | Until revoked or death | Healthcare, financial decisions |
| **Springing PoA** | Activates on condition | Conditional | Becomes active if Principal is incapacitated |

### Mapping to Agent Delegation

| Human PoA Concept | Agent Delegation Equivalent |
|-------------------|----------------------------|
| Principal | Service, user, or parent agent granting authority |
| Agent | AI agent, service, or subprocess receiving authority |
| Notary/Authority | PoA Authority Service (certificate authority for delegation) |
| PoA Document | Cryptographically signed PoA token (e.g., Biscuit) |
| Scope | Permission set, resource paths, operations, constraints |
| Witness/Registration | PoA Authority signature and blockchain/ledger entry |
| Institution Verification | Gatekeeper/Guardrail validation before service access |
| Revocation | Real-time PoA invalidation broadcast |
| Sub-delegation | Agent-to-agent delegation with scope attenuation |

## Core Concepts

### 1. Principal

**Definition**: The entity that delegates authority to an Agent.

**Types of Principals**:
- **Human User**: A person delegating to an AI agent
- **Service**: A service delegating to an agent for automation
- **Parent Agent**: An agent that further delegates to child agents

**Responsibilities**:
- Define clear scope and constraints
- Choose appropriate Agents
- Monitor Agent behavior
- Revoke PoA when necessary
- Maintain accountability

**Example**:
```
Principal: alice@example.com
Delegates to: customer-service-agent-42
Scope: Handle customer inquiries for orders < $500
Duration: 30 days
```

### 2. Agent

**Definition**: The entity that receives delegated authority and acts on behalf of the Principal.

**Characteristics**:
- **Has its own identity**: The Agent is identified as itself, not impersonating the Principal
- **Acts within scope**: Cannot exceed delegated permissions
- **Can sub-delegate**: May delegate to other agents with narrower scope
- **Is accountable**: Actions are logged and attributed to the Agent
- **Can be revoked**: PoA can be canceled at any time

**Types of Agents**:
- **Personal AI Assistant**: Acts for a specific user
- **Service Agent**: Automates tasks for a service
- **Workflow Agent**: Orchestrates multi-step processes
- **Agency/Team**: Group of agents working collaboratively

**Example**:
```
Agent: customer-service-agent-42
Identity: spiffe://example.com/agent/cs/bot-42
Certificate: X.509 SVID from SPIRE
Acts for: alice@example.com
Current Scope: Read customer records, Update order status (amount < $500)
Sub-agents: 2 (email-responder-7, order-lookup-3)
```

#### Agent Identity and Authentication

**Core Principle**: All agents MUST have cryptographic identity based on X.509 certificates.

**Identity Options**:

1. **SPIFFE/SPIRE (Recommended for cloud-native deployments)**
   ```
   Identity: spiffe://example.com/agent/cs/bot-42
   Certificate: X.509 SVID (SPIFFE Verifiable Identity Document)
   Issued by: SPIRE server
   Validity: 1 hour (auto-rotated)
   Key: Private key on agent, public key in certificate
   ```
   
   **Advantages**:
   - Automatic certificate rotation (short-lived, reduces blast radius)
   - Zero-touch bootstrap (workload attestation)
   - Designed for service/agent workloads
   - Handles thousands of agents with minimal ops burden
   - Uses X.509 certificates under the hood

2. **Traditional X.509 PKI**
   ```
   Identity: CN=bot-42, OU=Agents, O=Example Corp
   Certificate: X.509 certificate
   Issued by: Organization CA
   Validity: 90 days - 1 year
   Key: Private key on agent, public key in certificate
   ```
   
   **Advantages**:
   - Works with existing enterprise PKI
   - Familiar to security teams
   - Suitable for air-gapped or traditional environments
   - Longer validity periods (if desired)

**Agent Identity Format**:

The canonical agent identity format is the **SPIFFE ID** (URI):
```
spiffe://<trust-domain>/agent/<organizational-path>/<agent-name>

Examples:
- spiffe://example.com/agent/customer-service/bot-42
- spiffe://example.com/agent/workflow/payment-processor
- spiffe://example.com/agent/personal/alice/assistant
```

Traditional X.509 Distinguished Names are also supported:
```
CN=bot-42, OU=customer-service, O=example.com
```

**Authentication Methods**:

When agents access services, they authenticate via:

1. **mTLS (Mutual TLS)** - Recommended
   - Agent presents X.509 certificate in TLS handshake
   - TLS handshake proves agent possesses private key
   - Service validates certificate chain to trusted CA
   - Agent identity extracted from certificate
   
2. **OAuth Client Credentials** - Alternative for simpler deployments
   - Agent uses client_id/client_secret
   - Not cryptographic identity (shared secret)
   - Less secure, but easier to implement

**PoA Binding to Agent Identity**:

Critical security measure: PoA must be bound to agent identity

```
PoA token contains:
  agent_id: "spiffe://example.com/agent/cs/bot-42"

When agent uses PoA:
  1. Agent presents certificate via mTLS
  2. Gatekeeper extracts identity from certificate
  3. Gatekeeper validates: cert.identity == PoA.agent_id
  4. If match: Proceed with authorization
  5. If mismatch: Reject (prevents PoA theft)
```

**Why Certificate-Based Identity?**

✅ **Cryptographic proof**: Agent proves possession of private key
✅ **No agent registry needed**: Certificate infrastructure IS the registry
✅ **Offline verification**: Services can validate locally
✅ **Revocation**: Certificate revocation (CRL/OCSP) or short TTL (SPIRE)
✅ **Standards-based**: Uses existing PKI/TLS infrastructure
✅ **mTLS support**: Perfect for service-to-service authentication

**Trust Model**:

```
Root CA (or SPIRE Trust Domain)
  ↓ signs
Organization Agent CA
  ↓ signs
Agent Certificates ←── Agent Identity Verified Here

Separately:
PoA Authority
  ↓ signs
PoA Tokens ←── Delegation Authorization

At validation:
  Both must be valid AND bound (cert.identity == PoA.agent_id)
```

**No Agent Registry Required**:

Unlike traditional IAM systems, PoA does NOT require a central agent registry:

- **At PoA issuance**: Principal specifies agent_id, PoA Authority does NOT verify agent exists
- **At PoA usage**: Agent proves identity via certificate from trusted CA
- **Trust anchor**: The CA infrastructure (SPIRE or traditional PKI) serves as the source of truth for agent identities

**Optional: Agent Pre-Approval Policies**

Organizations MAY implement additional policies:

```
Option A: Certificate Issuance Policy
  - Only approved agents receive certificates from CA
  - CA policy controls who can become an agent
  
Option B: PoA Issuance Policy
  - PoA Authority checks agent against approved list
  - Additional application-level control
  
Option C: Trust CA Scope
  - Only certificates from specific CAs are accepted
  - E.g., only SPIRE or specific internal CA
```

These are **organizational policies**, not requirements of the core PoA protocol.

### 3. Power of Attorney (PoA) Document

**Definition**: A cryptographically signed token that encodes the delegation relationship, scope, and constraints.

**Components**:

```json
{
  "poa_id": "poa-550e8400-e29b-41d4-a716-446655440000",
  "version": "1.0",
  "issued_at": "2026-04-23T10:00:00Z",
  "expires_at": "2026-05-23T10:00:00Z",
  "issuer": {
    "principal_id": "alice@example.com",
    "principal_type": "human"
  },
  "agent": {
    "agent_id": "agent-42@cs.example.com",
    "agent_type": "service_agent",
    "public_key": "..."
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
          { "field": "amount", "operator": "<", "value": 500 }
        ]
      }
    ],
    "constraints": {
      "max_amount": 500,
      "allowed_hours": "09:00-17:00 UTC",
      "rate_limit": "100 requests/hour"
    }
  },
  "attestation": {
    "authority": "poa-authority.example.com",
    "signature": "...",
    "certificate_chain": [...]
  },
  "revocation": {
    "revocation_endpoint": "https://poa-authority.example.com/revoke",
    "revocation_id": "rev-550e8400-..."
  },
  "chain": {
    "parent_poa_id": null,
    "depth": 0,
    "max_depth": 3
  }
}
```

**Key Properties**:
- **Immutable**: Once issued, cannot be modified (only revoked)
- **Cryptographically verifiable**: Signature chain proves authenticity
- **Self-contained**: Contains all information needed for validation
- **Attenuated**: Each delegation in chain must narrow scope
- **Time-bounded**: Has expiration (TTL)

### 4. Scope

**Definition**: The precise set of permissions, resources, operations, and constraints that define what an Agent can do.

**Scope Dimensions**:

1. **Resources**: What the Agent can access
   - URI patterns: `/api/customers/*`, `/data/project-x/**`
   - Resource types: `database:orders`, `service:email`

2. **Operations**: What actions the Agent can perform
   - CRUD: `create`, `read`, `update`, `delete`
   - Custom: `approve`, `refund`, `send_email`

3. **Conditions**: When and how operations are allowed
   - Value constraints: `amount < 500`, `status == "pending"`
   - Time constraints: `business_hours`, `before: 2026-12-31`
   - Rate limits: `max 100 requests/hour`

4. **Intent**: What the Agent is trying to accomplish
   - Declared intent: "Respond to customer inquiry about order status"
   - Semantic validation: Does the actual request match stated intent?

**Scope Attenuation**:

Crucial principle: **Each delegation can only narrow scope, never widen it**.

```
Principal: alice@example.com
  Scope: Full access to /api/*

    ↓ Delegates to Agent A
    Scope: Read/write to /api/customers/*

      ↓ Agent A delegates to Agent B
      Scope: Read-only to /api/customers/us/*

        ↓ Agent B delegates to Agent C
        Scope: Read-only to /api/customers/us/active/*
          (Cannot escalate to write, cannot access /api/customers/eu/*)
```

### 5. PoA Authority

**Definition**: A trusted service that issues, validates, and manages PoAs.

**Responsibilities**:

1. **Issuance**:
   - Verify Principal identity
   - Validate agent_id format (but does NOT verify agent exists)
   - Validate scope is within Principal's authority
   - Generate PoA with cryptographic signature
   - Record PoA in registry/ledger

2. **Validation**:
   - Verify PoA signature and certificate chain
   - Check PoA hasn't been revoked
   - Validate scope attenuation in delegation chains
   - Provide validation responses to Gatekeepers

3. **Revocation**:
   - Process revocation requests from Principals
   - Broadcast revocation to local PoA servers
   - Maintain revocation lists (CRL-like)

4. **Attestation**:
   - Provide proof of current PoA validity
   - Issue short-lived validation tokens
   - Support OCSP-like online validation

**Hierarchy**:

```
Root PoA Authority (organization-wide)
  ├── Regional PoA Authority (US)
  │   ├── Local PoA Server (us-east-1)
  │   └── Local PoA Server (us-west-2)
  └── Regional PoA Authority (EU)
      ├── Local PoA Server (eu-west-1)
      └── Local PoA Server (eu-central-1)
```

### 6. Gatekeeper / Guardrail

**Definition**: A component that validates PoAs and enforces scopes before allowing agents to perform operations.

**Validation Process**:

1. **PoA Verification**:
   - Check cryptographic signature
   - Verify certificate chain to trusted authority
   - Confirm PoA hasn't expired (TTL check)
   - Query PoA server for revocation status

2. **Scope Enforcement**:
   - Verify requested operation is within scope
   - Check resource access is permitted
   - Validate conditions are met
   - Enforce rate limits and constraints

3. **Intent Validation** (Advanced):
   - Compare stated intent with actual request
   - Use AI/ML to detect anomalies
   - Flag suspicious patterns

4. **Audit Logging**:
   - Record all validation attempts
   - Log successful and failed operations
   - Maintain audit trail for accountability

**Placement**:

Gatekeepers exist at service boundaries:
- **API Gateway**: Validates before routing requests
- **Service Mesh**: Sidecar validates inter-service calls
- **Database Proxy**: Validates before query execution
- **Message Queue**: Validates before publishing/consuming

### 7. PoA Server (Local)

**Definition**: A distributed service deployed within an organization/region that provides low-latency PoA validation.

**Purpose**: Similar to DNS resolvers, local PoA servers:
- Cache PoA validations locally (with TTL)
- Query upstream authorities for validation
- Receive real-time revocation notifications
- Provide fast validation for high-frequency operations

**Operations**:

1. **Caching**:
   ```
   Service → Local PoA Server: "Is poa-550e8400-... valid?"
   Local PoA Server: [checks cache]
     - If cached and TTL > 0: Return cached result
     - If expired or unknown: Query upstream authority
   ```

2. **Upstream Validation**:
   ```
   Local PoA Server → PoA Authority: "Validate poa-550e8400-..."
   PoA Authority: Returns validation response + TTL
   Local PoA Server: Caches response for TTL duration
   ```

3. **Revocation Notifications**:
   ```
   PoA Authority: [PoA revoked]
   PoA Authority → All Local PoA Servers: "poa-550e8400-... revoked"
   Local PoA Servers: Invalidate cache immediately
   ```

4. **Critical Operations** (RequiredTTL: 0):
   ```
   Service: "Transfer $10,000 (RequiredTTL: 0)"
   Local PoA Server: Bypass cache, query authority in real-time
   ```

## Design Principles

### 1. Separation of Concerns

The model separates distinct aspects:
- **Identity**: Who is the agent?
- **Authentication**: Prove the agent is who they claim to be
- **Authorization**: What can the agent do?
- **Delegation**: Who granted this authority?
- **Revocation**: How to cancel authority?
- **Audit**: What did the agent do?

### 2. Principle of Least Privilege

Agents receive only the minimum permissions needed:
- Start with zero access
- Grant specific permissions explicitly
- Use scope attenuation in delegation chains
- Time-bound all delegations

### 3. Defense in Depth

Multiple layers of protection:
- Cryptographic signatures (authenticity)
- Certificate chains (trust)
- Scope validation (authorization)
- Intent detection (semantic security)
- Rate limiting (abuse prevention)
- Audit logging (accountability)

### 4. Explicit Over Implicit

Everything is explicit and verifiable:
- Delegations are formally documented (PoA token)
- Scope is precisely defined (not ambient)
- Authority is traceable (certificate chain)
- Actions are auditable (logs)

### 5. Composability

The model composes existing technologies:
- Standard PKI for trust chains
- Standard token formats (JWT, Biscuit)
- Standard protocols (OAuth, AAuth)
- Standard relationship models (Zanzibar)

### 6. Performance with Security

Balance security with operational requirements:
- Local caching with TTL
- Real-time revocation for critical operations
- Distributed validation infrastructure
- Asynchronous revocation propagation

## Trust Model

### Trust Hierarchy

```mermaid
graph TD
    ROOT[Root Certificate Authority]
    ROOT --> ORG1[Organization PoA Authority]
    ROOT --> ORG2[Other Org PoA Authority]
    
    ORG1 --> REG1[Regional Authority US]
    ORG1 --> REG2[Regional Authority EU]
    
    REG1 --> LOCAL1[Local PoA Server us-east-1]
    REG1 --> LOCAL2[Local PoA Server us-west-2]
    
    LOCAL1 --> SVC1[Service A Gatekeeper]
    LOCAL1 --> SVC2[Service B Gatekeeper]
    
    style ROOT fill:#f99,stroke:#333,stroke-width:4px
    style ORG1 fill:#9f9,stroke:#333,stroke-width:2px
    style REG1 fill:#99f,stroke:#333,stroke-width:2px
    style LOCAL1 fill:#ff9,stroke:#333,stroke-width:2px
    style SVC1 fill:#f9f,stroke:#333,stroke-width:1px
```

### Chain of Trust

1. **Root Authority**: Self-signed certificate, trust anchor
2. **Organizational Authority**: Certificate signed by root
3. **Regional Authority**: Certificate signed by org authority
4. **PoA Issuance**: PoAs signed by regional authority
5. **Validation**: Gatekeepers verify chain up to root

### Trust Assumptions

**We trust**:
- Root certificate authority (secured, audited)
- Cryptographic primitives (signatures, hashing)
- PoA Authority implementation (open source, reviewed)
- Principal authentication (strong authentication required)

**We do NOT trust**:
- Agents (they must prove authority via PoA)
- Network (PoAs are cryptographically verifiable)
- Local services (must validate through Gatekeeper)
- Cached validations (must respect TTL and revocations)

## Lifecycle Management

### PoA Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested: Principal requests PoA
    Requested --> Issued: Authority validates & signs
    Issued --> Active: Agent uses PoA
    Active --> Active: Operations within scope
    Active --> Expired: TTL reached
    Active --> Revoked: Principal/Authority revokes
    Expired --> [*]
    Revoked --> [*]
    
    note right of Active
        - Cached by local servers
        - Validated by gatekeepers
        - Can be sub-delegated
    end note
```

### 1. PoA Request

Principal requests PoA issuance:

```
Principal (alice@example.com):
  - Authenticates to PoA Authority (OAuth/OIDC for humans, mTLS for services)
  - Specifies Agent ID (agent-42@cs.example.com or spiffe://example.com/agent/cs/bot-42)
  - Optionally provides Agent's public key or certificate
  - Defines Scope (permissions, constraints)
  - Sets Duration (30 days)
  
PoA Authority:
  - Verifies Principal identity
  - Validates agent_id format
  - Validates Scope is within Principal's own authority
  - Generates PoA ID
  
Note: PoA Authority does NOT verify the agent exists at this point.
The PoA is a statement: "IF an entity proves they are agent-42, THEN they can act within this scope."
Agent identity is verified when the agent USES the PoA (via mTLS or other cryptographic proof).
```

### 2. PoA Issuance

Authority creates and signs PoA:

```
PoA Authority:
  - Creates PoA document
  - Signs with private key
  - Includes certificate chain
  - Records in PoA registry
  - Returns PoA to Principal
  
Principal:
  - Delivers PoA to Agent (secure channel)
  
Agent:
  - Stores PoA securely
  - Uses PoA in requests to services
```

### 3. PoA Validation

Service validates PoA on each request:

**Option A: Bearer Token (JWT only)**
```
Agent → Service: Request + PoA token (Authorization: Bearer ...)

Service Gatekeeper:
  1. Verify PoA JWT signature (PoA Authority public key)
  2. Check expiration (TTL)
  3. Query Local PoA Server for revocation status
  4. Validate scope: Is operation allowed?
  5. Check conditions: Are constraints met?
  6. Log validation result
  
If valid: Allow operation
If invalid: Reject with error

⚠️  Security Note: PoA can be stolen and reused (bearer token problem)
```

**Option B: mTLS + JWT (Recommended for strong security)**
```
Agent → Service: [mTLS with agent certificate] + PoA token

Service Gatekeeper:
  1. mTLS handshake validates agent certificate
     - Certificate from trusted CA (SPIFFE/SPIRE or traditional PKI)
     - Agent proves possession of private key (automatic in TLS)
  
  2. Extract agent identity from certificate
     - SPIFFE ID: spiffe://example.com/agent/cs/bot-42
     - Or X.509 DN: CN=bot-42, OU=Agents, O=Example
  
  3. Verify PoA JWT signature
  4. Check expiration and revocation
  
  5. BINDING CHECK: cert.identity == PoA.agent_id
     - Ensures PoA token belongs to this specific agent
     - Prevents PoA theft (even if JWT stolen, attacker needs private key)
  
  6. Validate scope and conditions
  7. Log validation result

If all checks pass: Allow operation
If any check fails: Reject with error

✅ Secure: Token theft useless without agent's private key
```

**Option C: JWT + DPoP (Proof-of-Possession over HTTPS)**
```
Agent → Service: 
  Authorization: DPoP {poa-jwt}
  DPoP: {proof-jwt-signed-by-agent}

Service Gatekeeper:
  1. Validate PoA JWT signature
  2. Validate DPoP proof JWT (signed by agent's private key)
  3. Verify DPoP binds to PoA (hash matching)
  4. Verify agent public key in DPoP matches PoA.agent_id
  5. Validate scope and conditions
  
✅ Better than bearer token, works over HTTPS without mTLS
```

### 4. PoA Sub-Delegation

Agent delegates to child agent:

```
Agent A (has PoA from Principal):
  - Creates new PoA for Agent B
  - Scope must be subset of Agent A's scope (attenuation)
  - References parent PoA ID
  - Sends to PoA Authority for signing
  
PoA Authority:
  - Validates Agent A's PoA is active
  - Confirms scope attenuation (B's scope ⊆ A's scope)
  - Checks delegation depth limit
  - Signs new PoA for Agent B
  
Result: Agent B has PoA with narrower scope, traceable to Principal
```

### 5. PoA Renewal

Before expiration, PoA can be renewed:

```
Principal or Agent:
  - Requests renewal from PoA Authority
  - May update scope or extend duration
  
PoA Authority:
  - Validates current PoA is still active
  - Issues new PoA with updated expiration
  - Optional: Revokes old PoA to prevent overlap
```

### 6. PoA Revocation

Principal or Authority cancels PoA:

```
Principal:
  - Requests revocation (e.g., agent misbehavior detected)
  
PoA Authority:
  - Adds PoA ID to revocation list
  - Broadcasts revocation to all Local PoA Servers
  - Invalidates any child PoAs in delegation chain
  
Local PoA Servers:
  - Invalidate cached validations immediately
  - Reject future requests with this PoA
  
Services:
  - Existing operations may complete (graceful)
  - New operations with revoked PoA are rejected
```

### 7. PoA Expiration

PoA reaches end of TTL:

```
PoA Authority:
  - PoA expires naturally
  - No longer validates
  
Local PoA Servers:
  - Cache entries expire
  
Services:
  - Reject operations with expired PoA
  
Agent:
  - Must request renewal or new PoA from Principal
```

## Intent Detection and Semantic Validation

### The Challenge

Traditional authorization checks are mechanical:
- "Does this token have permission X?"
- "Is resource Y in the allowed set?"

But agents can abuse permissions within scope:
- Agent with "read customer data" reads ALL customers (data exfiltration)
- Agent with "send email" sends spam
- Agent with "update order" modifies unrelated orders

### The Solution: Intent Validation

Agents declare **intent** when requesting PoA:

```json
{
  "intent": {
    "description": "Respond to customer inquiries about order status",
    "expected_operations": [
      "read customer by email",
      "read orders for customer",
      "send email with order status"
    ],
    "expected_frequency": "~10 operations per inquiry",
    "expected_pattern": "sequential: lookup customer → fetch orders → compose email → send"
  }
}
```

Gatekeepers/Guardrails validate actual behavior matches intent:

```
Agent Request: Read customers WHERE created_at > '2020-01-01' LIMIT 1000000
Gatekeeper Analysis:
  - Stated intent: "Respond to customer inquiries"
  - Actual request: Mass data export
  - Verdict: DENY (anomaly detected)
```

### Intent Validation Techniques

1. **Pattern Matching**:
   - Expected: `lookup customer → fetch order → send email`
   - Actual: `fetch all orders` → Anomaly!

2. **Volume Analysis**:
   - Expected: ~10 operations per inquiry
   - Actual: 10,000 operations → Anomaly!

3. **Semantic Similarity** (AI/ML):
   - Compare request embedding with intent embedding
   - Flag requests with low similarity

4. **Behavioral Baseline**:
   - Learn normal behavior for agent
   - Detect deviations

### Example: Intent Violation Detection

```
Agent: customer-service-bot
Intent: "Answer questions about order status for customers who contact us"

Normal behavior:
  - 10-50 customer lookups per day
  - Each followed by 1-3 order queries
  - Followed by email or chat response

Anomalous behavior detected:
  - 10,000 customer lookups in 1 hour
  - No corresponding email/chat activity
  → Likely data exfiltration attempt
  → PoA suspended, Principal notified
```

## Summary

The Power of Attorney delegation model provides a comprehensive framework for agent authentication and authorization by:

1. **Clear Roles**: Principal, Agent, Authority, Gatekeeper
2. **Explicit Delegation**: Cryptographically signed PoA documents
3. **Scope Attenuation**: Each delegation narrows permissions
4. **Distributed Infrastructure**: Local PoA servers for performance
5. **Real-time Revocation**: Immediate invalidation when needed
6. **Intent Validation**: Semantic checking beyond mechanical authorization
7. **Audit Trail**: Complete accountability for all actions

This model is inspired by proven legal frameworks but adapted for the unique requirements of AI agents operating in distributed systems.
