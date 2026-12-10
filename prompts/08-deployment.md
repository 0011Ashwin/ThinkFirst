# Deployment and operations planning

Read `AGENTS.md`, `docs/rules.md`, all relevant approved docs, `docs/memory.md`, and the actual deployment configuration.

Assess readiness before proposing deployment. Cover:

- Target environment, hosting, regions, identity, and required access.
- Configuration and environment variable names (never values); secret storage and rotation.
- Build, test, health checks, logs, metrics, and alerts.
- Database/infrastructure migrations, backup, restore, and data compatibility.
- Rollout strategy, verification after release, rollback trigger, and rollback steps.
- Availability, cost/quota risks, and operational ownership.

List blockers and a step-by-step deployment and rollback plan. Distinguish read-only checks from actions that change infrastructure or production data.

Wait for explicit approval before provisioning, deploying, running migrations, changing production configuration, or performing any destructive or external action. Never claim a deployment succeeded unless it was actually run and verified. After approved deployment work, record the exact environment, checks, outcome, and follow-up tasks in `docs/memory.md` without storing secret values.
