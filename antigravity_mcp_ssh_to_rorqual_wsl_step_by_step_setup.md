# Antigravity MCP SSH to Rorqual (via WSL) — Step‑by‑Step Guide

## Goal
Enable Antigravity agents to run SSH commands on **Rorqual** using an **MCP SSH server**, even though Rorqual requires **MFA**.

Key idea:
- Antigravity (Windows app) could not find `npx`.
- We made Antigravity launch the MCP server **inside WSL** via `wsl.exe`.
- Rorqual requires MFA (interactive), so we enabled **SSH multiplexing** to do MFA once, then reuse the authenticated connection for non‑interactive agent commands.

---

## 0) Starting point / symptoms
- SSH worked in your terminal, but you wanted Antigravity **agents** to connect via MCP.
- Antigravity MCP server config using `npx` failed with:
  - `Error: exec: "npx": executable file not found in %PATH%`
- In PowerShell:
  - `node` and `npx` were not installed (not recognized).

---

## 1) Decide where MCP should run
Because Antigravity is running on **Windows**, it couldn’t see WSL’s PATH by default.

We tested WSL interoperability from Windows:

```powershell
wsl.exe -e bash -lc "ssh -V"
```

This confirmed Windows can call WSL, and WSL has SSH.

Then we checked Node inside WSL and found it was missing:

```bash
node -v
npx -v
```

Output showed `command not found`.

---

## 2) Install Node.js + npm inside WSL (Ubuntu)
In WSL:

```bash
sudo apt update
sudo apt install -y nodejs npm
node -v
npx -v
```

If `npx` is still missing, install it explicitly:

```bash
sudo npm install -g npx
npx -v
```

---

## 3) Configure Antigravity MCP to launch via WSL
In Antigravity → **Manage MCP Servers** → **View raw config**, we set `mcp_config.json` to run the MCP server through WSL:

```json
{
  "mcpServers": {
    "mcp-ssh": {
      "command": "wsl.exe",
      "args": ["-e", "bash", "-lc", "npx -y @aiondadotcom/mcp-ssh"]
    }
  }
}
```

Notes:
- `wsl.exe ... bash -lc` ensures the command runs inside WSL.
- `-y` avoids interactive prompts when `npx` fetches/executes the package.

Restart Antigravity after editing the raw config.

---

## 4) Create a non-interactive (automation) SSH key

Because MCP agents are non-interactive, we need an SSH key **without a passphrase** so it can be used automatically.

### 4.1 Create an "automation" SSH key
On your local machine (inside WSL, since MCP runs there), run:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_compute_canada_robot
```

**Crucial:** when prompted for a passphrase, press **Enter twice** (leave it empty).

This creates:
- `~/.ssh/id_compute_canada_robot` (private key)
- `~/.ssh/id_compute_canada_robot.pub` (public key)

---

## 5) Upload the automation key to the Alliance (CCDB)
The public key must be registered with your Alliance account.

### 5.1 Copy the public key

```bash
cat ~/.ssh/id_compute_canada_robot.pub
```

Copy the full line of text.

### 5.2 Add the key in CCDB
1. Log in to **CCDB (Compute Canada Database)**.
2. Go to **SSH Keys**.
3. Click **Add New Key**.
4. Paste the public key text.
5. Give it a clear description, e.g. **"Antigravity Robot"**.

Once added, the cluster can accept this key for authentication.

---

## 6) Fix SSH authentication: correct key + MFA reality
Rorqual requires MFA (server banner confirms MFA is mandatory).

We discovered the correct key to avoid password prompts was:
- `~/.ssh/id_compute_canada_robot`

When we forced that key, SSH no longer asked for password (but still required MFA):

```bash
ssh -vvv -i ~/.ssh/id_compute_canada_robot mbhnzi@rorqual.alliancecan.ca
```

---

## 5) Make MFA workable for agents using SSH multiplexing
Agents/MCP are non‑interactive; they can’t type MFA codes. The workaround is:

1) Do MFA once in a **manual SSH session**.
2) Keep a master connection alive so subsequent commands reuse it.

### 5.1 Update WSL `~/.ssh/config`
Edit this file in WSL:

```bash
nano ~/.ssh/config
```

Add/update the Rorqual host block:

```sshconfig
Host rorqual
  HostName rorqual.alliancecan.ca
  User mbhnzi
  IdentityFile ~/.ssh/id_compute_canada_robot
  IdentitiesOnly yes

  # Multiplexing: do MFA once, reuse session
  ControlMaster auto
  ControlPersist 10h
  ControlPath ~/.ssh/cm-%r@%h:%p
```

Permissions (important):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_compute_canada_robot
chmod 644 ~/.ssh/id_compute_canada_robot.pub
```

### 5.2 Prime the master connection (MFA once)
In WSL:

```bash
ssh rorqual
```

Complete MFA, then exit:

```bash
exit
```

### 5.3 Confirm follow‑up commands are non‑interactive
Still in WSL:

```bash
ssh rorqual hostname
ssh rorqual whoami
```

Expected: runs **without** password/MFA prompts.

Optional: verify control sockets exist:

```bash
ls -l ~/.ssh/cm-*
```

---

## 6) Validate end‑to‑end from Windows (optional but useful)
From PowerShell, confirm the same no‑prompt behavior:

```powershell
wsl.exe -e bash -lc "ssh rorqual hostname"
```

If this prints the hostname without prompting, Antigravity MCP via WSL will usually work.

---

## 7) Final test inside Antigravity chat
Use the MCP SSH tool to run something simple:
- `hostname` on `rorqual`
- `whoami` on `rorqual`
- `ls -la ~` on `rorqual`

Result: ✅ It works.

---

## Troubleshooting quick notes
- If Antigravity says `npx not found`: Node/npm/npx not installed in the environment it is launching (Windows vs WSL). Our fix: run MCP via WSL and install Node inside WSL.
- If SSH prompts MFA every time: multiplexing not active or master connection not primed. Ensure `ControlMaster/ControlPersist/ControlPath` are set and you ran `ssh rorqual` once manually.
- If it prompts for password: wrong `IdentityFile` (use `id_compute_canada_robot`) or key not accepted.

---

## Minimal “working set” summary
1) WSL has `node` + `npx`.
2) Antigravity MCP runs via WSL:
   - `command: wsl.exe`
   - `args: bash -lc "npx -y @aiondadotcom/mcp-ssh"`
3) WSL SSH uses:
   - `IdentityFile ~/.ssh/id_compute_canada_robot`
   - multiplexing to reuse MFA-authenticated session.

