---
title: "Deterministic Agent Transaction Boundary / 确定性智能体交易边界"
type: concept
tags: [agents, transactions, reliability, databases, skills]
sources:
  - d7fb0d26-b036-4b72-89db-cbe5babc3e57-d7fb0d26-b036-4b72-89db-cbe5babc3e57
last_updated: 2026-12-02
knowledge_schema: synthesis-v1
---

# Deterministic Agent Transaction Boundary / 确定性智能体交易边界

## Definition

The deterministic Agent transaction boundary is the architectural separation in which a model interprets intent and orchestrates a workflow, while tested code, functions, or Skills execute consistency-sensitive actions such as payment, ordering, and inventory changes.

## Current Synthesis

The source treats model flexibility and database consistency as complementary rather than interchangeable. A model can choose tools, resolve conversational ambiguity, and retry strategies, but the atomic action that changes authoritative business state should use validated logic and transactional guarantees. This reduces the surface on which probabilistic model output can directly create irreversible errors, while leaving authorization, parameter validation, idempotency, confirmation, monitoring, and liability as separate design obligations.

## Key Claims

- Models are useful for intent interpretation, workflow selection, and cross-tool orchestration.
- Consistency-sensitive state changes should remain behind tested deterministic interfaces.
- Database transactions still protect atomic actions even when an Agent initiates the broader workflow.
- Agent retries require idempotency and explicit success state so repeated calls do not duplicate effects.
- Deterministic execution does not remove the need for scoped authority, confirmation, logs, and dispute handling.

## Evidence

### Model–Skill division of labor
- [[d7fb0d26-b036-4b72-89db-cbe5babc3e57-d7fb0d26-b036-4b72-89db-cbe5babc3e57]] says payment, ordering, product search, and similar atomic capabilities should be implemented as tested code or Skills while the model connects them through a conversational workflow.

### Transaction consistency
- [[d7fb0d26-b036-4b72-89db-cbe5babc3e57-d7fb0d26-b036-4b72-89db-cbe5babc3e57]] retains traditional database consistency guarantees for those atomic capabilities rather than assigning the action directly to an error-prone model.

### Experimental outer loop
- [[d7fb0d26-b036-4b72-89db-cbe5babc3e57-d7fb0d26-b036-4b72-89db-cbe5babc3e57]] distinguishes reliable business execution from Agent-level strategy experimentation, which may retry or branch without weakening the inner transaction boundary.

## Counterevidence & Qualifications

Tested code can still contain defects, receive invalid parameters, or execute an unauthorized but syntactically valid request. The source does not specify confirmation thresholds, idempotency, compensation, fraud controls, credential delegation, or legal responsibility, so deterministic execution is one reliability layer rather than a complete governance solution.

## What Changed

- Established an architectural boundary between probabilistic orchestration and deterministic business-state changes.

## Related Concepts

- [[AutonomousAgentTransactionLiability]] - responsibility allocation when delegated actions cause harm.
- [[AgentPermissionBoundaries]] - authority constraints applied before deterministic execution.
- [[AISkills]] - reusable tested capability interface invoked by the Agent.
- [[VerifiableIntent]] - preserved mandate used to validate a transaction request.
- [[BusinessTransactionObservability]] - execution records needed to diagnose and dispute state changes.
