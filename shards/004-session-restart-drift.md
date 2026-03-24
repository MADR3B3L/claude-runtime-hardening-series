# Session Restore & Restart Drift

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to ensure Claude Code permission state and daemon ecosystem survive power outages, OS restarts, and sleep/wake cycles.

Key distinction: Configuration persistence (settings.json survives restart) is separate from behavioral state (session context, MCP connections, conversation history are lost).

---

## 2. Runtime Pain

After power outage or OS restart:
- MCP SSE connections dead and non-resumable
- Session context lost
- Daemons not running until manual intervention
- Uncertainty about whether bypass is still active

System required manual recovery after every power event.

---

## 3. Root Cause

**Lifecycle model after power loss**:
```
Power loss
    ↓
OS boot
    ↓
launchd starts KeepAlive daemons (subset recovery)
    ↓
Wake recovery script runs
    ↓
Manual context rebuild required (MCP, conversation state)
```

Four independent failure modes:

| Component | Behavior After Restart |
|-----------|----------------------|
| settings.json | PERSISTS — filesystem-based |
| Daemon processes | RECOVERS — via KeepAlive + wake_recovery |
| MCP SSE connections | LOST — architectural, cannot resume |
| Conversation context | LOST — session-based, cannot resume |

**SSE channels cannot be resumed in existing Claude chats.** This is architectural in Claude.ai's implementation. A new conversation must be started.

---

## 4. Hardening Pattern

### Layer 1: Wake Recovery Daemon

`wake_recovery_v3.py` runs on wake via WatchPaths trigger:
```xml
<key>WatchPaths</key>
<array>
    <string>/var/log/system.log</string>
</array>
<key>RunAtLoad</key>
<true/>
<key>KeepAlive</key>
<dict>
    <key>SuccessfulExit</key>
    <false/>
</dict>
```

### Layer 2: Phased Recovery Sequence

```python
# Phase 1: Screen unlock check (if locked, wait or unlock)
log("Phase 1: Screen unlock check")
check_screen_lock()

# Phase 2: Network settle (wait for connectivity)
log("Phase 2: Network settle")
time.sleep(3)

# Phase 3: Daemon recovery (restart required services)
log("Phase 3: Daemon recovery")
recover_daemons()
```

### Layer 3: Global Settings Persistence

Permission state survives restarts because it's filesystem-based:
```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

### Layer 4: KeepAlive on Critical Daemons

```xml
<key>KeepAlive</key>
<true/>
```

---

## 5. Evidence

### Recovery logs (successful):
```
[2026-03-23 20:06:31] === WAKE RECOVERY v3 STARTED ===
[2026-03-23 20:06:34] Phase 1: Screen unlock check
[2026-03-23 20:06:34] Screen unlock check completed
[2026-03-23 20:06:39] Phase 2: Network settle
[2026-03-23 20:06:43] Phase 3: Daemon recovery
[2026-03-23 20:06:43] Recovery complete. 5/5 daemons, 0 tasks pending, 0 started.
[2026-03-23 20:06:43] === WAKE RECOVERY v3 FINISHED ===
```

### Before:
- Manual intervention required after every restart
- Daemons dead until `launchctl load` manually run

### After:
- Automatic recovery in ~10 seconds
- All daemons running within 30s of wake

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| MCP dead after outage | SSE non-resumable (architectural) | Start new conversation |
| Daemons not running | No auto-recovery | wake_recovery + KeepAlive |
| Bypass uncertain | Session-based config | Use global settings.json |
| Network not ready | Race condition at boot | Phase 2 network settle (3-5s delay) |
| Screen locked | Can't interact | Phase 1 unlock check |

---

## 7. Verification Checklist

### Post-restart recovery sequence:

1. [ ] Wait 30 seconds after login
2. [ ] Check daemon count: `ps aux | grep python | grep madcore | wc -l`
3. [ ] Verify bypass: `grep defaultMode ~/.claude/settings.json`
4. [ ] Check recovery logs: `tail -20 ~/madcore/logs/wake/*.log`
5. [ ] Start new Claude.ai conversation (MCP will reconnect)
6. [ ] Verify MCP tools available in new conversation

---

## 8. What Still Does Not Work

- **MCP SSE connections cannot be resumed**: This is architectural. Existing Claude.ai conversations lose MCP access after restart. Must start new conversation.
- **Conversation context is lost**: Session history, task state, and context do not survive restart
- **Phase timing is heuristic**: 3-5 second network settle delay may be insufficient on slow networks

---

## 9. Security Boundary

Wake recovery runs automatically with system privileges.

Requirements:
- Recovery script is trusted and reviewed
- Screen unlock credentials secured in Keychain (if using auto-unlock)
- Daemon recovery only starts known, allowed services

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
