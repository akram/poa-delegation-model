# Power of Attorney Delegation Model for AI Agents

## Overview

This repository contains a comprehensive design for an authentication and authorization delegation system for AI agents, inspired by the well-established legal framework of Power of Attorney (PoA) used in human society.

## The Problem

Current authentication and authorization workflows are designed for human interactions and are inadequate for AI agents. The agent authentication space is immature, with various incomplete solutions (OAuth for agents, zero-trust frameworks, JWT tokens, etc.) attempting to solve the problem in isolation without addressing the full delegation lifecycle.

## The Solution

We propose a **Power of Attorney Delegation Model** that:

- **Separates concerns**: Identity, delegation, scope, attenuation, and revocation are distinct, composable pieces
- **Establishes trust chains**: Similar to how legal PoA systems work through trusted authorities
- **Enables multi-hop delegation**: Agents can delegate to other agents with scope attenuation
- **Provides distributed infrastructure**: Local PoA servers with hierarchical validation, similar to DNS
- **Maintains dual identity**: Agents act under their own identity while operating within delegated scope
- **Supports real-time revocation**: Immediate PoA cancellation when needed

## Core Concepts

- **Principal**: The entity (human, service, or agent) that delegates authority
- **Agent**: The entity that receives delegated authority and acts on behalf of the Principal
- **Power of Attorney (PoA)**: A cryptographically signed document that defines the scope and limitations of delegation
- **Scope**: The specific permissions and boundaries within which an Agent can operate
- **PoA Authority**: A trusted service that issues, validates, and manages PoAs
- **Gatekeeper/Guardrail**: A component that validates PoAs and enforces scopes before allowing operations

## Documentation Structure

1. **[Conceptual Design](docs/01-conceptual-design.md)**: Core concepts, principles, and the human PoA analogy
2. **[Architecture Design](docs/02-architecture-design.md)**: Technical architecture, components, and infrastructure
3. **[Protocol Specification](docs/03-protocol-specification.md)**: Detailed protocol, token format, and APIs
4. **[Use Cases](docs/04-use-cases.md)**: Practical scenarios and examples
5. **[Comparison](docs/05-comparison.md)**: Analysis of existing solutions and how this model differs

## Key Features

### Distributed PoA Server Infrastructure

Like DNS, organizations deploy local PoA servers that:
- Validate PoAs against upstream authorities
- Cache validations with TTL
- Receive immediate revocation notifications
- Provide low-latency local validation for services

### Scope Attenuation

Each delegation in a chain can only **narrow** the scope, never widen it:
```
Principal (full access) 
  → Agent A (read/write to /data/*)
    → Agent B (read-only to /data/project1/*)
      → Agent C (read-only to /data/project1/public/*)
```

### Time-to-Live and Critical Operations

- PoAs have TTL (like DNS records)
- Services define policies for expired TTLs
- Critical operations can set `RequiredTTL: 0` to force real-time validation

### Intent Detection

Beyond mechanical scope checking, the system supports:
- Semantic validation of agent requests against stated intent
- AI-based intent comprehension for complex operations
- Anomaly detection for unauthorized behavior patterns

## Building Blocks

This model composes existing technologies:

- **Agent Identity**: SPIFFE/SPIRE or traditional X.509 PKI for cryptographic agent identity
- **Agent Authentication**: mTLS (mutual TLS) with certificate-based identity
- **Protocol**: AAuth (IETF draft) for mission-based authorization
- **Token Format**: Biscuit tokens for cryptographic attenuation, or JWT for simpler deployments
- **PoA Authorization**: Cryptographically signed tokens (Biscuit/JWT) issued by PoA Authority
- **Relationship Engine**: Zanzibar-style systems (SpiceDB, OpenFGA) for delegation graphs
- **PKI/CA**: Standard certificate infrastructure for trust chains
- **Cryptographic Primitives**: X.509 certificates, JWT, signature chains

## Inspiration

The Power of Attorney concept exists in legal systems worldwide:
- France: Private signature or notary office
- Germany: Notarized documents (Vollmacht) with registration in Central Register
- Other countries: Town hall, administrative agents, or lawyers

This "time and life proven" model provides:
- Clear roles and responsibilities
- Trusted authority chains
- Revocation mechanisms
- Scope limitations
- Fraud detection and accountability

## Goals

1. **Standardization**: Propose a comprehensive model for agent delegation that can become an industry standard
2. **Interoperability**: Enable different organizations and services to participate in a common delegation framework
3. **Security**: Provide cryptographic guarantees and real-time revocation
4. **Usability**: Make delegation as simple as creating a legal PoA
5. **Scalability**: Support distributed, high-performance validation

## Getting Involved

This is a proposal in development. We welcome:
- Feedback on the design
- Contributions to the specification
- Implementation experiences
- Security analysis
- Standards body collaboration (IETF, W3C, etc.)

## Status

🚧 **Active Development** - This is a design proposal being refined for community feedback and potential standardization.

## License

[To be determined]

## Authors

- Akram Ben Aissi
- Roland Huss
- Contributors welcome

## References

- [AAuth (Agent Authorization)](https://www.aauth.dev/)
- [Biscuit Tokens](https://doc.biscuitsec.org/)
- [Christian Posta's AAuth Analysis](https://blog.christianposta.com/exploring-aauth-agent-auth-identity-and-access-management-for-ai-agents/)
- [IETF Agent Identity Protocol](https://datatracker.ietf.org/)
- [Zanzibar: Google's Consistent, Global Authorization System](https://research.google/pubs/pub48190/)
