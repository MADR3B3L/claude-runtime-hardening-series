# Orchestration Launch Consistency

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to ensure daemon-spawned and orchestrator-launched Claude Code instances inherit correct permission state and project context.

Key insight: Config-based bypass in `settings.json` is necessary but insufficient for daemon-spawned tasks. Working directory, project context, and spawn method all affect runtime behavior independently.

---

## 2. Runtime Pain

Daemon-spawned Claude Code instances running in wrong mode or wrong project context.

Observed symptoms:
- Supervisor spawning Claude but getting inconsistent permission states
- Some instances run in normal mode, some in bypass
- Wrong working directory causes project context confusion
- Crash-loop storms when supervisor fails repeatedly
- Dual spawner drift: worker spawner and MCP spawner behave differently

---

## 3. Root Cause

**Dual spawner drift**: Different code paths (worker spawner vs MCP spawner) produce different launch contexts even with identical configuration.

Four independent failure modes:

| Component | Problem |
|-----------|---------|
| PATH | launchd daemons have minimal PATH: `/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin` |
| WorkingDirectory | plist cwd affects shell but not Claude project context |
| Launch method | subprocess vs explicit flags produce different behavior |
| Crash handling | No throttling causes respawn storms that destabilize system |

**Working directory vs project context distinction**:
- `WorkingDirectory` in plist: Where the daemon's shell starts
- Claude project context: Where Claude looks for `.claude/` config and CLAUDE.md
- These are NOT automatically the same

Evidence from supervisor crash logs:
```
AttributeError: 'NoneType' object has no attribute 'poll'
```

---

## 4. Hardening Pattern

### Layer 1: Global settings.json

Ensures bypass regardless of launch method:
```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

### Layer 2: ThrottleInterval

Prevents crash-loop storms (does NOT fix underlying bugs, only stabilizes respawn):
```xml
<key>ThrottleInterval</key>
<integer>30</integer>
```

### Layer 3: Explicit WorkingDirectory

All plists must set this to match project root:
```xml
<key>WorkingDirectory</key>
<string>/Users/madcore/madcore</string>
```

### Layer 4: Session registration hooks

Register instances on startup AND resume:
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [{
          "type": "command",
          "command": "python3 /path/to/cc_session_start.py cc_demo_01"
        }]
      },
      {
        "matcher": "resume",
        "hooks": [{
          "type": "command",
          "command": "python3 /path/to/cc_session_start.py cc_demo_01"
        }]
      }
    ]
  }
}
```

### Complete hardened plist:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.madcore.supervisor</string>
    <key>ProgramArguments</key>
    <array>
        <string>/opt/homebrew/bin/python3</string>
        <string>/Users/madcore/madcore/soul/supervisor.py</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>ThrottleInterval</key>
    <integer>30</integer>
    <key>WorkingDirectory</key>
    <string>/Users/madcore/madcore</string>
    <key>Nice</key>
    <integer>5</integer>
</dict>
</plist>
```

---

## 5. Evidence

### Before:
- Supervisor crash loop (no ThrottleInterval)
- 0 autonomous task completions
- Child processes lost on restart

### After:
- Stable supervisor with 30s throttle
- 15+ autonomous task completions
- Instance registry tracks all workers

### Crash log (pre-fix):
```
AttributeError: 'NoneType' object has no attribute 'poll'
AttributeError: 'NoneType' object has no attribute 'poll'
AttributeError: 'NoneType' object has no attribute 'poll'
```

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| Crash-loop storm | No throttle interval | ThrottleInterval: 30 |
| Wrong project path | cwd not set in plist | Explicit WorkingDirectory |
| Mixed permission modes | Launch method variance | Global settings.json |
| Child state lost | Supervisor crash | ThrottleInterval + registry |
| Dual spawner drift | Different code paths | Normalize all spawners to same pattern |

---

## 7. Verification Checklist

- [ ] All plists have `WorkingDirectory` set correctly
- [ ] `ThrottleInterval` >= 30 on all KeepAlive daemons
- [ ] `cc_session_start.py` runs via SessionStart hook
- [ ] Instance registry shows correct states
- [ ] No crash-loop patterns in `launchd_err.log`
- [ ] All spawned instances show bypass indicator
- [ ] Worker spawner and MCP spawner use identical launch patterns

---

## 8. What Still Does Not Work

- **ThrottleInterval stabilizes respawn but does not fix supervisor logic bugs**: The underlying NoneType error required code fix, not just throttling
- **Dual spawner drift may recur**: If new spawn code paths are added without normalization
- **Project context is implicit**: Claude infers project from cwd, which may not match intent

---

## 9. Security Boundary

Daemon-spawned Claude instances run without interactive approval.

Requirements:
- Supervisor code is trusted and reviewed
- Task sources are validated before execution
- Working directory contains only intended projects
- Registry tracks all active instances

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
