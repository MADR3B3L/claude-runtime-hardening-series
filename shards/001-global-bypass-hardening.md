# Global Bypass Permissions Hardening

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## Overview

This shard documents how to stabilize global bypass permissions mode in Claude Code to support autonomous workflows and long-running automation pipelines.

Claude Code defaults to interactive approval prompts.
In multi-process or agent-driven environments, these prompts introduce execution friction and non-deterministic behavior.

Hardening bypass permissions converts Claude Code into a reliable execution runtime in trusted environments.

---

## Core Configuration

Primary file:

`~/.claude/settings.json`

Minimal configuration:

```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

This promotes bypass behavior from a per-session CLI flag to a persistent runtime configuration.

---

## Observed Failure Modes (Pre-Hardening)

- Permission prompts appearing after system restarts
- SSH sessions not inheriting expected execution state
- Mixed approval behavior across parallel terminals
- Daemon-spawned Claude instances running in default mode
- Memory pressure or automation restarts resetting permission behavior

These issues caused autonomous workflows to stall unpredictably.

---

## Hardening Pattern

1. Identify permission friction during real automation runs
2. Move behavior from launch-time flags to persistent configuration
3. Validate across:
   - new terminals
   - OS session restore
   - SSH connections
   - daemon orchestration
   - full system restart
4. Document verification procedure and safety boundary

---

## Result

- Consistent autonomous execution across sessions
- Reduced operator interruption
- Deterministic pipeline behavior
- Improved multi-agent coordination stability

This pattern enables Claude Code to function as a runtime partner rather than a prompt-driven assistant.

---

## Security Boundary

Bypass permissions removes interactive safety prompts.

Use only in:
- trusted personal machines
- controlled development environments
- audited automation systems

Avoid in shared or untrusted execution environments.

---

## Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
