# Long-Running Workflow Stabilization

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to keep Claude Code and supporting daemons stable during overnight and multi-hour autonomous workflows.

Key distinction: Resource stability (daemons stay running) is separate from pipeline integrity (tasks complete correctly). Both must be addressed.

---

## 2. Runtime Pain

Overnight/long-running Claude sessions experienced:
- Memory pressure causing daemon restarts
- Session degradation over time
- Lost context mid-workflow
- Daemon crashes under sustained load
- State variables accumulating to invalid values
- Crash-loop storms exhausting system resources

Autonomous workflows could not run reliably for hours without human intervention.

---

## 3. Root Cause

**Resource stability failures**:

| Component | Problem |
|-----------|---------|
| No throttling | Crash-loop storms exhausted system |
| No priority control | Daemons competed with system processes |
| No resource limits | Memory/CPU grew unbounded |

**Pipeline integrity failures**:

| Component | Problem |
|-----------|---------|
| No checkpointing | Work state lost on restart |
| Variable accumulation | State variables grew to invalid values (e.g., serotonin hit 32,000+) |
| No health monitoring | Daemon running ≠ task progressing |

**Daemon health vs task progress divergence**: A daemon can be "running" (process alive) while making no task progress (stuck, deadlocked, or spinning). These are independent failure modes.

---

## 4. Hardening Pattern

### Layer 1: ThrottleInterval

Prevents crash-loop storms (does NOT fix underlying bugs, only limits respawn rate):
```xml
<key>ThrottleInterval</key>
<integer>30</integer>
```

### Layer 2: Nice Level

Reduces daemon priority to prevent system lockup:
```xml
<key>Nice</key>
<integer>5</integer>
```

### Layer 3: State Checkpointing

Persist state after each significant operation:
```python
def checkpoint_state():
    with open(BOSS_STATE, "w") as f:
        json.dump(state, f, indent=2)
    log("State checkpointed")

# Call after every task completion
complete_task(task)
checkpoint_state()
```

**Missing checkpoint coverage in multi-phase workflows**: If a task has phases A → B → C and crashes during B, checkpoint after A means restarting from A, not resuming B. Phase-level checkpointing requires explicit implementation.

### Layer 4: Variable Capping

Prevent accumulation to invalid values:
```python
def cap_value(value, min_val=0.0, max_val=1.0):
    return max(min_val, min(max_val, value))

# Apply to all state variables
serotonin = cap_value(serotonin, 0.0, 1.0)
```

### Layer 5: Structured Logging

Track daemon health over time:
```python
log_file = LOG_DIR / f"boss_{datetime.now().strftime('%Y%m%d')}.log"
```

Daily log rotation prevents unbounded growth.

---

## 5. Evidence

### Crash loop (pre-fix):
```
AttributeError: 'NoneType' object has no attribute 'poll'
AttributeError: 'NoneType' object has no attribute 'poll'
AttributeError: 'NoneType' object has no attribute 'poll'
```
(No throttling, immediate respawn, system overwhelmed)

### Stable operation (post-fix):
```
[2026-03-23 02:39:15] Task completed: archive_compilation
[2026-03-23 02:39:15] State checkpointed
[2026-03-23 03:15:22] Task completed: brief_generation
[2026-03-23 03:15:22] State checkpointed
```

### Before:
- 0 autonomous task completions
- Constant human intervention required

### After:
- 15+ autonomous task completions
- Overnight runs without intervention

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| Crash-loop storm | No throttle | ThrottleInterval: 30 |
| System lockup | Daemon priority too high | Nice: 5 |
| State lost on restart | No checkpoint | Checkpoint after each task |
| Variable overflow | No capping | Range limits on all state vars |
| Log explosion | No rotation | Daily log files |
| Task stuck but daemon running | No progress monitoring | Health ≠ progress — monitor both |

---

## 7. Verification Checklist

- [ ] ThrottleInterval set on all KeepAlive plists (minimum 30)
- [ ] Nice level set to reduce CPU priority (5 or higher)
- [ ] State checkpoint files exist and update after each task
- [ ] No crash-loop patterns in `launchd_err.log`
- [ ] State variables stay within expected ranges
- [ ] Overnight run completes without intervention
- [ ] Task progress logged independently of daemon health

---

## 8. What Still Does Not Work

- **Throttle mitigates crash loops but does not prevent underlying faults**: The bug causing the crash must be fixed separately
- **Checkpoint coverage is task-level, not phase-level**: Multi-phase tasks restart from beginning, not mid-phase
- **Daemon health vs task progress divergence**: A running daemon may not be making progress — requires separate monitoring
- **Resource limits are advisory**: Nice level reduces priority but doesn't cap memory

---

## 9. Security Boundary

Long-running autonomous workflows operate without supervision.

Requirements:
- Task sources are trusted and validated
- State files are protected from external modification
- Resource limits prevent system lockup
- Logging captures anomalies for post-hoc review
- Checkpoint files are integrity-checked on load

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
