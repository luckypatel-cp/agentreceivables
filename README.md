
# AgentReceivables

**The authorization, dispute-resolution, and payment-intelligence layer for agent-driven B2B commerce.**

AgentReceivables is infrastructure designed to sit between supplier ERP systems and buyers' AI purchasing agents.

## The Problem

As AI agents increasingly participate in B2B purchasing, suppliers need a reliable way to verify agent authority, process machine-generated invoice disputes, and understand payment behavior.

## Core Modules

### 1. Agent Authorization Registry
- Register buyer-side AI agents.
- Record deploying organizations and authorization evidence.
- Define permissions, spend limits, and dispute rights.
- Maintain an auditable history of agent actions.
- Verify whether an agent was authorized to perform an action.

### 2. Dispute Autopilot
- Receive structured invoice disputes.
- Verify the submitting agent's authorization.
- Match invoices, purchase orders, delivery records, and contracts.
- Resolve eligible data-matching disputes automatically.
- Escalate genuine business disputes to human teams.

### 3. Payment Behavior Intelligence
- Track buyer-agent payment patterns.
- Analyze contractual payment timing.
- Evaluate early-payment discounts.
- Support supplier payment strategy using historical behavior and cost-of-capital inputs.

## Initial Target Customer

US-based B2B suppliers, especially manufacturers, wholesalers, and industrial suppliers.

Primary buyer: CFO or VP of Finance.

## Product Principles

- Independent infrastructure layer.
- Secure authorization verification.
- Evidence-based decisions.
- Auditable actions.
- Human escalation when automation is not appropriate.
- Integration with existing ERP and financial systems.

## Development Status

Early-stage development. The initial product will use simulated organizations, agents, invoices, and disputes. No production customer integrations are claimed.

## Long-Term Vision

Become trusted global infrastructure for authorization, dispute resolution, and payment intelligence in agent-driven B2B commerce.
