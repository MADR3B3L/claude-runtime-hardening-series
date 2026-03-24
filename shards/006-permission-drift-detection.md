# Runtime Permission Drift Detection

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to verify Claude Code permission state and detect when bypass mode has silently drifted to a different configuration.

Key insight: Bypass validity depends on three independent layers. All three must be correct for bypass to function.

---

## 2. Runtime Pain

Permission state uncertainty:
- Assumed bypass was active but prompts appeared
- Claude started prompting unexpectedly mid-session
- No quick way to verify actual runtime state
- Enterprise policies silently overriding local config
- False confidence from correct settings.json but disabled bypass gate

---

## 3. Root Cause

**Three independent layers determine bypass validity**:

| Layer | File | Key | Required Value |
|-------|------|-----|----------------|
| 1. Local config | `~/.claude/settings.json` | `permissions.defaultMode` | `"bypassPermissions"` |
| 2. User state | `~/.claude.json` | `tengu_disable_bypass_permissions_mode` | `false` |
| 3. Server policy | Anthropic backend | Enterprise gate | Not blocking |

**False confidence scenario**: Local settings.json is correct, but Anthropic's `tengu_disable_bypass_permissions_mode` gate is set to `true` by enterprise policy. Bypass will not function despite correct local configuration.

**Runtime verification must be periodic, not one-time.** State can drift due to:
- Claude Code updates
- Enterprise policy changes
- Settings file corruption
- Session restore anomalies

---

## 4. Hardening Pattern

### Verification Script

```bash
#!/bin/bash
# verify_bypass.sh — Quick permission state check

echo "=== Claude Code Permission State ==="

# Layer 1: Check settings.json
SETTINGS="$HOME/.claude/settings.json"
if [ -f "$SETTINGS" ]; then
    if grep -q '"bypassPermissions"' "$SETTINGS"; then
        echo "[1] settings.json: BYPASS CONFIGURED ✓"
    else
        echo "[1] settings.json: BYPASS NOT CONFIGURED ✗"
    fi
else
    echo "[1] settings.json: FILE MISSING ✗"
fi

# Layer 2: Check kill switch
CLAUDE_JSON="$HOME/.claude.json"
if [ -f "$CLAUDE_JSON" ]; then
    if grep -q '"tengu_disable_bypass_permissions_mode": false' "$CLAUDE_JSON"; then
        echo "[2] Kill switch: OFF (bypass allowed) ✓"
    elif grep -q '"tengu_disable_bypass_permissions_mode": true' "$CLAUDE_JSON"; then
        echo "[2] Kill switch: ON (bypass BLOCKED) ✗"
    else
        echo "[2] Kill switch: NOT SET (default: allowed) ✓"
    fi
else
    echo "[2] User state: FILE NOT FOUND (first run?)"
fi

# Layer 3: Server policy (cannot check directly)
echo "[3] Server policy: Cannot verify locally — test behaviorally"

echo ""
echo "=== Behavioral Test ==="
echo "Run: claude -p \"echo test\" and observe if approval prompt appears"
```

### Visual Verification

- Press Shift+Tab to cycle modes
- Bypass mode shows **red text**: "Bypass Permissions"
- If you see "Accept Edits" or "Normal", bypass is NOT active

### Behavioral Verification

```bash
# If bypass is active, this runs without prompt
claude -p "Create a file called /tmp/bypass_test.txt with content 'test'"
```

If prompted for approval, bypass is not active regardless of config.

---

## 5. Evidence

### Config check output (working):
```
[1] settings.json: BYPASS CONFIGURED ✓
[2] Kill switch: OFF (bypass allowed) ✓
[3] Server policy: Cannot verify locally — test behaviorally
```

### Config check output (broken):
```
[1] settings.json: BYPASS CONFIGURED ✓
[2] Kill switch: ON (bypass BLOCKED) ✗
```

Note: Layer 1 is correct but Layer 2 blocks bypass.

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| Silent drift | No monitoring | Periodic verification script |
| Enterprise override | Server policy gate | Cannot override — contact admin |
| False confidence | Config correct but gate disabled | Check all three layers |
| Session restore drift | State not fully persisted | Re-verify after resume |

---

## 7. Verification Checklist

- [ ] Run: `grep defaultMode ~/.claude/settings.json` → shows `bypassPermissions`
- [ ] Run: `grep tengu_disable ~/.claude.json` → shows `false` or not present
- [ ] Shift+Tab shows "Bypass Permissions" (red text)
- [ ] Behavioral test: file edit runs without approval prompt
- [ ] Behavioral test: bash command runs without approval prompt

---

## 8. What Still Does Not Work

- **Server policy cannot be verified locally**: Enterprise gates are checked at runtime against Anthropic backend
- **Verification is point-in-time**: State can change after verification
- **No automated drift alerting**: Must run verification manually or on schedule

---

## 9. Security Boundary

This pattern is diagnostic only — it does not change state.

Safe to run anytime to verify configuration. No side effects.

**Enterprise policy override risk**: Organizations can disable bypass mode via server-side policy. Individual users cannot override this. If Layer 2 shows kill switch ON, contact IT/admin.

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
