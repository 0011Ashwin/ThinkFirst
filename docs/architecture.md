# Architecture

## Overview

Describe the system boundary, deployment shape, and main request or event flows.

```mermaid
flowchart LR
    User --> Client --> Service --> DataStore
```

Replace this example with the approved project architecture.

## Components and responsibilities

| Component | Responsibility | Calls or depends on |
|---|---|---|
| [Component] | [Responsibility] | [Dependencies] |

## Data model and storage

- Entities and relationships:
- Data sensitivity and ownership:
- Retention, deletion, and backup:

## APIs and integrations

| Interface | Consumer | Contract or purpose | Authentication |
|---|---|---|---|
| [Route/event/integration] | [Consumer] | [Purpose] | [Method or N/A] |

## Authentication and security boundaries

- Identity and authorization:
- Trust boundaries and sensitive data:
- Secrets and configuration:
- Abuse cases and mitigations:

## Data flow

1. [Trigger or source]
2. [Validation and processing]
3. [Storage, response, or downstream action]

## Failure cases and recovery

| Failure | User/system impact | Detection and recovery |
|---|---|---|
| [Failure] | [Impact] | [Handling] |

## Deployment and operations

- Environments and hosting:
- Health checks, logs, and alerts:
- Backup and restore:
- Migration and rollback approach:

## Decisions

| Decision | Choice and reason | Alternative considered |
|---|---|---|
| [Topic] | [Choice and reason] | [Alternative and why rejected] |
