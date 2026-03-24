# SSH Permission Inheritance Hardening

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0

---

## 1. Overview

This shard documents how to ensure Claude Code bypass permissions persist correctly across SSH sessions, preventing remote automation workflows from stalling on unexpected approval prompts.

The core issue is distinguishing between permission configuration persistence (which works via filesystem) and environment inheritance failure (which breaks across SSH boundaries).

---

## 2. Runtime Pain

SSH into machine, start Claude Code, permission prompts appear despite `~/.claude/settings.json` having `defaultMode: "bypassPermissions"`.

Observed symptoms:
- Remote Claude sessions behave differently than local terminal sessions
- Automation scripts using SSH to spawn Claude Code hang waiting for approval
- Inconsistent behavior between direct terminal and remote access
- Claude binary found but aliases/wrappers not resolved

---

## 3. Root Cause

**Multi-layer shell problem**: launchd → SSH → subprocess creates stacked non-login shells.

SSH uses non-login shell by default. Non-login shells do not source `.zshrc`, `.bash_profile`, or `.profile`. The environment is minimal.

This creates two distinct failure modes:

| Layer | What Fails | Why |
|-------|-----------|-----|
| Permission config | Does NOT fail | `~/.claude/settings.json` is filesystem-based |
| Environment/PATH | FAILS | Aliases, PATH additions, env vars not inherited |
| Wrapper scripts | FAILS | Depend on shell initialization |

Earlier iterations relied on shell mechanisms:
```bash
# This approach FAILED:
alias claude="~/madcore/bin/claude_terminal_hook.sh"  # Not inherited over SSH
export CLAUDE_BYPASS=1  # Not inherited over SSH
```

**Critical distinction**: Bypass mode may be correctly configured in `settings.json`, but Claude binary resolution via alias or PATH can still break automation if the shell environment is not initialized.

---

## 4. Hardening Pattern

### Primary fix: Filesystem-only configuration

Move ALL permission config to `~/.claude/settings.json`:
```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

Remove any alias-based Claude wrappers from shell config.

### Secondary fix: Login shell wrapper

For automation requiring full shell context:
```bash
ssh -t user@host "bash -l -c 'claude ...'"
```

### Mitigation comparison

| Approach | Pros | Cons |
|----------|------|------|
| settings.json only | Works everywhere, no shell dependency | Cannot use shell-based hooks |
| Login shell wrapper | Full environment available | Slower, more complex |
| Explicit env patching | Precise control | Brittle, hard to maintain |

**Recommended**: Use settings.json for permissions. Reserve login shell wrapper only when full environment is required for other reasons.

---

## 5. Evidence

### Shell config (disabled alias):
```bash
# Claude Code - Direct to homebrew (hook disabled - was causing conflicts)
# alias claude="~/madcore/bin/claude_terminal_hook.sh"  # DISABLED
unalias claude 2>/dev/null  # Clear any stale alias
```

### Working settings.json:
```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

### Verification command:
```bash
ssh localhost "cat ~/.claude/settings.json | grep defaultMode"
# Output: "defaultMode": "bypassPermissions"
```

---

## 6. Failure Table

| Symptom | Root Cause | Mitigation |
|---------|------------|------------|
| SSH prompts despite local bypass | Non-login shell, no .zshrc sourced | Use settings.json, not env vars |
| Alias not found over SSH | Aliases don't transfer across SSH | Remove alias dependency entirely |
| Wrapper script not executing | PATH not set in minimal shell | Avoid wrapper scripts for bypass |
| Claude binary not found | PATH incomplete | Use absolute path or login shell |

---

## 7. Verification Checklist

- [ ] `~/.claude/settings.json` contains `"defaultMode": "bypassPermissions"`
- [ ] No Claude aliases in `.zshrc` or `.bashrc`
- [ ] `ssh localhost "which claude"` returns valid path
- [ ] `ssh localhost "claude --version"` succeeds
- [ ] SSH session: Claude shows bypass indicator (red text)
- [ ] Remote automation script runs without approval prompts

---

## 8. What Still Does Not Work

- **Shell-dependent hooks**: Any automation relying on shell aliases or environment variables will fail over SSH unless login shell is forced
- **PATH-based wrappers**: Custom Claude wrappers that depend on PATH resolution are unreliable across SSH
- **Interactive SSH without TTY**: Some Claude features may not work without TTY allocation (`-t` flag)

---

## 9. Security Boundary

This pattern removes the need for shell-level bypass configuration.

Appropriate use:
- You control the remote machine
- SSH access is authenticated and secured
- You trust automation scripts running Claude

Not appropriate:
- Shared machines with untrusted users
- Automation scripts from untrusted sources

---

## 10. Signature

Author: Martin Angel (Marty Angel Diaz)
System: ADELOS / MADCORE
Artifact type: Runtime Hardening Skill Shard
Version: v1.0
