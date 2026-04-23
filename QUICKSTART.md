# Quick Start: PoA Delegation in 5 Minutes

This is a quick introduction to the Power of Attorney (PoA) Delegation Model for AI agents.

## The Problem

**Current State**: AI agents need permissions to act on behalf of users or services, but existing auth systems were designed for humans:

- ❌ OAuth: Can't narrow permissions without re-issuing tokens
- ❌ Service Accounts: Static permissions, can't delegate
- ❌ Traditional IAM: No sub-delegation, no intent validation

**Result**: Security risks, complex permission management, and no accountability for agent chains.

## The Solution: PoA Delegation

**Inspired by legal Power of Attorney**, where one person delegates authority to another with clear scope and limitations.

### Core Idea

```
Principal (Alice) → Issues PoA → Agent (AI Assistant)

PoA Document says:
- Agent can: Read customer data, Update orders < $500
- Agent cannot: Delete data, Access admin APIs
- Intent: "Handle customer service inquiries"
- Valid until: 30 days from now
```

## Key Concepts (3 minutes)

### 1. **Principal**: Who delegates authority
- Human user
- Service/system  
- Parent agent (for sub-delegation)

### 2. **Agent**: Who receives delegated authority
- AI agent
- Service
- Subprocess

### 3. **PoA (Power of Attorney)**: Cryptographic token that proves delegation
- **Contains**: Scope (permissions), constraints, expiration, intent
- **Signed by**: PoA Authority (certificate authority for delegation)
- **Format**: Biscuit token (recommended) or JWT

### 4. **Scope**: What the agent can do
```json
{
  "permissions": [
    {"resource": "/api/customers/*", "operations": ["read"]},
    {"resource": "/api/orders/*", "operations": ["update"], 
     "conditions": [{"field": "amount", "op": "<", "value": 500}]}
  ],
  "constraints": {
    "max_operations_per_hour": 100
  }
}
```

### 5. **Scope Attenuation**: Each delegation **narrows** permissions

```
Principal: read/write to /api/**
  ↓ Issues PoA
Agent A: read to /api/customers/**  (narrower!)
  ↓ Sub-delegates
Agent B: read to /api/customers/us/**  (even narrower!)
```

**Rule**: Child scope ⊆ Parent scope (always!)

### 6. **Intent Validation**: Ensure agent behaves as intended

**Traditional auth**: "Does agent have permission?" → Yes/No

**PoA intent validation**: "Does agent's *actual behavior* match *stated intent*?"

**Example**:
```
Stated intent: "Respond to customer inquiry"
Expected: Lookup 1 customer, fetch orders, send email
Actual: Fetching 10,000 customers
→ Anomaly detected! Deny + Alert
```

## How It Works (2 minutes)

### Step 1: Principal Requests PoA

```http
POST /api/v1/poa/issue
{
  "agent_id": "customer-service-bot",
  "scope": {
    "permissions": [...],
    "constraints": {...}
  },
  "duration": "30d",
  "intent": {
    "description": "Handle customer service inquiries"
  }
}

→ Response: PoA token (eyJ...)
```

### Step 2: Principal Gives PoA to Agent

```
Principal → Secure channel → Agent
  (Agent stores PoA securely)
```

### Step 3: Agent Uses PoA in Requests

```http
GET /api/customers/12345
Authorization: PoA eyJ...

→ Gatekeeper validates:
  1. ✅ Signature valid (signed by trusted authority)
  2. ✅ Not expired
  3. ✅ Not revoked
  4. ✅ Operation in scope
  5. ✅ Conditions met
  6. ✅ Intent matches

→ Request allowed
```

### Step 4: Revocation (if needed)

```http
POST /api/v1/poa/revoke
{
  "poa_id": "poa-550e8400-...",
  "reason": "Agent misbehavior"
}

→ Propagates to all validators in <5 seconds
→ Agent can no longer use PoA
```

## Architecture at a Glance

```
┌─────────────────────────────────────┐
│ PoA Authority                       │  Issues, validates, revokes PoAs
│ (like Certificate Authority)        │
└───────────┬─────────────────────────┘
            │
            ↓
┌─────────────────────────────────────┐
│ Local PoA Servers (distributed)     │  Cache validations (like DNS)
│ us-east-1, us-west-2, eu-west-1...  │  
└───────────┬─────────────────────────┘
            │
            ↓
┌─────────────────────────────────────┐
│ Gatekeepers (at service boundaries) │  Enforce PoA validation
│ API Gateway, Service Mesh, etc.     │  
└───────────┬─────────────────────────┘
            │
            ↓
┌─────────────────────────────────────┐
│ Services (your APIs)                │  Receive validated requests
└─────────────────────────────────────┘
```

**Key Features**:
- **Distributed**: Local servers for low-latency validation
- **Cached**: >95% cache hit rate, <10ms validation
- **Real-time Revocation**: Broadcasts to all validators
- **Scalable**: Handles millions of validations/day

## Real-World Example

**Scenario**: E-commerce company with AI customer service agent

**Setup**:
1. **Company** creates PoA for **CS Agent**:
   ```
   Scope: Read customer data, update orders < $100
   Intent: "Respond to order status inquiries"
   Duration: 90 days
   ```

2. **CS Agent** receives PoA token

3. **Customer asks**: "Where is my order?"

4. **CS Agent** (using PoA):
   - Lookup customer (within scope ✅)
   - Fetch order (within scope ✅)
   - Respond with tracking info

5. **Gatekeeper validates** each request:
   - PoA valid ✅
   - Operations in scope ✅
   - Intent matches (lookup → fetch → respond) ✅

6. **If agent misbehaves** (e.g., tries to fetch ALL customers):
   - Intent validator detects anomaly
   - Request denied
   - PoA revoked
   - Security team alerted

## Benefits

✅ **Security**: Cryptographic proof, scope attenuation, intent validation  
✅ **Auditability**: Complete trail of who did what  
✅ **Flexibility**: Dynamic delegation, multi-hop chains  
✅ **Scalability**: Distributed validation, high performance  
✅ **Compliance**: Meet GDPR, SOC 2, HIPAA requirements  
✅ **Control**: Real-time revocation, fine-grained permissions  

## Next Steps

**5-Minute Version**: You just read it! ✅

**30-Minute Deep Dive**: Read [Conceptual Design](docs/01-conceptual-design.md)

**Full Understanding**: Read all documentation:
1. [Conceptual Design](docs/01-conceptual-design.md) - Core concepts
2. [Architecture Design](docs/02-architecture-design.md) - Technical architecture
3. [Protocol Specification](docs/03-protocol-specification.md) - API details
4. [Use Cases](docs/04-use-cases.md) - Real-world examples
5. [Comparison](docs/05-comparison.md) - vs OAuth, IAM, etc.
6. [Diagrams](docs/06-diagrams.md) - Visual reference
7. [Implementation Guide](docs/07-implementation-guide.md) - Build it yourself

**Want to Contribute?**: See [CONTRIBUTING.md](CONTRIBUTING.md)

**Have Questions?**: See [FAQ.md](FAQ.md)

---

## One-Sentence Summary

> **PoA Delegation** is a comprehensive framework for AI agent authorization that provides cryptographically-signed delegation with scope attenuation, real-time revocation, and intent validation—inspired by legal Power of Attorney.

**Get Started**: Read the [full documentation](docs/) or jump to [Implementation Guide](docs/07-implementation-guide.md)!
