# Parallel Claude Runtime Containment

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to run multiple Claude Code instances simultaneously without state divergence, file conflicts, or coordination failures.

Key insight: The instance registry provides visibility into running instances, not execution gating. It is a coordination convention, not a safety guarantee.

---

## 2. Runtime Pain

Multiple Claude Code instances running simultaneously caused:
- File conflicts from concurrent writes
- State divergence between instances
- Mixed permission modes
- No visibility into which instance was doing what
- Instances stepping on each other's work

---

## 3. Root Cause

Five independent failure modes:

| Component | Problem |
|-----------|---------|
| Instance tracking | No registry — couldn't identify active instances |
| Role assignment | All instances treated equally, no hierarchy |
| Health monitoring | No heartbeat — couldn't detect stale/dead instances |
| File access | No locking — concurrent writes caused conflicts |
| Coordination | No protocol — instances operated independently |

**Concurrency risk example**: Two Claude instances both editing the same file simultaneously. Without file-level locking, last write wins, potentially corrupting work.

---

## 4. Hardening Pattern

### Layer 1: Instance Registry

Central registry tracks all Claude Code instances:
```json
{
  "updated_at": "2026-03-22T15:48:56.322409+00:00",
  "instances": [
    {
      "instance_id": "cc_demo_01",
      "purpose": "demo_visible",
      "role": "MASTER / ORCHESTRATOR",
      "status": "working",
      "last_heartbeat": "2026-03-22T15:48:56",
      "visible": true
    },
    {
      "instance_id": "cc_bg_01",
      "purpose": "background_worker",
      "role": "WORKER / ARCHIVIST",
      "status": "idle",
      "visible": false
    }
  ]
}
```

### Layer 2: Role Separation

| Role | Purpose | Constraint |
|------|---------|------------|
| MASTER / ORCHESTRATOR | User-facing work | Only one per system |
| WORKER / ARCHIVIST | Background processing | Non-overlapping task domains |
| VISION / SCREEN WATCHER | Screen monitoring | Read-only observation |
| EXECUTION / CODE RUNNER | Task execution | Operates on assigned tasks only |

**MASTER / WORKER hierarchy is a coordination convention, not a safety guarantee.** Nothing prevents a WORKER from writing to files the MASTER is using.

### Layer 3: SessionStart Registration

Each instance registers on startup:
```python
register_instance(instance_id, purpose=purpose, visible=visible)
report_status(
    instance_id=instance_id,
    state=STATE_WORKING,
    task_name=task_name,
    phase="session_active"
)
```

### Layer 4: Global Permission Config

All instances inherit from same settings.json:
```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

---

## 5. Evidence

### Instance registry (working):
```bash
cat ~/madcore/state/claude_code/instance_registry.json | jq '.instances[].instance_id'
# "cc_demo_01"
# "cc_bg_01"
# "cc_eyes_01"
# "cc_exec_01"
```

### Before:
- Unknown number of Claude instances
- No coordination
- File conflicts during concurrent operations

### After:
- 4 registered instances with distinct roles
- Clear visibility into each instance's state
- Consistent bypass across all instances

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| State divergence | No coordination | Instance registry + role separation |
| File conflicts | Concurrent access | Role-based task domain separation |
| Dead instances undetected | No heartbeat | last_heartbeat field + manual review |
| Mixed permission modes | Config variance | Global settings.json |
| Unknown instance count | No tracking | Registry + SessionStart hooks |

---

## 7. Verification Checklist

- [ ] Instance registry exists at `state/claude_code/instance_registry.json`
- [ ] Each active instance has unique `instance_id`
- [ ] Heartbeats update on activity
- [ ] Only one instance has MASTER role
- [ ] All instances show same permission mode
- [ ] No file conflict errors in logs
- [ ] Task domains do not overlap between active instances

---

## 8. What Still Does Not Work

- **Registry provides visibility, not gating**: Nothing prevents an unregistered instance from running
- **No file-level locking enforcement**: Concurrent writes to same file can still occur
- **MASTER/WORKER hierarchy is convention only**: No enforcement mechanism prevents role violations
- **Stale instance detection is manual**: Must review heartbeats manually to identify dead instances

---

## 9. Security Boundary

Multiple Claude instances share filesystem access.

Requirements:
- Role separation prevents conflicting work by convention
- Only trusted instances should be registered
- Heartbeat monitoring should be reviewed periodically
- Unauthorized instances should be terminated

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
