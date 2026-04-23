# Glossary

This glossary defines key terms used in the PoA Delegation Model.

## Core Concepts

### Agent
An autonomous entity (AI model, software service, or subprocess) that performs actions on behalf of a Principal. The agent receives delegated authority through a PoA and acts within the defined scope.

**Example**: An AI customer service bot that handles inquiries on behalf of a company.

### Agent Identity
A cryptographically verifiable identifier for an agent, typically in the form of a certificate, public key, or SPIFFE ID.

### Attenuation
The process of narrowing permissions when delegating authority. Each delegation in a chain must have equal or more restrictive scope than its parent.

**Example**: Principal allows "read/write to /api/**" → Agent A gets "read to /api/customers/**" (attenuated).

### Authority Block
In Biscuit tokens, the first block signed by the PoA Authority that establishes the initial permissions and constraints.

## D

### Delegation
The act of granting authority to an agent to perform actions on behalf of a principal. Can be direct (principal → agent) or sub-delegated (agent → sub-agent).

### Delegation Chain
A series of delegations where Agent A receives authority from Principal, then delegates (with attenuation) to Agent B, which may delegate to Agent C, etc.

**Visualization**: Principal → Agent A → Agent B → Agent C

### Delegation Depth
The number of delegation hops in a chain. Often limited to prevent excessively long chains (e.g., max depth = 3).

## G

### Gatekeeper
A component that validates PoAs and enforces scopes before allowing agents to access services. Deployed at API gateways, service meshes, or database proxies.

**Also known as**: Guardrail, Policy Enforcement Point (PEP)

### Guardrail
See Gatekeeper.

## I

### Intent
A declaration of what an agent plans to do with its delegated authority. Used for semantic validation beyond mechanical permission checking.

**Example**: "Respond to customer inquiries about order status" (intent) vs "Read all customer records" (actual operation that violates intent).

### Intent Validation
The process of checking whether an agent's actual behavior matches its stated intent. Can use pattern matching, volume analysis, or AI-based semantic similarity.

## L

### Local PoA Server
A distributed service deployed within a region/cluster that caches PoA validations for low-latency access. Similar to DNS resolvers.

**Function**: Query upstream authority when cache misses, receive revocation notifications, serve gatekeepers.

## P

### Permission
A specific operation allowed on a resource, defined within a scope.

**Structure**: `{resource: "/api/customers/*", operations: ["read", "update"], conditions: [...]}`

### PoA (Power of Attorney)
A cryptographically signed token that encodes the delegation relationship between a Principal and an Agent, including scope, constraints, and validity period.

**Format**: Biscuit token (recommended) or JWT

### PoA Authority
A trusted service that issues, validates, and manages PoAs. Acts as the certificate authority for delegation.

**Hierarchy**: Root CA → Org Authority → Regional Authority

### PoA ID
A unique identifier (typically UUID) for each PoA token, used for tracking, validation, and revocation.

### PoA Registry
A database maintained by the PoA Authority that stores all issued PoAs with their metadata, status, and audit trail.

### PoA Token
The cryptographic token (Biscuit or JWT) that carries the PoA. Agents present this token when making requests.

### Principal
The entity (human, service, or agent) that delegates authority to an agent. The principal is the source of authority in a delegation chain.

**Types**: Human user, service/system, parent agent (for sub-delegation)

## R

### Required TTL
A parameter that specifies how fresh a PoA validation must be. Setting to 0 forces real-time validation, bypassing cache.

**Use case**: Critical operations like large financial transactions require `required_ttl: 0`.

### Revocation
The act of canceling a PoA before its expiration time. Can be initiated by the principal or PoA authority.

**Types**: 
- **Immediate**: Propagated in real-time to all validators
- **Cascade**: Also revokes child PoAs in the delegation chain

### Revocation ID
An identifier used to revoke a PoA. Typically the same as PoA ID.

### Revocation List
A list of revoked PoA IDs maintained by the PoA Authority and cached by Local PoA Servers.

## S

### Scope
The set of permissions, resources, operations, conditions, and constraints that define what an agent can do.

**Components**:
- **Permissions**: What resources and operations are allowed
- **Conditions**: When operations are allowed (e.g., `amount < 500`)
- **Constraints**: Limits on usage (e.g., rate limits, time windows)

### Scope Attenuation
The principle that each delegation must narrow (or keep equal) the scope of its parent. An agent cannot grant more permissions than it has.

**Rule**: `child_scope ⊆ parent_scope`

### Scope Enforcement
The process of checking whether a requested operation falls within the allowed scope of a PoA.

### Semantic Validation
Using AI/ML to check if an agent's request semantically matches its stated intent, beyond mechanical permission checking.

### Sub-Delegation
When an agent (that has received a PoA) creates a new PoA for another agent, with attenuated scope.

**Example**: Agent A delegates to Agent B → Agent B sub-delegates to Agent C (with narrower scope).

## T

### Time-to-Live (TTL)
The duration for which a PoA remains valid (in the token itself) or a cached validation remains fresh (in Local PoA Server cache).

**PoA TTL**: Time until PoA expires (e.g., 30 days)  
**Cache TTL**: Time until cached validation must be refreshed (e.g., 60 seconds)

### Token Format
The encoding and structure of a PoA token. Two primary options:

- **Biscuit**: Datalog-based token with built-in attenuation
- **JWT**: JSON Web Token with custom claims

### Trust Chain
The chain of certificate signatures from a PoA token up to the root certificate authority, proving authenticity.

**Verification**: PoA → Regional Cert → Org Cert → Root CA

## V

### Validation
The process of checking if a PoA is valid (not revoked, not expired, signed by trusted authority).

**Layers**:
1. **Cryptographic**: Verify signature
2. **Status**: Check not revoked
3. **Temporal**: Check not expired
4. **Scope**: Check operation is allowed
5. **Intent**: Check behavior matches intent

### Validation Endpoint
The API endpoint where gatekeepers or services can validate a PoA.

**Example**: `GET /api/v1/poa/validate/{poa_id}`

## W

### Workload Identity
A cryptographically verifiable identity for a service or agent, often provided by systems like SPIFFE/SPIRE.

## Technical Terms

### Biscuit Token
A cryptographic token format designed for authorization with built-in attenuation. Uses Datalog for expressing permissions and constraints.

**Website**: https://doc.biscuitsec.org/

### Datalog
A declarative logic programming language used in Biscuit tokens to express authorization rules.

**Example**:
```datalog
right(#authority, "read", "/api/customers/*");
check if operation($op), $op != "delete";
```

### HMAC
Hash-based Message Authentication Code. Used in systems like Macaroons for token validation.

### Macaroons
A token format with embedded caveats for delegation. Inspired Biscuit and PoA attenuation concepts.

### mTLS (Mutual TLS)
A security protocol where both client and server authenticate each other using certificates. Used for service-to-service authentication.

### OCSP (Online Certificate Status Protocol)
A protocol for checking if a certificate has been revoked. Used for real-time certificate validation.

### SPIFFE (Secure Production Identity Framework For Everyone)
A standard for workload identity in distributed systems.

### SPIRE
An implementation of SPIFFE that provides workload identities.

### X.509
A standard for public key certificates used in PKI systems.

### Zanzibar
Google's authorization system based on relationship tuples. Open-source implementations: SpiceDB, OpenFGA.

## Acronyms

- **AAuth**: Agent Authorization (IETF draft)
- **CA**: Certificate Authority
- **CRL**: Certificate Revocation List
- **HSM**: Hardware Security Module
- **IAM**: Identity and Access Management
- **JWT**: JSON Web Token
- **OCSP**: Online Certificate Status Protocol
- **PEP**: Policy Enforcement Point (Gatekeeper)
- **PKI**: Public Key Infrastructure
- **PoA**: Power of Attorney
- **SPIFFE**: Secure Production Identity Framework For Everyone
- **SPIRE**: SPIFFE Runtime Environment
- **TTL**: Time-to-Live

## Legal Terms (from Human PoA)

### Power of Attorney (Legal)
A legal document giving one person (the agent/attorney-in-fact) the authority to act on behalf of another (the principal).

### General Power of Attorney
Broad authority to act on behalf of the principal in many matters.

### Specific Power of Attorney
Limited authority for specific actions (e.g., selling a property).

### Durable Power of Attorney
Remains in effect even if the principal becomes incapacitated.

### Springing Power of Attorney
Becomes effective only when certain conditions are met (e.g., principal is incapacitated).

### Notary Public
An official authorized to witness the signing of legal documents, providing attestation.

**Digital Equivalent**: PoA Authority

### Revocation
The principal's cancellation of a power of attorney.

### Attorney-in-Fact
The person granted authority (in digital PoA: the Agent).

### Principal
The person granting authority (in digital PoA: the Principal).

---

For more detailed explanations, see the [Conceptual Design](docs/01-conceptual-design.md) document.
