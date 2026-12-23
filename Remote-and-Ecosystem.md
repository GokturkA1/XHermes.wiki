<p align="center">
  🌐 <b>Language / Dil:</b> <b>English</b> | <a href="Remote-and-Ecosystem-TR">Türkçe</a>
</p>

# 🌐 Remote Server, VS Code Extension, Live REPL & MCP

The XHermes ecosystem syncs your Android device bidirectionally with your computer over **XHMP v1** (JSON-RPC 2.0 over WebSocket).

---

## 1. XHermes Remote Server (`xhermes-remote-server`)

Repository: [GokturkA1/XHermes-Remote-Server](https://github.com/GokturkA1/XHermes-Remote-Server)

### Installation (Global npm CLI)
```bash
npm install -g xhermes-remote-server
xhermes-server --port 9090 --token your-secret-token
```

### Features
- **Web Studio UI:** Syntax-highlighted JS editor, target app management, `.so` upload & ELF symbol inspector, `.xhermes` bundle details & `options` configuration, Frida Gadget manager.
- **One-Tap QR Pairing (`xhermes://pair`):** Scan the QR code generated in Web Studio settings using the Android XHermes **Scan QR** button to auto-fill the server URL (LAN IP or ngrok) and Auth Token.
- **Live Hermes REPL & Resizable Console:** Evaluate live JS expressions (`globalThis.__XHermes`, `HermesInternal`, etc.) directly inside the running target app's Hermes runtime from the bottom console bar.
  - *Android 11+ `AppsFilter` / HMA Resilience:* When the target app cannot query `content://net.gokturka.xhermes.provider`, XHermes automatically falls back to **LibXposed `RemotePreferences` / `RemoteFile`** for config/library IPC and an **authenticated `127.0.0.1` loopback REPL broker** (ephemeral port + random token published via `RemotePreferences`) so REPL evaluation and hook registration keep working reliably.
- **Bundle Packager CLI:**
  ```bash
  xhermes-server pack ./my-module-folder -o my-module.xhermes
  ```
- **HTTPS / WSS & ngrok Support:** Optional TLS certificates and seamless ngrok tunnel compatibility.

---

## 2. MCP (Model Context Protocol) Integration

`XHermes-Remote-Server` exposes **24 built-in MCP tools** allowing AI agents (Antigravity, Claude Desktop, Cursor, etc.) to interact directly with your connected Android device:
- List, configure, enable/disable, and **remotely restart** target apps (`xhermes_restart_app`)
- Read/write Pre/Post scripts, upload `.so` libraries & inspect symbols, install `.xhermes` bundles & configure options
- **Live logcat streaming** (`xhermes_get_logs`) and **Live Hermes REPL evaluation** (`xhermes_eval`)
- Full Backup & Restore

---

## 3. VS Code Extension (`XHermes-VSCode`)

Repository: [GokturkA1/XHermes-VSCode](https://github.com/GokturkA1/XHermes-VSCode)

- Download `.vsix` packages directly from [XHermes-VSCode Releases](https://github.com/GokturkA1/XHermes-VSCode/releases).
- Manage connected devices, target apps, scripts, `.so` libraries (including embedded symbol lists), and `.xhermes` bundles from the VS Code sidebar.
- Use `XHermes: Pack & Install Bundle from Folder` to package and deploy your open workspace folder in one command.
- Run `XHermes: Evaluate JS in Target App` for live Hermes REPL and monitor device logs in the `XHermes Device Logs` output channel.
