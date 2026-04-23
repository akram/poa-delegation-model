# Frequently Asked Questions (FAQ)

## General Questions

### What is the PoA Delegation Model?

The PoA (Power of Attorney) Delegation Model is a comprehensive framework for authenticating and authorizing AI agents, based on the legal concept of power of attorney. It provides:

- **Explicit delegation** of authority from principals to agents
- **Scope attenuation** to ensure delegations only narrow permissions
- **Cryptographic proof** of delegation via signed tokens
- **Real-time revocation** to cancel access immediately
- **Intent validation** to detect anomalous agent behavior
- **Complete audit trails** for accountability

### Why do we need a new model? Can't we just use OAuth?

OAuth 2.0 was designed for human users delegating to applications, not for autonomous agents. Key limitations:

- **No attenuation**: Can't narrow scope without re-issuing tokens
- **No sub-delegation**: Agents can't delegate to other agents
- **Coarse scopes**: Limited expressiveness for complex permissions
- **No intent**: No semantic validation of agent behavior

PoA builds on OAuth (can use OAuth for principal auth) but adds agent-specific features.

### How is this different from traditional IAM systems?

Traditional IAM (e.g., AWS IAM, Active Directory) provides:
- Static roles and permissions
- User-centric authentication
- Limited delegation support

PoA provides:
- Dynamic, attenuated delegation chains
- Agent-centric authorization
- Native sub-delegation with scope narrowing
- Intent validation
- Real-time revocation propagation

PoA can integrate with existing IAM for principal authentication.

### Is this a replacement for existing auth systems?

No, PoA is **complementary**. It composes existing technologies:

- **SPIFFE/SPIRE** for agent identity
- **OAuth 2.0** for principal authentication
- **Biscuit/JWT** for token format
- **Zanzibar** for relationship management
- **X.509 PKI** for trust chains

PoA provides the orchestration layer that ties these together for agent delegation.

## Technical Questions

### What token format should I use: Biscuit or JWT?

**Use Biscuit** if:
- You need offline attenuation (agents can sub-delegate without authority)
- You want expressive authorization logic (Datalog)
- You're building a new system

**Use JWT** if:
- You have existing JWT infrastructure
- You need maximum compatibility
- You can tolerate centralized re-issuance for sub-delegation

**Recommendation**: Biscuit for full PoA features.

### How do I handle revocation with caching?

PoA uses a multi-layer approach:

1. **Normal operations**: Cached validations (TTL: 60s - 1 hour)
2. **Revocation**: Real-time broadcast to all Local PoA Servers
3. **Critical operations**: `required_ttl: 0` forces real-time validation

**Example flow**:
```
Principal revokes PoA
  → PoA Authority broadcasts revocation
  → Local PoA Servers invalidate cache (<5 seconds)
  → Future validations return "revoked"
```

For critical operations (e.g., $10k+ transactions), always use `required_ttl: 0`.

### What happens if the PoA Authority goes down?

**Resilience strategies**:

1. **Local Caching**: Services can continue with cached validations (until TTL expires)
2. **Replicas**: Deploy PoA Authority replicas for failover
3. **Regional Authorities**: Distribute across regions
4. **Graceful Degradation**: Define policies for what happens when authority is unreachable

**Example policy**:
- Cached validations (TTL > 0): Allow
- Expired cache: Deny if high-risk, allow if low-risk (depending on service)
- Critical operations: Always deny if authority unreachable

### How does scope attenuation work?

**Rule**: Each delegation can only **narrow** scope, never widen.

**Example**:
```
Principal: read/write /api/**
  ↓ delegates to Agent A
Agent A: read /api/customers/**  (removed write, narrowed path)
  ↓ delegates to Agent B  
Agent B: read /api/customers/us/**  (narrowed path further)
  ✅ Valid attenuation

Agent B tries to delegate:
Agent C: write /api/customers/us/**
  ❌ Invalid: B doesn't have write permission
```

**Validation**: `child.scope ⊆ parent.scope` for all permissions, conditions, constraints.

### Can an agent delegate to multiple sub-agents?

Yes! An agent can create multiple sub-delegations, each with attenuated scope.

**Example**:
```
Agent A (workflow manager)
  ├─→ Agent B (data reader): read-only to /data/**
  ├─→ Agent C (report generator): write to /reports/**
  └─→ Agent D (email sender): send emails
```

Each sub-agent has independent scope, all narrower than Agent A's.

### How do I implement intent validation?

**Three levels**:

1. **Pattern Matching** (simple):
   - Define expected operation sequence
   - Compare actual vs expected
   - Alert on deviations

2. **Volume Analysis** (medium):
   - Track operation counts
   - Alert if exceeds baseline (e.g., 10x normal)

3. **Semantic Validation** (advanced):
   - Use LLM embeddings to compare stated intent with actual request
   - Alert if semantic similarity < threshold

**Start simple**: Pattern matching for known workflows, add ML later.

## Security Questions

### How do I prevent an agent from forging a PoA?

**Cryptographic signatures** prevent forgery:

1. PoA tokens are signed by PoA Authority's private key
2. Gatekeepers verify signature using authority's public key
3. Signature chain traces to trusted root CA
4. Agents cannot forge signatures without the private key

**Additional protections**:
- Private keys stored in HSM (Hardware Security Module)
- Certificate pinning for PoA Authority
- Regular key rotation

### What if an agent's private key is compromised?

**Immediate response**:
1. Revoke all PoAs issued to that agent
2. Revoke agent's identity certificate
3. Investigate scope of compromise (what did agent access?)
4. Issue new identity to agent (if legitimate)

**Prevention**:
- Store agent keys securely (secrets management, HSM)
- Rotate keys regularly
- Monitor for suspicious key usage
- Limit blast radius with narrow scopes

### Can an agent escalate privileges?

**No**, due to scope attenuation:

- Agent can only create PoAs with **narrower** scope
- Gatekeepers validate that child scope ⊆ parent scope
- Attempting to widen scope is rejected by PoA Authority

**Example attack**:
```
Agent A has: read /api/customers/**
Agent A tries to create PoA for Agent B: write /api/admin/**

PoA Authority validation:
  ❌ write NOT in Agent A's permissions
  ❌ /api/admin/** NOT subset of /api/customers/**
  → Rejected
```

### How do I audit agent actions?

**Comprehensive audit logging**:

1. **PoA Issuance**: Who issued PoA to whom, with what scope
2. **Validation**: Every PoA validation attempt (success/failure)
3. **Operations**: Every operation performed (with PoA ID, principal, agent)
4. **Revocations**: Who revoked what, when, and why
5. **Anomalies**: Intent violations, suspicious patterns

**Audit log structure**:
```json
{
  "timestamp": "2026-04-23T12:00:00Z",
  "event": "operation",
  "poa_id": "poa-550e8400-...",
  "principal": "alice@example.com",
  "agent": "agent-42@cs.example.com",
  "operation": "read",
  "resource": "/api/customers/12345",
  "result": "success",
  "delegation_chain": ["principal", "agent-a", "agent-b"],
  "trace_id": "trace-abc123"
}
```

**Retention**: Store audit logs immutably (append-only, S3, etc.) for compliance.

## Operational Questions

### How do I deploy this in Kubernetes?

**Components to deploy**:

1. **PoA Authority**: Deployment + Service (3 replicas for HA)
2. **Local PoA Server**: DaemonSet (one per node) or Deployment
3. **Database**: PostgreSQL/CockroachDB (StatefulSet or managed service)
4. **Cache**: Redis/Valkey (StatefulSet or managed service)
5. **Message Bus**: NATS/Kafka (StatefulSet or managed service)
6. **Gatekeeper**: Envoy external auth service or sidecar

See [Implementation Guide](docs/07-implementation-guide.md) for Kubernetes manifests.

### What's the performance impact of PoA validation?

**Latency**:
- **Cached validation**: ~1-10ms (p99)
- **Uncached validation**: ~50-100ms (p99)
- **Critical operation (no cache)**: ~100-200ms (p99)

**Throughput**:
- **Local PoA Server**: 10k+ req/sec per instance
- **PoA Authority**: 1k+ req/sec per instance (mostly for issuance, not validation)

**Optimization**:
- Deploy Local PoA Servers close to services
- Use high TTL for stable PoAs (e.g., 1 hour)
- Use low TTL for sensitive PoAs (e.g., 1 minute)
- Scale Local PoA Servers horizontally

**Comparison**:
- Traditional OAuth validation: ~50ms
- PoA with caching: ~5ms (faster!)
- PoA without caching: ~100ms (similar to OAuth)

### How do I handle multi-region deployments?

**Hierarchical architecture**:

```
Root PoA Authority (global)
  ├─→ Regional Authority (US)
  │   ├─→ Local PoA Server (us-east-1)
  │   └─→ Local PoA Server (us-west-2)
  └─→ Regional Authority (EU)
      ├─→ Local PoA Server (eu-west-1)
      └─→ Local PoA Server (eu-central-1)
```

**Benefits**:
- Low-latency local validation
- Regional failover
- Reduced cross-region traffic

**Revocation propagation**:
- Pub/Sub broadcasts to all regions simultaneously
- Local servers cache revocations
- Typical propagation: <5 seconds globally

### Can I use this with existing API gateways?

Yes! PoA integrates with:

- **Envoy**: External auth service via gRPC
- **Kong**: Custom plugin (Lua or Go)
- **Ambassador**: AuthService integration
- **AWS API Gateway**: Lambda authorizer
- **nginx**: auth_request module

**Example (Envoy)**:
```yaml
http_filters:
  - name: envoy.filters.http.ext_authz
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
      grpc_service:
        envoy_grpc:
          cluster_name: poa-gatekeeper
      failure_mode_allow: false
```

## Business Questions

### What's the ROI of implementing PoA?

**Benefits**:

1. **Reduced Security Incidents**: Intent validation catches anomalies early
   - Example: Prevents data exfiltration by compromised agents
   
2. **Compliance**: Complete audit trail for regulations (GDPR, SOC 2, etc.)
   - Example: "Who accessed customer PII and why?"
   
3. **Operational Efficiency**: Automated delegation vs manual credential management
   - Example: No need to manually create service accounts for each agent
   
4. **Reduced Blast Radius**: Scope attenuation limits damage from compromised agents
   - Example: Agent with read-only access can't delete data

**Costs**:
- Implementation: 3-4 months (full-time team)
- Infrastructure: Modest (database, cache, compute for PoA services)
- Operational: Minimal (automated, self-service delegation)

**Break-even**: Typically 6-12 months for medium-large organizations deploying AI agents.

### How does this help with AI agent governance?

PoA provides **comprehensive governance**:

1. **Explicit Authority**: Every agent's permissions are documented
2. **Accountability**: Full audit trail of who did what
3. **Scope Control**: Prevent agents from exceeding intended authority
4. **Intent Validation**: Ensure agents behave as intended
5. **Revocation**: Immediately stop misbehaving agents
6. **Delegation Tracking**: Understand complex agent-to-agent relationships

**Use case**: Financial institution deploying AI agents for loan processing
- Requirement: Agents must only access specific customer data
- Solution: PoA with scope = "customer_segment: retail, max_amount: $50k"
- Governance: Intent validation ensures agent doesn't exfiltrate data
- Audit: Complete trail for regulatory compliance

### Is this suitable for startups or only enterprises?

**Both!**

**Startups**:
- Start with **minimal PoA** (JWT tokens, basic scope enforcement)
- Add features as you scale (intent validation, multi-region)
- Open-source implementations available (low cost)

**Enterprises**:
- Full PoA implementation with all features
- Multi-region, high availability
- Advanced intent validation and anomaly detection
- Integration with existing IAM/security infrastructure

**Recommendation**: Start simple, add complexity as needed.

### Can I contribute to this specification?

**Yes!** This is an open proposal. We welcome:

- Feedback on the design
- Security analysis
- Implementation experiences
- Use case examples
- Reference implementations
- Integration patterns

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get involved.

## Migration Questions

### How do I migrate from OAuth 2.0?

**Gradual migration**:

1. **Phase 1**: Keep OAuth for principal authentication
   - Use OAuth access tokens to authenticate principals
   - Add PoA layer for new agents only

2. **Phase 2**: Issue PoAs for existing agents
   - Map OAuth scopes to PoA scopes
   - Agents present both OAuth token and PoA initially

3. **Phase 3**: Enforce PoA validation
   - Gradually require PoA for all agent operations
   - Phase out direct OAuth token usage by agents

**Example**:
```
Before: Agent uses OAuth token directly
After: Agent gets PoA (using principal's OAuth token), then uses PoA
```

### How do I migrate from service accounts?

**Migration path**:

1. **Inventory**: List all service accounts and their permissions
2. **Map to PoA**: Convert permissions to PoA scopes
3. **Issue PoAs**: Create PoA for each service account
4. **Update Services**: Modify services to use PoA tokens
5. **Validate**: Test PoA validation works correctly
6. **Decommission**: Remove service account credentials

**Example**:
```
Service Account: "data-processor"
  IAM Role: "DataProcessor" with permissions [S3:Read, DynamoDB:Write]

PoA:
  Agent: "data-processor"
  Scope: {
    permissions: [
      {resource: "s3://data-bucket/**", operations: ["read"]},
      {resource: "dynamodb://processed-table", operations: ["write"]}
    ]
  }
```

## Implementation Questions

### What programming languages are supported?

PoA is **language-agnostic** (uses standard protocols: HTTP, gRPC).

**Reference implementations**:
- Go (recommended for production)
- Python (examples, proof-of-concept)
- Java (planned)
- Rust (planned)

**SDKs needed**:
- PoA client library (issue, validate, revoke)
- Gatekeeper integration
- Token handling (Biscuit or JWT)

### Do I need to use Biscuit tokens?

**No**, you can use **JWT** if:
- You have existing JWT infrastructure
- You can tolerate centralized re-issuance for sub-delegation
- You don't need offline attenuation

**Biscuit is recommended** for full features, but JWT is a valid choice for simpler use cases.

### Can I use this without SPIFFE/SPIRE?

**Yes!** SPIFFE/SPIRE is optional for agent identity. Alternatives:

- **X.509 certificates**: Traditional PKI
- **OAuth client credentials**: For agent authentication
- **API keys**: For simple cases (less secure)
- **mTLS**: Mutual TLS with certificates

**Recommendation**: Use SPIFFE for cloud-native environments, X.509 for traditional infrastructure.

---

**Have more questions?**

Open a GitHub Issue or Discussion, and we'll add answers here!
