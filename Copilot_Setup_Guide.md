# Guide: Connecting GitHub Copilot to Antigravity IDE

This document outlines the steps taken on January 20, 2026, to successfully bridge GitHub Copilot with the Antigravity (agent-first) IDE on a Windows system.

---

## 1. Core Prerequisites
Antigravity requires a system-wide Node.js installation to handle the authentication handshake for third-party extensions.

* **Action:** Install **Node.js LTS** from [nodejs.org](https://nodejs.org).
* **Verification:** Run `node -v` in PowerShell. (Confirmed: `v24.13.0`).

## 2. Windows Environment Configuration
By default, Windows blocks the execution of local scripts like `npm`. You must lower this restriction for your user account.

* **Command:** ```powershell
    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
    ```

## 3. Installing the Auth Bridge
Since the IDE's internal "Sign In" popups are often blocked by the native Gemini agent, we use a global CLI tool to authenticate at the system level.

* **Command:** ```powershell
    npm install -g @github/copilot
    ```

## 4. The Handshake (Authentication)
* **Command:** Run `copilot` in the terminal.
* **Action:** When the interactive prompt appears, type `/login`.
* **External Step:** Copy the **8-digit code** provided. Go to `https://github.com/login/device` in your browser, paste the code, and authorize the connection.
* **Exit:** Once the browser confirms "Connected," press `Ctrl+C` in the terminal to close the setup tool.

## 5. IDE Optimization
To ensure Copilot suggestions (Ghost Text) appear without clashing with Antigravity's built-in Gemini AI:

1.  **Disable Native AI:** Go to **Settings (Ctrl+,)** > Search for **"Suggestions in editor"** > Uncheck the box under **Antigravity > Editor**.
2.  **Verify Account:** Click the **Profile Icon** (top-right). It should show your GitHub account as "Logged In."
3.  **Manage Trust:** Under the Profile Icon, select **"Manage Trusted Extensions"** and ensure **GitHub Copilot** is checked/allowed.

---

## 6. Verification Test
Create a new file (e.g., `test.py`) and type:
`def calculate_average(list_of_numbers):`

**Result:** Grey ghost text should appear automatically. Press **Tab** to accept the suggestion.
