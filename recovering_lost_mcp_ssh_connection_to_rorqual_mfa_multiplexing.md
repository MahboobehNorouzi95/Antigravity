# Recovering a Lost MCP SSH Connection to Rorqual

## When you need this guide
You were able to connect and run commands on Rorqual via Antigravity MCP, but later see errors like:

> "I am still unable to connect to rorqual. It seems the SSH connection is persistently down."

This happens **even though nothing is misconfigured**.

---

## Why this happens (important context)
Rorqual enforces **mandatory MFA**.

To allow agents (which are non‑interactive) to work, we rely on:
- an **SSH master connection** created manually with MFA
- **SSH multiplexing** (`ControlMaster` / `ControlPersist`) to reuse that session

If the master connection dies, **agents cannot re‑authenticate on their own** and connectivity appears "persistently down".

Common causes:
- `ControlPersist` time expired
- Laptop sleep / hibernate
- WSL restart
- Network or VPN change
- Antigravity restart
- Login node reset on Rorqual

This is expected behavior, not a failure.

---

## Fast recovery procedure (2 minutes)

### Step 1 — Open WSL (not PowerShell)

```bash
wsl
```

All recovery must be done in the **same environment where MCP runs** (WSL).

---

### Step 2 — Remove stale SSH control sockets
Dead control sockets block reconnection.

```bash
rm -f ~/.ssh/cm-*
```

Optional sanity check:

```bash
ls ~/.ssh/cm-*
# should return: No such file or directory
```

---

### Step 3 — Re‑establish the master SSH connection (MFA once)

```bash
ssh rorqual
```

- Complete MFA
- Wait until you reach the shell prompt
- Exit cleanly:

```bash
exit
```

This recreates a fresh authenticated master connection.

---

### Step 4 — Verify non‑interactive SSH works again

```bash
ssh rorqual hostname
```

Expected result:
- Hostname prints immediately
- **No password or MFA prompt**

If this works, agents can work again.

---

### Step 5 — Restart MCP in Antigravity (recommended)

In Antigravity:
1. Go to **Manage MCP Servers**
2. Disable `mcp-ssh`
3. Re‑enable it

(or fully restart Antigravity)

This ensures the agent picks up the fresh SSH control socket.

---

## What to expect going forward

This recovery will be needed periodically. This is unavoidable with MFA.

You must re‑prime the SSH connection after:
- Laptop sleep
- WSL restart
- VPN change
- Long inactivity
- Antigravity restart

### Mental model
> **Agents only work while your SSH master connection is alive.**
> When it dies → manual MFA once → agents work again.

---

## Optional: Make sessions last longer
Increase persistence time in WSL `~/.ssh/config`:

```sshconfig
Host rorqual
  ControlMaster auto
  ControlPersist 24h
  ControlPath ~/.ssh/cm-%r@%h:%p
```

Then re‑prime once:

```bash
rm -f ~/.ssh/cm-*
ssh rorqual
exit
```

---

## Minimal rescue checklist (copy‑paste)

```bash
rm -f ~/.ssh/cm-*
ssh rorqual   # complete MFA
exit
ssh rorqual hostname
```

If the last command works, Antigravity agents will work again.

---

## When to escalate
If recovery fails immediately, check:
- `ls -l ~/.ssh/cm-*`
- Whether WSL restarted
- Whether SSH multiplexing is still enabled in `~/.ssh/config`

This almost always resolves the issue.

