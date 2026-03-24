# Claude Runtime Hardening Series

Autonomous Claude Code runtime reliability patterns for production-grade agent orchestration.

Author: Martin Angel (Marty Angel Diaz)  
System: ADELOS / MADCORE  
Artifact series: Runtime Hardening Skill Shards (v1.0)

---

## What this series is

Field-tested hardening patterns for running Claude Code as a deterministic runtime partner in autonomous workflows, not an interactive assistant.

Each shard documents:
- **Runtime pain** observed in real systems
- **Root cause** analysis
- **Hardening pattern** with config/code
- **Verification checklist**
- **Failure modes** that persist

This series transforms Claude from a prompt toy into stable agent infrastructure.

---

## Shard Index

| # | Title | Focus |
|---|-------|-------|
| [001 Global Bypass Hardening](shards/001-global-bypass-hardening.md) | Stabilize bypass permissions across all launch contexts | [Standalone repo](https://github.com/MADR3B3L/claude-runtime-permissions-hardening) |
| [002 SSH Permission Inheritance](shards/002-ssh-permission-inheritance.md) | Remote automation without permission stalls |
| [003 Orchestration Launch Consistency](shards/003-orchestration-launch-consistency.md) | Daemon-spawned instances inherit correct state |
| [004 Session Restore & Restart Drift](shards/004-session-restart-drift.md) | Power loss / OS restart recovery |
| [005 Parallel Runtime Containment](shards/005-parallel-runtime-containment.md) | Multi-instance coordination without conflicts |
| [006 Permission Drift Detection](shards/006-permission-drift-detection.md) | Verify bypass actually works |
| [007 Long-Run Workflow Stabilization](shards/007-long-run-stabilization.md) | Overnight autonomous task completion |

---

## When to use

- Running Claude Code as daemon infrastructure
- Multi-agent orchestration
- Long-running autonomous workflows
- Remote / headless automation

**Not for**: interactive development, shared production systems, untrusted code execution.

---

## Next shards planned

- Mixed-mode runtime containment
- Enterprise policy override mitigation
- Cross-machine state synchronization

---

## Attribution

Martin Angel (Marty Angel Diaz)  
ADELOS Systems / MADCORE
