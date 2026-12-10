# Rules

## Workflow and scope

- Read `AGENTS.md`, relevant docs, and existing code before making changes.
- Plan first and wait for approval before implementation or other gated actions.
- Implement one approved task at a time. Keep changes focused and preserve existing behavior unless a change is approved.
- Ask before adding a dependency, changing architecture, altering stored data, or taking an external action.
- Never delete data or files without explicit approval.

## Code quality

- Follow the repository's existing language, formatting, naming, and testing conventions.
- Prefer simple, typed, maintainable solutions; handle errors explicitly.
- Add or update tests for behavior changed by the task.
- Update relevant documentation when approved decisions or behavior change.

## Security and privacy

- Never put credentials, tokens, private keys, or sensitive personal data in code, prompts, logs, or docs.
- Validate untrusted input and enforce authorization at the appropriate boundary.
- Use least privilege; avoid exposing sensitive data in errors or telemetry.
- Consider abuse cases, dependencies, data retention, and secure defaults when designing features.
- Record environment variable names only, never their values.

## Accessibility and usability

- Preserve keyboard access, visible focus, semantic markup, and readable contrast.
- Provide clear loading, empty, success, and error states where relevant.
- Do not communicate status through color alone.

## Verification and communication

- Run the smallest relevant tests or checks and report exact results.
- If a check cannot be run, state why; do not claim it passed.
- Explain important choices in simple terms and distinguish verified facts from assumptions.
- Report blockers and risks rather than silently ignoring them.
