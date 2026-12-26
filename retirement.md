# F · Review the retirement of `@agent-ix/ts-plugin-kit`

**Decision pending.** This document prepares a later owner review under
[FR-206](https://github.com/agent-ix/ix-cli/blob/main/spec/functional/host/FR-206-retire-typescript-packages.md). Keep this slice on hold until
[slice E](https://github.com/agent-ix/ix-cli/blob/main/plan/age-2382-retire-typescript.md) has been accepted.
The registry, published packages and repository remain available.
This change touches documentation only.

## Consumers and replacement

The adapter in [ix-cli-core](https://github.com/agent-ix/ix-cli-core)
consumes this toolkit directly. It installed and reconciled plugins for the
old host. Wait for that framework's retirement evidence. Check the maintained
Quoin path and all recorded private consumers for direct or transitive use
and attach their own passing tests or an explicit owner drop decision.

The independent TypeScript marketplace library is withdrawn because the
Rust host owns artifact retrieval, admission and activation. No library
replaces its callback-driven JavaScript loader. [ix-module](https://github.com/agent-ix/ix-module)
defines the executable contract for module publishers. Each host keeps
responsibility for its own registry and trust policy. Keep the historical
source, tests and the existing exact install path available for reproduction.

## Proposed registry text

Scope: **every published version** of `@agent-ix/ts-plugin-kit`. No other
package is in scope. This is text for the owner to review.

> This TypeScript plugin installer has no replacement package. For ix modules, use the ix-module manifest and install through the Rust ix host.

## Decision record

1. Retain the exact head and the installed dependency report of every consumer.
   Attach its migration tests or the decision to drop it to AGE-2382.
2. Confirm the Rust switch, the closed rollback window and the completed core handoff.
   Keep all installed historical versions available for recovery.
3. Obtain recorded owner clearance before sending a registry notice. Confirm
   that an exact historical version and its locked dependencies still install.
4. If the owner agrees, record a dated decision explicitly naming
   `agent-ix/ts-plugin-kit` on AGE-2382 **after** the switch and **before**
   archiving. Missing evidence keeps the repository open. Registry notices
   and repository archiving remain separate operator actions.
