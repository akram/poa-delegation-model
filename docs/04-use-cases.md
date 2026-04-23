# Use Cases: PoA Delegation in Practice

## Table of Contents

1. [Personal AI Assistant](#personal-ai-assistant)
2. [Customer Service Automation](#customer-service-automation)
3. [Enterprise Workflow Automation](#enterprise-workflow-automation)
4. [Multi-Agent System](#multi-agent-system)
5. [Third-Party Service Integration](#third-party-service-integration)
6. [Emergency Access and Breakglass](#emergency-access-and-breakglass)
7. [Agent Marketplace](#agent-marketplace)
8. [Cross-Organization Delegation](#cross-organization-delegation)

## Personal AI Assistant

### Scenario

Alice wants her personal AI assistant to manage her email, calendar, and tasks while she's on vacation.

### Requirements

- Assistant can read all emails
- Assistant can respond to emails about specific topics (not all)
- Assistant can create/modify calendar events (but not delete)
- Assistant can mark tasks complete (but not delete)
- Limited to business hours (9am-5pm)
- Max 100 operations per day
- Expires after 2 weeks (vacation duration)

### Implementation

**1. Alice requests PoA**

```http
POST /api/v1/poa/issue
Authorization: Bearer alice_token

{
  "agent_id": "personal-assistant-alice@example.com",
  "scope": {
    "permissions": [
      {
        "resource": "/api/email/*",
        "operations": ["read", "send"],
        "conditions": [
          {
            "field": "subject",
            "operator": "contains",
            "value": ["work", "project", "meeting"]
          }
        ]
      },
      {
        "resource": "/api/calendar/events/*",
        "operations": ["create", "update"],
        "conditions": []
      },
      {
        "resource": "/api/tasks/*",
        "operations": ["read", "update"],
        "conditions": [
          {
            "field": "status",
            "operator": "==",
            "value": "complete"
          }
        ]
      }
    ],
    "constraints": {
      "allowed_time_range": "09:00-17:00 America/New_York",
      "max_operations_per_day": 100
    }
  },
  "duration": "14d",
  "intent": {
    "description": "Manage email and calendar while principal is on vacation",
    "expected_operations": ["read_email", "send_email", "create_event", "update_task"],
    "expected_volume": {
      "invocations_per_day": "5-20",
      "operations_per_invocation": "2-5"
    }
  }
}
```

**2. Assistant uses PoA**

```http
GET /api/email
Authorization: PoA eyJ...

Response 200 OK:
{
  "emails": [...]
}

---

POST /api/email/send
Authorization: PoA eyJ...
{
  "to": "colleague@example.com",
  "subject": "Re: Project update",
  "body": "Alice is on vacation. She will respond when she returns on May 15."
}

Response 200 OK
```

**3. Out-of-scope attempt blocked**

```http
DELETE /api/calendar/events/important-meeting
Authorization: PoA eyJ...

Response 403 Forbidden:
{
  "error": "insufficient_scope",
  "error_description": "Operation 'delete' not allowed by PoA",
  "allowed_operations": ["create", "update"]
}
```

**4. After-hours attempt blocked**

```http
POST /api/email/send
Authorization: PoA eyJ...
Time: 2026-04-23T22:00:00Z (10pm)

Response 403 Forbidden:
{
  "error": "condition_not_met",
  "error_description": "Current time 22:00 is outside allowed range 09:00-17:00"
}
```

**5. Alice returns early and revokes**

```http
POST /api/v1/poa/revoke
Authorization: Bearer alice_token
{
  "poa_id": "poa-550e8400-...",
  "reason": "Vacation ended early"
}

Response 200 OK
```

## Customer Service Automation

### Scenario

E-commerce company deploys AI agents to handle customer inquiries about order status, returns, and refunds.

### Requirements

- Agent can read customer data (orders, shipping info)
- Agent can process refunds up to $100 automatically
- Refunds > $100 require human approval
- Agent can update order status
- Agent cannot access payment methods
- Intent validation: Ensure agent only accesses data relevant to inquiry

### Implementation

**1. Company creates PoA for customer service agent**

```json
{
  "agent_id": "cs-agent-1@ecommerce.example.com",
  "scope": {
    "permissions": [
      {
        "resource": "/api/customers/{customer_id}",
        "operations": ["read"],
        "conditions": []
      },
      {
        "resource": "/api/orders/{order_id}",
        "operations": ["read", "update"],
        "conditions": []
      },
      {
        "resource": "/api/refunds",
        "operations": ["create"],
        "conditions": [
          {"field": "amount", "operator": "<=", "value": 100}
        ]
      }
    ],
    "constraints": {
      "max_operations_per_minute": 50,
      "max_refund_amount": 100,
      "max_total_refunds_per_day": 5000
    }
  },
  "intent": {
    "description": "Handle customer inquiries about orders, shipping, and process small refunds",
    "expected_pattern": {
      "type": "conditional",
      "patterns": [
        ["lookup_customer", "fetch_order", "respond"],
        ["lookup_customer", "fetch_order", "create_refund", "respond"]
      ]
    },
    "expected_volume": {
      "operations_per_invocation": "2-5"
    },
    "anomaly_threshold": {
      "max_operations_per_invocation": 10,
      "max_customers_per_invocation": 1
    }
  }
}
```

**2. Normal customer inquiry**

```
Customer: "Where is my order #12345?"

Agent internal flow:
  1. GET /api/customers?email={customer_email}  → customer_id
  2. GET /api/orders/12345  → order details
  3. GET /api/shipments?order_id=12345  → tracking info
  4. Respond to customer with tracking info

Gatekeeper validation:
  ✅ All operations within scope
  ✅ Pattern matches expected: lookup → fetch → respond
  ✅ Volume normal: 3 operations
  ✅ Intent matches: answering order status inquiry
```

**3. Refund request (within limit)**

```
Customer: "I want a refund for order #12345 ($75)"

Agent:
  POST /api/refunds
  Authorization: PoA eyJ...
  {
    "order_id": "12345",
    "amount": 75,
    "reason": "Customer request"
  }

Gatekeeper:
  ✅ Amount ($75) <= max ($100)
  ✅ Operation allowed: create_refund
  → Allow

Response 200 OK:
{
  "refund_id": "ref-789",
  "status": "processed"
}
```

**4. Refund request (exceeds limit)**

```
Customer: "I want a refund for order #12345 ($150)"

Agent:
  POST /api/refunds
  {
    "amount": 150
  }

Gatekeeper:
  ❌ Amount ($150) > max ($100)
  → Deny

Response 403 Forbidden:
{
  "error": "condition_not_met",
  "error_description": "Refund amount $150 exceeds maximum $100",
  "suggested_action": "Escalate to human agent"
}

Agent → Escalation:
  Creates ticket for human review
```

**5. Anomaly detected: Data exfiltration attempt**

```
Malicious/compromised agent attempts:
  GET /api/customers?limit=10000

Intent Validator:
  Expected: Lookup 1 customer per inquiry
  Actual: Attempting to fetch 10,000 customers
  Anomaly: Excessive data access
  
Gatekeeper:
  ❌ Anomaly detected
  → Deny + Alert + Suspend PoA

Response 403 Forbidden:
{
  "error": "intent_violation",
  "error_description": "Request does not match stated intent",
  "details": {
    "anomaly": "excessive_data_access",
    "expected": "1 customer per inquiry",
    "actual": "10000 customers requested"
  }
}

System:
  → Immediately revoke PoA
  → Alert security team
  → Log incident
```

## Enterprise Workflow Automation

### Scenario

Finance department uses an agent to automate invoice processing: fetch invoices, validate, create payment records.

### Requirements

- Agent A (Invoice Processor) can read invoices and create payment records
- Agent A delegates to Agent B (Validator) to validate invoice data
- Agent B can only read invoices (narrower scope)
- All operations audited for compliance

### Implementation

**1. Finance Manager creates PoA for Invoice Processor**

```json
{
  "principal_id": "finance-manager@corp.example.com",
  "agent_id": "invoice-processor@corp.example.com",
  "scope": {
    "permissions": [
      {
        "resource": "/api/invoices/*",
        "operations": ["read", "update"]
      },
      {
        "resource": "/api/payments",
        "operations": ["create"],
        "conditions": [
          {"field": "amount", "operator": "<=", "value": 10000}
        ]
      }
    ],
    "constraints": {
      "max_payment_amount": 10000,
      "max_total_payments_per_day": 100000,
      "require_dual_approval_above": 5000
    }
  }
}
```

**2. Invoice Processor delegates to Validator**

```http
POST /api/v1/poa/issue
Authorization: PoA {invoice-processor-poa}

{
  "agent_id": "invoice-validator@corp.example.com",
  "parent_poa_id": "poa-invoice-processor",
  "scope": {
    "permissions": [
      {
        "resource": "/api/invoices/*",
        "operations": ["read"]  // narrower: no update, no payment creation
      }
    ]
  }
}

Response:
{
  "poa_id": "poa-validator",
  "token": "eyJ...",
  "chain": {
    "depth": 1,
    "parent_poa_id": "poa-invoice-processor"
  }
}
```

**3. Workflow execution**

```
Invoice arrives:

Invoice Processor:
  1. GET /api/invoices/inv-123  [using own PoA]
  
  2. Calls Validator agent:
     Validator:
       GET /api/invoices/inv-123  [using delegated PoA]
       → Validates: vendor exists, amount correct, terms match PO
       → Returns: validation result
  
  3. If valid:
     POST /api/payments  [using own PoA]
     {
       "invoice_id": "inv-123",
       "amount": 5000,
       "vendor_id": "vendor-456"
     }
  
Gatekeeper validates:
  ✅ Invoice Processor PoA allows payment creation
  ✅ Amount ($5,000) <= max ($10,000)
  ✅ Daily total not exceeded
  ✅ Validator PoA (sub-delegation) is valid
  ✅ Validator only read invoices (within attenuated scope)
```

**4. Validator attempts unauthorized operation**

```
Validator (malicious or buggy):
  POST /api/payments
  Authorization: PoA {validator-poa}
  {
    "amount": 1000
  }

Gatekeeper:
  ❌ Validator PoA scope = read-only invoices
  ❌ create payment NOT in scope
  → Deny

Response 403 Forbidden:
{
  "error": "insufficient_scope",
  "poa_id": "poa-validator",
  "allowed_operations": ["read"],
  "attempted_operation": "create"
}
```

**5. Audit trail**

```
Audit Log Entry:
{
  "timestamp": "2026-04-23T10:00:00Z",
  "event": "payment_created",
  "payment_id": "pay-789",
  "amount": 5000,
  "principal": "finance-manager@corp.example.com",
  "agent_chain": [
    {
      "agent": "invoice-processor@corp.example.com",
      "poa_id": "poa-invoice-processor",
      "action": "created_payment"
    },
    {
      "agent": "invoice-validator@corp.example.com",
      "poa_id": "poa-validator",
      "action": "validated_invoice"
    }
  ],
  "compliance": {
    "dual_approval": false,  // not required for $5k
    "poa_validated": true,
    "scope_enforced": true
  }
}
```

## Multi-Agent System

### Scenario

Research team deploys a multi-agent system where agents collaborate: Data Collector → Data Cleaner → Data Analyzer → Report Generator.

Each agent gets progressively narrower scope.

### Implementation

**1. Principal (Researcher) creates PoA for Data Collector**

```json
{
  "principal_id": "researcher@university.edu",
  "agent_id": "data-collector@research.university.edu",
  "scope": {
    "permissions": [
      {"resource": "/api/datasets/**", "operations": ["read", "write"]},
      {"resource": "/api/analysis/**", "operations": ["read", "write"]},
      {"resource": "/api/reports/**", "operations": ["read", "write"]}
    ],
    "constraints": {
      "max_delegation_depth": 4
    }
  }
}
```

**2. Data Collector delegates to Data Cleaner**

```json
{
  "parent_poa_id": "poa-collector",
  "agent_id": "data-cleaner@research.university.edu",
  "scope": {
    "permissions": [
      {"resource": "/api/datasets/**", "operations": ["read", "write"]},
      {"resource": "/api/analysis/**", "operations": ["read"]}  // removed write
    ]
  }
}
```

**3. Data Cleaner delegates to Data Analyzer**

```json
{
  "parent_poa_id": "poa-cleaner",
  "agent_id": "data-analyzer@research.university.edu",
  "scope": {
    "permissions": [
      {"resource": "/api/datasets/**", "operations": ["read"]},  // removed write
      {"resource": "/api/analysis/**", "operations": ["read", "write"]}
    ]
  }
}
```

**4. Data Analyzer delegates to Report Generator**

```json
{
  "parent_poa_id": "poa-analyzer",
  "agent_id": "report-generator@research.university.edu",
  "scope": {
    "permissions": [
      {"resource": "/api/analysis/**", "operations": ["read"]},  // removed write
      {"resource": "/api/reports/**", "operations": ["write"]}
    ]
  }
}
```

**5. Delegation chain visualization**

```
Researcher (Principal)
  Scope: Full access to /api/datasets, /api/analysis, /api/reports

  ↓ Depth 0

Data Collector
  Scope: Read/write datasets, analysis, reports
  Actions: Collects raw data

  ↓ Depth 1

Data Cleaner
  Scope: Read/write datasets, read analysis (lost: write reports)
  Actions: Cleans and normalizes data

  ↓ Depth 2

Data Analyzer
  Scope: Read datasets, read/write analysis (lost: write datasets)
  Actions: Performs statistical analysis

  ↓ Depth 3

Report Generator
  Scope: Read analysis, write reports (lost: read/write datasets, write analysis)
  Actions: Generates final reports
```

**6. Scope attenuation validation**

```
Validator checks at each delegation:

Collector → Cleaner:
  ✅ Cleaner.scope ⊆ Collector.scope
  ✅ Removed: write to /api/reports

Cleaner → Analyzer:
  ✅ Analyzer.scope ⊆ Cleaner.scope
  ✅ Removed: write to /api/datasets

Analyzer → Generator:
  ✅ Generator.scope ⊆ Analyzer.scope
  ✅ Removed: read/write to /api/datasets, write to /api/analysis
  ✅ Depth 3 < max_delegation_depth (4)
```

**7. Report Generator attempts unauthorized access**

```
Report Generator:
  GET /api/datasets/raw/experiment-1
  Authorization: PoA {generator-poa}

Gatekeeper:
  ❌ /api/datasets/* NOT in Generator PoA scope
  ❌ Generator scope = read /api/analysis/*, write /api/reports/*
  → Deny

Response 403 Forbidden
```

## Third-Party Service Integration

### Scenario

User wants to connect their AI assistant to third-party service (e.g., Slack) without giving full account access.

### Requirements

- Assistant can send messages to specific Slack channels
- Assistant can read messages from those channels (not all channels)
- Assistant cannot modify settings, invite users, or delete channels
- Time-limited (30 days)
- Can be revoked at any time

### Implementation

**1. OAuth + PoA hybrid**

```
User authorizes Slack OAuth app:
  → Receives OAuth access token with full user permissions

User creates PoA for AI Assistant with narrowed scope:
  POST /api/v1/poa/issue
  {
    "agent_id": "ai-assistant@example.com",
    "scope": {
      "permissions": [
        {
          "resource": "slack://channels/C12345/*",
          "operations": ["read", "post"]
        },
        {
          "resource": "slack://channels/C67890/*",
          "operations": ["read", "post"]
        }
      ],
      "constraints": {
        "service": "slack",
        "workspace": "example-team.slack.com"
      }
    },
    "duration": "30d",
    "metadata": {
      "oauth_token_encrypted": "encrypted_slack_oauth_token"
    }
  }
```

**2. Service Gateway maps PoA to OAuth**

```
AI Assistant:
  POST https://gateway.example.com/slack/channels/C12345/messages
  Authorization: PoA eyJ...
  {
    "text": "Hello from AI assistant!"
  }

Gateway (PoA-to-OAuth adapter):
  1. Validate PoA
  2. Check scope: ✅ post to slack://channels/C12345/*
  3. Extract encrypted OAuth token from PoA metadata
  4. Decrypt OAuth token
  5. Call Slack API:
     POST https://slack.com/api/chat.postMessage
     Authorization: Bearer {oauth_token}
     {
       "channel": "C12345",
       "text": "Hello from AI assistant!"
     }
```

**3. Unauthorized channel access blocked**

```
AI Assistant:
  POST https://gateway.example.com/slack/channels/C99999/messages
  Authorization: PoA eyJ...

Gateway:
  ❌ slack://channels/C99999/* NOT in PoA scope
  → Deny

Response 403 Forbidden:
{
  "error": "insufficient_scope",
  "allowed_channels": ["C12345", "C67890"],
  "attempted_channel": "C99999"
}
```

## Emergency Access and Breakglass

### Scenario

On-call engineer needs emergency access to production systems during incident. Normally doesn't have access.

### Requirements

- Temporary elevated access (breakglass)
- All actions audited
- Auto-revoke after 1 hour
- Require justification (incident ticket)
- Alert security team

### Implementation

**1. Engineer requests breakglass PoA**

```http
POST /api/v1/poa/issue/breakglass
Authorization: Bearer {engineer_token}

{
  "agent_id": "engineer-alice@corp.example.com",
  "scope": {
    "permissions": [
      {"resource": "/api/production/services/*", "operations": ["read", "restart"]},
      {"resource": "/api/production/logs/*", "operations": ["read"]}
    ]
  },
  "duration": "1h",
  "justification": {
    "incident_id": "INC-12345",
    "severity": "P1",
    "reason": "Production outage, need to restart failed service"
  }
}

System:
  1. Verify incident INC-12345 exists and is active
  2. Verify engineer is on-call
  3. Issue PoA
  4. Alert security team: "Breakglass access granted to alice for INC-12345"
  5. Set auto-revoke timer: 1 hour
```

**2. Engineer uses breakglass access**

```http
POST /api/production/services/payment-api/restart
Authorization: PoA {breakglass-poa}

Response 200 OK:
{
  "service": "payment-api",
  "status": "restarting"
}

Audit log:
{
  "timestamp": "2026-04-23T03:00:00Z",
  "event": "breakglass_action",
  "principal": "engineer-alice@corp.example.com",
  "action": "restart_service",
  "resource": "payment-api",
  "incident": "INC-12345",
  "poa_id": "poa-breakglass-...",
  "justification": "Production outage"
}
```

**3. Auto-revoke after 1 hour**

```
Timer expires after 1 hour:

System:
  POST /api/v1/poa/revoke
  {
    "poa_id": "poa-breakglass-...",
    "reason": "Breakglass period expired (1 hour)"
  }

Notification:
  → Email alice: "Your breakglass access for INC-12345 has expired"
  → Security team: "Breakglass access for alice expired, actions audited"
```

**4. Security review**

```
Security dashboard:
{
  "breakglass_sessions": [
    {
      "engineer": "alice",
      "incident": "INC-12345",
      "granted_at": "2026-04-23T03:00:00Z",
      "expired_at": "2026-04-23T04:00:00Z",
      "actions": [
        {"action": "restart_service", "resource": "payment-api", "timestamp": "03:05:00Z"}
      ],
      "anomalies": [],
      "review_status": "approved"
    }
  ]
}
```

## Agent Marketplace

### Scenario

Platform hosts marketplace of third-party AI agents. Users can grant agents limited access to their data.

### Requirements

- User can install agent from marketplace
- User defines scope when installing
- Agent runs in sandboxed environment
- PoA automatically revoked if agent is removed from marketplace (trust revoked)
- Users can revoke at any time

### Implementation

**1. User installs "Email Summarizer" agent**

```
Marketplace UI:
  Agent: Email Summarizer
  Publisher: TrustedAI Corp
  Requested Permissions:
    - Read emails
    - Read calendar events
  
User reviews and approves:
  → Create PoA with requested scope
```

```http
POST /api/v1/poa/issue
Authorization: Bearer {user_token}

{
  "agent_id": "email-summarizer@marketplace.example.com",
  "scope": {
    "permissions": [
      {"resource": "/api/email/*", "operations": ["read"]},
      {"resource": "/api/calendar/events/*", "operations": ["read"]}
    ],
    "constraints": {
      "marketplace_agent": true,
      "publisher": "TrustedAI Corp",
      "agent_version": "1.2.0"
    }
  },
  "duration": "indefinite",  // until user uninstalls
  "metadata": {
    "marketplace_install_id": "install-789"
  }
}
```

**2. Agent uses PoA**

```http
GET /api/email
Authorization: PoA {marketplace-poa}

Gatekeeper:
  1. Validate PoA signature
  2. Check revocation status
  3. Verify agent is still in marketplace (check publisher certificate)
  4. Enforce scope
  → Allow if all checks pass
```

**3. Agent removed from marketplace (trust revoked)**

```
Marketplace moderators remove "Email Summarizer" (security issue found):

Marketplace:
  POST /api/marketplace/agents/email-summarizer/revoke
  {
    "reason": "Security vulnerability discovered (CVE-2026-12345)"
  }

System:
  1. Find all PoAs for this agent
  2. Revoke all PoAs:
     POST /api/v1/poa/revoke (bulk)
     {
       "agent_id": "email-summarizer@marketplace.example.com",
       "reason": "Agent removed from marketplace due to security issue"
     }
  
  3. Notify all users:
     "The Email Summarizer agent has been removed from the marketplace due to 
      a security issue. Your access has been automatically revoked."
```

**4. User uninstalls agent**

```
User clicks "Uninstall":

System:
  POST /api/v1/poa/revoke
  {
    "poa_id": "poa-marketplace-...",
    "reason": "User uninstalled agent"
  }

→ Agent can no longer access user's data
```

## Cross-Organization Delegation

### Scenario

Company A outsources customer support to Company B. Company B's agents need limited access to Company A's systems.

### Requirements

- Company B's agents can access Company A's customer data
- Scope limited to specific customer segments
- Time-limited contract (1 year)
- Company A can revoke access at any time
- All actions audited
- Company B can further delegate to their sub-agents

### Implementation

**1. Company A creates PoA for Company B**

```http
POST /api/v1/poa/issue
Authorization: Bearer {companyA_admin_token}

{
  "principal_id": "admin@company-a.com",
  "agent_id": "support-team@company-b.com",
  "scope": {
    "permissions": [
      {
        "resource": "/api/customers/*",
        "operations": ["read"],
        "conditions": [
          {"field": "customer.segment", "operator": "in", "value": ["tier1", "tier2"]}
        ]
      },
      {
        "resource": "/api/tickets/*",
        "operations": ["read", "update", "create"]
      }
    ],
    "constraints": {
      "max_delegation_depth": 2,
      "allowed_ip_ranges": ["203.0.113.0/24"],  // Company B's IP range
      "require_mfa": true
    }
  },
  "duration": "365d",
  "intent": {
    "description": "Customer support operations for tier1/tier2 customers",
    "contract_id": "CONTRACT-2026-001"
  }
}
```

**2. Company B delegates to individual support agents**

```http
POST /api/v1/poa/issue
Authorization: PoA {companyB-poa}

{
  "parent_poa_id": "poa-companyB",
  "agent_id": "agent-bob@company-b.com",
  "scope": {
    "permissions": [
      {
        "resource": "/api/customers/*",
        "operations": ["read"]  // same scope
      },
      {
        "resource": "/api/tickets/*",
        "operations": ["read", "update"]  // removed create
      }
    ]
  },
  "duration": "30d"
}
```

**3. Support agent accesses customer data**

```http
GET /api/customers/12345
Authorization: PoA {agent-bob-poa}

Gatekeeper (Company A):
  1. Verify PoA chain:
     agent-bob ← support-team@company-b ← admin@company-a
  2. Validate scope attenuation at each level
  3. Check IP address: ✅ 203.0.113.50 in allowed range
  4. Check customer segment:
     Customer 12345 → tier1 ✅
  → Allow
```

**4. Attempt to access tier3 customer (out of scope)**

```http
GET /api/customers/99999
Authorization: PoA {agent-bob-poa}

Gatekeeper:
  1. Fetch customer 99999: segment = "tier3"
  2. Check scope condition: tier3 NOT in ["tier1", "tier2"]
  ❌ Deny

Response 403 Forbidden:
{
  "error": "condition_not_met",
  "details": {
    "condition": "customer.segment in [tier1, tier2]",
    "actual_value": "tier3"
  }
}
```

**5. Contract ends, Company A revokes access**

```http
POST /api/v1/poa/revoke
Authorization: Bearer {companyA_admin_token}

{
  "poa_id": "poa-companyB",
  "reason": "Contract ended",
  "cascade": true  // revoke all Company B's sub-delegations
}

Result:
  ✅ poa-companyB revoked
  ✅ poa-agent-bob revoked (cascade)
  ✅ All other Company B agent PoAs revoked
  → Company B agents can no longer access Company A's systems
```

## Summary

These use cases demonstrate:

1. **Personal Use**: AI assistants managing user data
2. **Automation**: Customer service, workflow automation
3. **Multi-Agent Collaboration**: Research pipelines, data processing
4. **Third-Party Integration**: Marketplace apps, outsourced services
5. **Emergency Access**: Breakglass, incident response
6. **Cross-Organization**: B2B delegation, contractor access

Key benefits:
- ✅ **Least Privilege**: Agents get only needed permissions
- ✅ **Scope Attenuation**: Each delegation narrows scope
- ✅ **Revocation**: Immediate access cancellation
- ✅ **Auditability**: Complete trail of who did what
- ✅ **Intent Validation**: Detect anomalous behavior
- ✅ **Time-Bounded**: Automatic expiration
- ✅ **Cascading Revocation**: Revoke entire delegation chains
