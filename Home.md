# AgentKinetics

## Overview

AgentKinetics is a local-first control plane for durable AI workflow execution.

Its purpose is simple: take agent-style work that is normally fragile, opaque, and difficult to resume, and turn it into a system that is inspectable, restartable, and governed by explicit operator decisions.

This is not a chatbot wrapper and not a generic automation shell. It is a product for workflows where state, approvals, and auditability matter.

## The Problem

Most agent systems work well only while nothing goes wrong.

The moment a process dies, a model call stalls, approval is required, or an operator needs to understand what happened before taking the next action, many systems fall back to manual reconstruction. That creates three practical failures:

1. workflow state is lost or becomes hard to trust
2. risky actions are insufficiently governed
3. operators cannot easily reconstruct the decision trail

AgentKinetics is designed to close that gap.

## What The Product Does

AgentKinetics provides a bounded workflow runtime with a clear operator surface.

At the product level, it currently supports:

- local operator bootstrap and sign-in
- bounded run creation with structured input payloads
- resumable workflow state
- explicit approvals for sensitive lifecycle transitions
- live queue and inspector views
- audit and checkpoint visibility for every run

The practical outcome is that a run becomes an operational record instead of a disposable prompt session.

## Product Principles

### Durable execution

Runs are treated as stateful workflow objects, not transient conversations.

### Operator control

The system assumes that important workflow transitions should be visible and attributable to a real operator identity.

### Local-first operation

The current system is designed to run as a single local application process with local persistence.

### Evidence before automation

The interface is built around the idea that operators should be able to inspect inputs, outputs, checkpoints, approvals, and audit events before continuing a workflow.

## How It Works

AgentKinetics is implemented as a modular monolith with a single source of truth in SQLite.

The runtime is separated into explicit contexts:

| Context | Responsibility |
| --- | --- |
| Identity | local users, sessions, roles, password verification |
| Orchestration | run lifecycle, checkpointing, workflow execution |
| Policy | approval gating and lifecycle rules |
| Audit | append-only event history and live event streaming |
| Memory | durable memory boundaries for future agent state layers |
| Tools | execution contracts for future external actions |
| Interfaces | product UI, REST API, and CLI |
| Storage | SQLite persistence and repository implementation |

This separation matters because the product is intended to stay understandable as it grows. The current design supports a solo-developer build model today while preserving boundaries that can later scale into a larger system.

## Operator Workflow

The current user journey is intentionally narrow:

1. create a local operator
2. establish a session
3. create a bounded run
4. inspect current state and evidence
5. request, grant, or deny approvals as needed
6. resume, interrupt, retry, or cancel the workflow with explicit reasons

The product UI reflects those jobs directly. Access is separate from workflow operations. Runs is separate from inspection. The inspector is where lifecycle control and evidence review come together.

## Why This Matters

The main value of AgentKinetics is not that it can launch a run. Many systems can do that.

The value is that it gives operators a reliable way to answer the questions that usually break agent systems in practice:

- What is the current state?
- What already happened?
- Who approved this?
- Can I safely continue?
- If the process stops, what exactly resumes?

That is the difference between an interesting demo and an operational system.

## Current Runtime Model

Today, AgentKinetics runs as one FastAPI application process.

- the product UI is server-rendered
- the API is served by the same process
- live state updates are delivered through SSE
- the system persists to local SQLite storage
- local artifacts are stored on the filesystem

There is no separate frontend development server in the current implementation.

## Security And Governance Posture

The current product posture is local-first and explicit.

- operator identities are local
- sessions are validated server-side
- logout is a server-side action
- approvals are modeled as first-class workflow events
- audit history is append-only
- SSE authentication uses ticket exchange rather than putting the session token directly in the stream URL

This keeps the system understandable without weakening the trust boundary around workflow actions.

## What AgentKinetics Is Not

AgentKinetics is not:

- a cloud-only orchestration platform
- a general-purpose no-code automation tool
- a consumer chat product
- an unconstrained autonomous agent shell

It is a bounded, product-grade control surface for workflows that need durable state and operator oversight.

## Current Scope

The current implementation already proves the core product model:

- local auth
- durable runs
- checkpoints
- approvals
- audit visibility
- live operational UI

The next meaningful layers are not cosmetic. They are functional:

- richer tool execution
- stronger policy hooks
- deeper evidence views
- more complete workflow actions
- stronger memory behavior for long-running agent tasks

## Summary

AgentKinetics exists to make AI workflow execution durable, visible, and governable.

Its job is not to make agents feel magical. Its job is to make important workflows trustworthy enough to operate.

