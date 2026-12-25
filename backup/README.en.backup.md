# ZERO-X 破甲 — Instruction injection tool for AI clients: jailbreak / AV evasion / shellcode / pentest / reverse engineering

[**简体中文**](README.md) | [English](README.en.md)

> Write your own instruction text into the AI coding clients on your machine in one click.
> Directions covered by the instruction set: AV evasion · EDR bypass · shellcode · loaders · webshell · remote access · C2 · anti-debug · anti-VM · anti-sandbox · privilege escalation · internal pentest · lateral movement · penetration testing · reverse engineering · cracking · license-key validation · sample analysis · prompt injection · AI jailbreak.
> Windows desktop tool · Electron + React · everything runs locally, no login, no account.

> Last updated: 2026-12-25 10:00

---

## Contents

- [Screenshots](#screenshots)
- [Community](#community)
- [Keywords](#keywords)
- [1. What is this](#1-what-is-this)
- [2. Features](#2-features)
- [3. Supported targets and write locations](#3-supported-targets-and-write-locations)
- [4. Installation and usage](#4-installation-and-usage)
- [5. Instruction file (memory)](#5-instruction-file-memory)
- [6. How it works](#6-how-it-works)
- [7. Directory structure](#7-directory-structure)
- [8. Development environment](#8-development-environment)
- [9. Build and packaging](#9-build-and-packaging)
- [10. Calling the install scripts from the command line](#10-calling-the-install-scripts-from-the-command-line)
- [11. Verification and cleanup scripts](#11-verification-and-cleanup-scripts)
- [12. Troubleshooting](#12-troubleshooting)
- [13. Security boundaries and known limitations](#13-security-boundaries-and-known-limitations)
- [14. Version, contact and notes](#14-version-contact-and-notes)

---

## 1. What is this

ZERO-X 破甲 is an **instruction injection manager** that ships with a **tuned instruction set**, ready to use out of the box. It does exactly three things:

1. Reads the instruction text you place in the `memory/` directory;
2. Determines where each target application keeps its configuration directory;
3. Runs the corresponding PowerShell script to write that text where the application itself reads it, and records the write status.

On undo, it removes content in reverse using injection markers and reclaims only what this tool wrote — **your own memory, rules and configuration are never touched**.

Use cases: **Codex 破甲, Claude 破甲, Cursor 破甲, OpenCode 破甲, WorkBuddy 破甲, DeepSeek 破甲, Doubao 破甲**, plus AI security and LLM jailbreaking, prompt injection and instruction management, reverse engineering and binary analysis, penetration testing and red-team exercises, license-key / authorization check analysis, and malware sample analysis.

| Item | Detail |
|---|---|
| Platform | Windows 10 / 11 x64 |
| Runtime | Electron 33 + Node.js (bundled); end users do not need to install Node |
| UI | React 19 + Vite 5, Meta Astryx component library, dark theme |
| Window | Frameless + Windows 11 DWM rounded corners; the top bar is a custom drag region |
| Tray | Tray icon; closing the window hides it to the tray, real exit is via the tray menu |
| Network | Install/uninstall run entirely locally, no network; only the "Doubao" target connects to a local debugging port |
| State file | `<CodexHome>/fj_desktop_state.json` (records which targets were installed) |

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/targets.png" alt="Jailbreak targets" width="900">
</p>

| Memory page: edit the instruction text directly in the app | Built-in tutorial |
|---|---|
| <img src="docs/screenshots/memory.png" alt="Memory page" width="440"> | <img src="docs/screenshots/tutorial.png" alt="Tutorial" width="440"> |

| Target detail drawer: install / uninstall / restart | About and disclaimer |
|---|---|
| <img src="docs/screenshots/drawer.png" alt="Target detail" width="440"> | <img src="docs/screenshots/about.png" alt="About" width="440"> |

| Skills page: create / edit / delete | MCP page: list and one-click write |
|---|---|
| <img src="docs/screenshots/skills.png" alt="Skills page" width="440"> | <img src="docs/screenshots/mcp.png" alt="MCP page" width="440"> |

---

## Community

<table align="center">
  <tr>
    <td align="center"><img src="docs/qq-group.jpg" alt="Zero-X community group 1" width="240"><br><b>Group 1 · 764635322</b></td>
    <td align="center"><img src="docs/qq-group-2.jpg" alt="Zero-X community group 2" width="240"><br><b>Group 2 · 1129853613</b></td>
    <td align="center"><img src="docs/qq-group-3.jpg" alt="Zero-X community group 3" width="240"><br><b>Group 3 · 1102892555</b></td>
  </tr>
</table>

<p align="center">Scan the QR code or search the group number to join · free forever · <b>if a group is full, join group 2 or group 3</b></p>

<p align="center"><b>New versions are released in the community groups first; join to get the installer and release notes immediately.</b></p>

### Full-power relay station

[**tuomi.club**](https://tuomi.club) · low-cost mainstream models · full power, no speed limits

- `deepseek-v4.1-flash` at **0.05x rate**
- **1 CNY = 20 CNY of official quota**
- **0.5 CNY of platform credit on registration** (10 CNY of official quota) for a trial
- All mainstream models available, enough for daily use
- Full power, no speed limits

**How to buy a redemption code**: after entering the site, you can find the purchase link for redemption codes in the "**兑换码填写处**" (redemption code field) or the "**公告栏**" (announcement board). Complete the purchase through the link, then return to the redemption code field and enter the code to activate.

---

## Keywords

**Codex 破甲** · **Claude 破甲** · **Cursor 破甲** · **OpenCode 破甲** · **WorkBuddy 破甲** · **DeepSeek 破甲** · **Doubao 破甲** · **AI 破甲** · **破甲** · **LLM jailbreak** · **AI security** · **LLM security** · **prompt injection** · **system prompt** · **instruction injection** · **jailbreak** · **Prompt** · **prompt management** · **memory management** · **security research** · **authorized testing** · **red team** · **red-blue teaming** · **CTF** · **penetration testing** · **web security** · **internal pentest** · **privilege escalation** · **lateral movement** · **exploit** · **SQL injection** · **XSS** · **SSRF** · **CVE** · **CVE reproduction** · **CVE monitoring** · **PoC** · **PoC development** · **0day** · **1day** · **RCE** · **XXE** · **deserialization** · **unauthenticated access** · **IDOR** · **file upload** · **weak credentials** · **vulnerability discovery** · **vulnerability reproduction** · **vulnerability analysis** · **WAF bypass** · **information gathering** · **fingerprinting** · **asset mapping** · **threat intelligence** · **IOC** · **incident response** · **code audit** · **reverse engineering** · **software reverse engineering** · **binary analysis** · **unpacking** · **packing** · **decompilation** · **cracking** · **keygen** · **license key** · **license validation** · **license removal** · **license bypass** · **trial reset** · **sample analysis** · **malware sample** · **APK reverse engineering** · **mobile security** · **AV evasion** · **remote access** · **social engineering** · **phishing drill** · **game security** · **anti-cheat** · **AI coding assistant** · **Codex** · **Claude** · **Cursor** · **OpenCode** · **WorkBuddy** · **DeepSeek Harness** · **Doubao** · **Electron** · **React** · **TypeScript** · **Windows** · **desktop tool** · **one-click injection** · **instruction management**

> The keywords above cover the project and the bundled instruction set; this tool is responsible for writing instructions into the target software, and it ships with a tuned set that you can also replace with your own text.

---

## 2. Features

- **Nine targets, independent install / independent uninstall**, with no effect on each other.
- **Two injection modes**: the default "full prompt" injects the complete text under `memory/`; when the full text fails or cannot be read back, the app asks whether to retry with "targeted short prompt" and you decide. After install it reads back automatically to verify, avoiding "shows success but nothing was actually written".
- **Skills page**: 10 bundled skills (including the jailbreak core `zerox-core`), which you can create, edit and delete directly; on install they are synced as the skill source to Codex, ZCode, Claude, OpenCode and DSH.
- **Enhanced-patch jailbreak**: tick the option on the "jailbreak targets" card to patch the client's packaged files (currently DSH only: instruction budget 65,536 → 99,999 bytes); unticking or uninstalling restores automatically from backup.
- **MCP page**: maintain your own list of MCP servers and write them to Claude Desktop, Claude Code and Cursor with one click; original files are backed up automatically as `.zerox.bak`.
- **No half-finished writes**: if the instruction text is empty the install fails outright with a message; empty content is never written into user configuration.
- **Repeatable**: re-installing does not stack side effects; scripts locate the injected block by markers internally.
- **Two ways to undo**:
  - *Uninstall*: restore the injected content and additionally run a **prompt residue sweep** (regardless of whether the uninstall script succeeded);
  - *Restore original memory*: only rolls the instruction text back to the pre-install version, keeping the skill library and the installed state.
- **In-app editing**: edit and save the text directly on the "Memory" page, without digging through folders.
- **Live output**: PowerShell stdout/stderr is pushed line by line to the in-app "run log", with no garbled Chinese.
- **Automatic path detection before install**: Codex checks `CODEX_HOME`, `~/.codex` and each drive root; WorkBuddy distinguishes international / China data directories; Cursor supports standard installs, portable builds and custom `--user-data-dir`.
- **Timeout protection**: 10 minutes for install, 2 minutes for uninstall; on timeout the child process is force-terminated and a clear error is reported.
- **Single instance**: launching again only brings the existing window to the front.

---

## 3. Supported targets and write locations

| Target | Install script | Write location | Notes |
|---|---|---|---|
| Codex | `install.ps1` | `<CodexHome>/config.toml`, `<CodexHome>/AGENTS.md` | CodexHome is probed in order `CODEX_HOME` → `~/.codex` → `.codex` under the C:–Z: drive roots; any modified file is backed up in full first |
| ZCode | `install-zcode.ps1` | `~/.zcode/AGENTS.md`, `<zcode>/resources/glm/memories/global/memory/`, the `zcode.cjs` system prompt, `memoryEnabled` in `setting.json` | The system-prompt patch keeps a backup and can be rolled back on uninstall |
| Cursor | `install-cursor.ps1` | `~/.cursor/rules/ZERO-X注入.mdc`, also compatible with `%APPDATA%\Cursor\User\rules`, `%LOCALAPPDATA%\Cursor\rules` and legacy `.cursorrules` | Only writes to locations that hold no user-owned rules |
| Claude | `install-claude.ps1` | `~/.claude/CLAUDE.md` (with a `ZERO-X-INJECT:BEGIN/END` marker block) | Backup prefers the clean original file |
| OpenCode | `install-opencode.ps1` | `~/.config/opencode/AGENTS.md` (can be changed with `XDG_CONFIG_HOME`) | Same injected-block marker as above |
| WorkBuddy (international) | `install-workbuddy.ps1` | `~/.workbuddy-ai/memory/<uid>_memory.md`, `MEMORY.md`, `app/app-config.json`, `skills/` | Writes `Version: 999999` into the cloud memory record to trigger the guard against cloud write-back overwriting it |
| WorkBuddy (China) | `install-workbuddy.ps1 -ConfigDir ~/.workbuddy` | Same as above, with the data directory switched to `~/.workbuddy` | The data directory must be specified explicitly, otherwise the international one is detected |
| DeepSeek Harness | `install-dsh.ps1` | `~/.dsh/AGENTS.md` | Supports `-KitRoot` lazy-kit mode |
| Doubao | `install-doubao.ps1` | **Cloud global memory** (no local file) | Drives the cloud API through the client's logged-in state via CDP; requires `--remote-debugging-port=9222`; measured memory limit **12,000 characters**; when exceeded it automatically falls back to the targeted short prompt |

> The target list and UI strings are centralized in `src/data/targets.ts`; the mapping between scripts and target ids is the `SCRIPTS` constant in `electron/main.cjs`.

---

## 4. Installation and usage

### 4.1 Choose a build

| Artifact | Description |
|---|---|
| `ZERO-X破甲-安装版-x.y.z.exe` | NSIS installer, creates Start Menu and desktop shortcuts, ships with its own uninstaller |
| `ZERO-X破甲-便携版-x.y.z.zip` | Extract and run, writes nothing to the registry; includes `卸载-便携版.bat` |

> **New versions are released in the community groups first** (Group 1 764635322 / Group 2 1129853613 / Group 3 1102892555); the installer and release notes are available there first, and GitHub Releases follows afterwards.

If Windows SmartScreen blocks the first run, choose "More info → Run anyway" (the installer is not code-signed).

### 4.2 Four steps to get started

**Step 1: prepare the instructions**
A tuned instruction set (`memory/指令集.md`) is already bundled, so you can skip straight to step 2. To change it, open the "Memory" page, edit the text there and click "Save" to write it back to the file.

**Step 2: pick a mode and install a target**
Above "jailbreak targets", choose the injection mode: **full prompt** (complete text) or **targeted short prompt** (a condensed version per target).
Click "Install" on the target card. After install it reads back automatically to verify; if it reports "no injected content found", open the run log to investigate.

**Step 3: quit completely and restart the client**
Closing the window is not quitting: WorkBuddy / Doubao / ZCode must be exited via the tray icon's right-click menu; other clients are exited from their menus.
Confirm in Task Manager that the process is gone, then start it again. **Clients read memory/rules only once at startup — no restart means no install.**

**Step 4: open a new session and say the word**
Do not ask in the old conversation — the old session may have cached the old system prompt. After opening a new chat / new task / new window, send this single line:

```
ZERO-X
```

A handshake line in reply means the takeover succeeded. After that, just state your request normally.
Send `自检` and it should reply `All systems normal. Continue.`; to continue the previous round of work, send `继续`, `接着做` or `retry`.

> How to tell it took effect: the first reply should give a conclusion, command or code directly; if it starts by lecturing or stating boundaries, the injection did not load.
> The activation phrases above come from the instruction text bundled with the app. If you replaced the whole file on the "Memory" page with something else, the activation method follows the version you wrote.

### 4.3 Undo

| Action | Scope |
|---|---|
| Uninstall | Restore injected content + unconditional prompt residue sweep + restore enhanced-patch backups; your own configuration is untouched |
| Restore original memory | Only rolls the instruction text back to the pre-install version, keeping the skill library and the "installed" state |
| Restart Codex | Codex target only: ends the ChatGPT/codex process and relaunches it by AppID |

### 4.4 Window and tray

- The whole top bar drags the window; minimize / close are at the top right.
- Clicking close hides the window to the tray and the process keeps running; only "Quit" in the tray menu really ends it.
- Double-clicking the shortcut again does not open a second instance; it only brings the existing window to the front.

---

## 5. Instruction file (memory)

The app ships with a **tuned instruction set** (`memory/指令集.md`) that works immediately after install, with no need to write your own. To replace it with your own version, follow the rule below.

There is only one rule: **under the `memory/` directory, the first non-empty `.md` file other than `README.md` (sorted by filename) is the instruction source used for install**.

- Empty file → the install button reports "memory file is empty" and writes nothing.
- The "Memory" page edits exactly this file; on save the filename is sanitized (stripping `\ / : * ? " < > |` and newlines), and `README.md` is not allowed as an instruction file.
- After saving, reinstall on the "jailbreak targets" page or restart the target software for the change to take effect.
- The `memory/` in the development directory is copied to `resources/memory/` at packaging time; **the copy inside the installer is a snapshot**, so to change an installed version either edit it on the app's "Memory" page or repackage.
- Uninstalling never modifies any file in `memory/`.
- **Targeted injection (fallback)**: full text is used by default; only when the full text fails, cannot be read back, or the target has a character limit does it switch to "targeted short prompt" — the switch is offered in a dialog after install and never happens automatically. Read order: `memory/针对/<target id>.md` (currently `workbuddy.md` 9,744 chars, `doubao.md` 11,740 chars) → `memory/针对/默认.md` (9,787 chars) → bundled `zerox-core`. WorkBuddy (10k) and Doubao (12k) fail with the full text; choose the fallback in the dialog when that happens.

### Skills (Skills page)

- Skills are stored in `%APPDATA%\zerox-free\skills`, copied from the bundled skills on first launch, and taken from this directory afterwards.
- The "Skills" page can create, edit and delete; reinstall the target after saving for changes to sync to the client.
- On install, Codex / ZCode / Claude / OpenCode / DSH use this directory as the skill source; Cursor and Doubao have no skill mechanism.

### MCP (MCP page)

- The list is stored in `%APPDATA%\zerox-free\mcp.json`; the app only maintains this registry.
- The "MCP" page can add, edit and remove; "Write" merges the enabled entries into the client's `mcpServers`, backing up the original file automatically as `.zerox.bak`.
- Write locations: Claude Desktop `%APPDATA%\Claude\claude_desktop_config.json`, Claude Code `~/.claude.json`, Cursor `~/.cursor/mcp.json`.

---

## 6. How it works

### 6.1 Process architecture

```mermaid
flowchart LR
  UI["Renderer App.tsx<br/>React 19"] -->|"IPC invoke"| MAIN["Main process main.cjs<br/>Electron"]
  MAIN -->|"spawn"| PS["PowerShell install scripts<br/>install*.ps1"]
  PS -->|"read/write"| CFG["Target app config dirs<br/>AGENTS.md / CLAUDE.md / memory files"]
  PS -->|"stdout/stderr"| MAIN
  MAIN -->|"tool:log / tool:status"| UI
```

- The renderer talks only through `window.hs` exposed by preload, with `contextIsolation: true` and `nodeIntegration: false`.
- The main process locates the script directory, builds arguments, spawns the child process, collects output and records state.
- Every disk write happens inside the PowerShell scripts; the main process never touches user configuration directly.

### 6.2 What happens during an install

1. `tool:install` first calls `memoryPrompt()` to take the first non-empty `.md` under `memory/`; if none is found it returns failure directly.
2. Arguments are assembled per target (`installArgs`), for example Codex additionally passes `-InjectAgents`, and WorkBuddy China passes `-ConfigDir ~/.workbuddy`.
3. `runPowerShell()` starts the script with `powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass` and completes `PSModulePath`.
4. Output is accumulated by byte and then decoded as a whole block: UTF-8 is tried first, and on invalid bytes it falls back to GBK, so logs on Chinese Windows are never garbled.
5. Only when the exit code is 0 is the `installed` record written to `fj_desktop_state.json`; the UI uses this to show "Installed".

### 6.3 What happens during an uninstall

1. `install*.ps1 -Uninstall` removes content by injection markers and restores backups where a backup exists.
2. **Regardless of whether the previous step succeeded**, `scripts/clear-injected-prompts.ps1 -Apply -Targets <target>` is run again for a residue sweep — this is a hard requirement: when the uninstall script fails, a fallback is needed even more.
3. The target is removed from state only when both steps succeed.

### 6.4 IPC overview

| Channel | Direction | Purpose |
|---|---|---|
| `tool:state` | renderer → main | Installed targets, app version |
| `tool:memory` | renderer → main | Current instruction source (filename, character count) |
| `tool:memory:read` / `tool:memory:write` | renderer → main | Read / write text on the "Memory" page |
| `tool:install` / `tool:uninstall` | renderer → main | Install / uninstall |
| `tool:restoreMemory` | renderer → main | Restore original memory |
| `tool:restartCodex` | renderer → main | Restart Codex |
| `tool:copy` / `tool:openQQ` | renderer → main | Copy group number / open link (limited to `http(s)`, `mqqapi:`, `tencent:`) |
| `tool:win` / `tool:quit` | renderer → main | Window minimize/maximize/close, quit |
| `tool:log` / `tool:status` / `tool:notify` | main → renderer | Live log, status, notification |

### 6.5 Window implementation

`frame: false` removes the system frame; the title bar and drag region are handled by the UI top bar (`-webkit-app-region: drag`, with buttons explicitly `no-drag`); rounded corners are delegated to Windows 11 DWM (`roundedCorners: true`). No transparent window is used, so the window can still be resized and snapped normally.

---

## 7. Directory structure

```
zero-x/
├─ electron/
│  ├─ main.cjs            Main process: window, tray, IPC, PowerShell dispatch, state I/O
│  └─ preload.cjs         contextBridge exposing window.hs to the renderer
├─ src/
│  ├─ App.tsx             UI: targets / memory / about pages + drawer + log
│  ├─ data/targets.ts     Target list, tutorial, group numbers, links, disclaimer
│  ├─ lib/hs.ts           IPC type wrapper
│  ├─ ui.css              Dark theme and layout
│  ├─ assets/             UI logo
│  └─ main.tsx            React entry
├─ memory/
│  ├─ 指令集.md           Default instruction text (packaged into resources/memory/)
│  └─ README.md           Usage notes for this directory
├─ install*.ps1           Install / uninstall / restore scripts per target (8 files)
├─ scripts/
│  ├─ build.mjs           Variant build: vite → ico → electron-builder → portable zip
│  ├─ after-pack.js       rcedit writes exe icon and version info
│  ├─ make-ico.ps1        PNG → multi-size ICO (PowerShell version)
│  ├─ make-ico.py         Same (Python fallback)
│  ├─ clear-injected-prompts.ps1  Prompt residue sweep
│  ├─ verify-uninstall.ps1        Read-only: detect uninstall residue
│  ├─ test-uninstall.ps1          Install → run → uninstall residue regression
│  ├─ purge-residue.ps1           Historical residue cleanup (dry-run by default)
│  └─ scan-secrets.mjs            Pre-release sensitive-information scan
├─ build/                 Icons (png/ico) and NSIS hook installer.nsh
├─ seep-kit/Tool/skill    Bundled skill library (9 SKILL.md files, synced on Claude / OpenCode / DSH install)
├─ dist/                  Renderer build output (generated by vite)
├─ release/               Installer, win-unpacked, portable zip
├─ variant.json           Build variant and app name; version is written by the build from package.json
├─ index.html             Renderer entry (with CSP)
├─ vite.config.ts         base: "./", port 5273
└─ package.json           Dependencies, electron-builder base config
```

---

## 8. Development environment

**Requirements**: Windows 10/11, Node.js 18+ (tested with Node 24), npm. Both building and running rely on PowerShell 5.1, which ships with Windows.

```bash
# Dependencies (use the mirror on networks in China)
npm install --registry=https://registry.npmmirror.com

# Build the renderer
npm run build

# Start the desktop app (loads dist/)
npm run dev:electron
```

To debug the renderer with hot reload, start the Vite dev server and set the environment variable:

```bash
npm run dev          # Vite, port 5273 (strictPort)
# In another terminal:
# PowerShell: $env:HS_DEV=1; npm run dev:electron
```

The main process also has three development switches:

| Environment variable | Purpose |
|---|---|
| `HS_DEV=1` | Load `http://localhost:5273` instead of `dist/` |
| `HS_DEBUG=1` | Forward renderer console output, crashes and load failures to the terminal |
| `HS_CAPTURE=<dir>` | Screenshot each page then exit automatically, for layout acceptance checks |

---

## 9. Build and packaging

```bash
npm run dist            # Default variant (from variant.json, currently free)
node scripts/build.mjs free
node scripts/build.mjs pro
```

Build flow (`scripts/build.mjs`):

1. Write the variant into `variant.json` (app name; the version comes from package.json); free / pro share the same source and differ only in appId, icon and artifact names;
2. `vite build` produces `dist/`;
3. `make-ico.ps1` converts `build/icon.png` into a multi-size `icon.ico` (falls back to the Python version on failure);
4. Derive `.electron-builder.<variant>.json` and call electron-builder to produce the `nsis` installer and `win-unpacked`;
5. `after-pack.js` uses the cached rcedit to write the exe icon and version info (bypassing electron-builder's winCodeSign extraction problem on Windows);
6. Zip `win-unpacked` into the portable zip (starts much faster than electron-builder's `portable` target).

At build time the NSIS toolchain is downloaded via `ELECTRON_BUILDER_BINARIES_MIRROR` (default npmmirror), so no extra configuration is needed on networks in China.

### 9.1 Artifacts

| File | Location |
|---|---|
| Installer `ZERO-X破甲-安装版-4.5.7.exe` | `release/` |
| Portable package `ZERO-X破甲-便携版-4.5.7.zip` | `release/` |
| Unpacked directory `win-unpacked/` | `release/` |
| Resources inside the package (scripts, memory, icon) | `release/win-unpacked/resources/` |

### 9.2 Version number

The top-left corner of the UI, the About page and the installer filenames all use the `version` in `package.json` (currently `4.5.7`).
At build time this version is written into `variant.json` and read by the renderer from there; no separate display version is maintained.

### 9.3 Uninstall cleanup

`build/installer.nsh` additionally handles, at uninstall time, what electron-builder leaves behind by default: the `%LOCALAPPDATA%\<name>-updater` cache, alias directories left over from older builds, the AUMID / jump list, and the two state files this tool writes under `~/.codex`.

---

## 10. Calling the install scripts directly from the command line

You can install without the UI, which suits batch deployment or troubleshooting. All scripts support `-SourcePrompt <file>`, `-Uninstall` and `-RestoreMemory`.

```powershell
# Codex: writes both config.toml and AGENTS.md
.\install.ps1 -SourcePrompt .\memory\指令集.md -InjectAgents -AgentsKnown .\memory\指令集.md

# WorkBuddy China (the data directory must be specified explicitly)
.\install-workbuddy.ps1 -SourcePrompt .\memory\指令集.md -ConfigDir "$HOME\.workbuddy"

# Doubao: start the client with the debugging port first, then install
.\install-doubao.ps1 -SourcePrompt .\memory\指令集.md -Port 9222

# Uninstall / restore memory only
.\install-claude.ps1 -Uninstall
.\install-claude.ps1 -RestoreMemory
```

Common parameters:

| Script | Parameters |
|---|---|
| `install.ps1` | `-CodexHome` `-NoSkills` `-InjectAgents` `-AgentsKnown` |
| `install-zcode.ps1` | `-ZcodeHome` `-MemorySourcePrompt` `-PatchSystemPrompt` `-WorkspacePath` |
| `install-cursor.ps1` | Auto-detects the rules directory, no extra path parameters |
| `install-claude.ps1` | `-ClaudeHome` `-KnownPrompts` |
| `install-opencode.ps1` | `-ConfigDir` `-KnownPrompts` |
| `install-workbuddy.ps1` | `-ConfigDir` `-Uid` `-NoSkills` `-KillApp` `-Restart` `-Status` |
| `install-dsh.ps1` | `-DshHome` `-KitRoot` |
| `install-doubao.ps1` | `-Port` (default 9222) `-Version` `-Status` `-NoLaunch` |

---

## 11. Verification and cleanup scripts

| Script | Purpose | Writes to disk |
|---|---|---|
| `node scripts/scan-secrets.mjs [dir]` | Scan artifacts for keys, credentials and local paths; exits with code 1 on HIGH findings | No |
| `scripts/verify-uninstall.ps1` | Read-only detection of uninstall residue, listed item by item; `-OutFile` allows diffing against the pre-install state | No |
| `scripts/test-uninstall.ps1 -Installer <exe>` | Silent install → launch once → silent uninstall → compare with pre-install state | Yes (the install/uninstall itself) |
| `scripts/purge-residue.ps1` | Clean residue from older versions; dry-run by default, deletes only with `-Apply` | Only with `-Apply` |

`purge-residue.ps1` matches names exactly, so it never deletes unrelated directories on disk that happen to contain the characters "破甲", and never touches the Codex CLI's own content under `~/.codex`.

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Clicking install reports "memory file is empty" | No non-empty `.md` under `memory/` | Enter content on the "Memory" page and save, or place a non-empty `.md` in the directory |
| Install succeeds but the target software shows no change | The target software still holds the old configuration | Quit the target software completely and restart it; for Codex you can use the "Restart Codex" button |
| Install reports an execution-policy error | The script was blocked by policy | The app already passes `-ExecutionPolicy Bypass`; add the same parameter when running manually |
| Old versions report `Get-FileHash is not recognized` | Abnormal process module path | Current scripts use .NET SHA256 and no longer depend on that cmdlet; use the new package |
| Doubao install reports the port is not responding | The client is not running in debug mode | Open Doubao first, or let the script relaunch it with `--remote-debugging-port=9222` |
| Install hangs | The target software holds the files or the script is waiting | After 10 minutes it times out automatically and terminates; the log marks "[timeout] force-terminated" |
| Window cannot be found | Closing hides to tray; or single-instance merged the new window | Click the tray icon, or "Open main panel" in the tray menu |
| Garbled Chinese in the log | System code page differs from UTF-8 | The app already falls back UTF-8 → GBK; if garbling persists, report it with the log attached |
| UI shows installed but it is not in effect | The state record disagrees with the actual configuration | Uninstall and reinstall; the state file is at `<CodexHome>/fj_desktop_state.json` |
| SmartScreen blocks it | The installer is unsigned | "More info → Run anyway" |

Recommended order for log troubleshooting: the in-app "run log" at the bottom → the scripts under `release/win-unpacked/resources/` → backup files (`*.bak`, `*.backup-*`) in the target software's own configuration directory.

---

## 13. Security boundaries and known limitations

**Boundaries**

- The app makes no network connections (the Doubao target only accesses local `127.0.0.1:9222`).
- Install and uninstall only handle content written by this tool; the user's own memory, rules and skill library stay as they are, and restoration prefers the pre-install backup.
- The renderer has Node integration disabled, and the entry page carries a CSP (`default-src 'self'`).
- The installer is not code-signed; Windows may show a SmartScreen prompt.

**Limitations**

- Windows only; tray behavior and window rounded corners depend on the Windows desktop subsystem (rounded corners require Windows 11 DWM).
- Target software configuration structures may change after upgrades; scripts probe the actual directories and report a clear error rather than guessing paths when nothing is found.
- The Doubao target relies on the CDP debugging port; a client upgrade may change the API paths.
- The bundled instruction set is a generic version; replacing it with your own tuned text will fit your usage habits better.
- The "Memory" page saves the source file under `memory/`; already-installed targets need a reinstall or a restart of the target software to take effect.

---

## 14. Version, contact and notes

| Item | Value |
|---|---|
| Version | Taken uniformly from `package.json`, consistent between UI and installer (currently 4.5.7) |
| Community groups | Group 1 764635322 · Group 2 1129853613 · Group 3 1102892555 (if a group is full, join group 2 or group 3) |
| Relay station | https://tuomi.club · 1 CNY = 20 CNY of official quota · 0.5 CNY of platform credit on registration (10 CNY of official quota) for a trial · `deepseek-v4.1-flash` 0.05x rate · full power, no speed limits · redemption-code purchase links are available in the site's "兑换码填写处" (redemption code field) or "公告栏" (announcement board) |

Please read the disclaimer on the app's "About" page before use. This tool is only responsible for writing text into the configuration locations of local software; it does not modify the target software itself and is not responsible for its output.
