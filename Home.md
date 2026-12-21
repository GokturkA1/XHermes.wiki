<p align="center">
  🌐 <b>Language / Dil:</b> <b>English</b> | <a href="Home-TR">Türkçe</a>
</p>

# 🪽 XHermes Wiki

**XHermes** is an **Xposed / LSPosed / [Vector](https://github.com/JingMatrix/Vector) / [NPatch](https://github.com/7723mod/NPatch)** module for Android designed to intercept React Native (**Hermes**, **Static Hermes**, and **JSC**) JavaScript bundle loading, inject custom pre/post scripts, load native `.so` libraries and invoke them synchronously from Hermes via **Rust + `libffi` + JSI**, manage **Frida Gadget**, run a live **Hermes REPL**, and control everything remotely via **Web Studio**, **VS Code**, or **MCP**.

---

## 📚 Documentation Guide

| Page | Contents |
|---|---|
| **[⚡ Native `.so`, `JNI_OnLoad` & FFI / JSI](FFI-and-Native)** | Direct `JNI_OnLoad`, Rust + `libffi` FFI bridge (`libxhermes_ffi.so`), synchronous JSI `HostFunction`, mixed-type & 32-arg support, `xhermes_emit_event` event queue, and the complete `globalThis.__XHermes` API reference. |
| **[📦 `.xhermes` Bundle & Manifest Spec](Bundle-Manifest)** | Module packaging (`.xhermes` / `.zip`), `manifest.json` schema, user-configurable `options`, isolated `.so` directories (`SONAME` / `DT_NEEDED`), and CLI packager. |
| **[🌐 Remote Server, VS Code, REPL & MCP](Remote-and-Ecosystem)** | `XHermes-Remote-Server` (`npm i -g xhermes-remote-server`), Web Studio, QR pairing (`xhermes://pair`), Live Hermes REPL, VS Code extension, and 24-tool MCP server. |
| **[🛠️ Build, Rust/libffi & CI/CD](Build-and-CI)** | Cross-compiling Rust + `libffi` for all 4 Android ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`), Android SDK/NDK requirements, and fixed Release Keystore signing via GitHub Secrets. |

---

## 🚀 Quick Start

1. Download and install the latest `XHermes-v*-release.apk` (or `debug.apk`) from **[Releases](https://github.com/GokturkA1/XHermes/releases)**.
2. Enable XHermes in **[Vector](https://github.com/JingMatrix/Vector) / LSPosed** (rooted, LibXposed API `101` / `102`) or patch the target APK with **[NPatch](https://github.com/7723mod/NPatch)** (rootless, LibXposed API `101` / `102`), and add your target React Native app to scope.
   - Optionally include `net.gokturka.xhermes` in scope for self-scope activation status detection.
   - **Never** add the `android` system package to scope.
3. *(Optional)* Grant **Shizuku / Sui** permission for one-tap target app restarts (`apps.restart`) and live logcat streaming.
4. Configure scripts, `.so` libraries, `.xhermes` bundles, or **Frida Gadget** in XHermes and restart the target app.

---

## 📋 Requirements & Supported Platforms

- **Android:** Android 7.0 (API 24) and higher
- **Supported ABIs:** `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`
- **Xposed API:** LibXposed API `102` (`minApiVersion=101`, `targetApiVersion=102`) — **[Vector](https://github.com/JingMatrix/Vector)** / modern LSPosed (rooted) & **[NPatch](https://github.com/7723mod/NPatch)** (rootless)
- **React Native:** Legacy (`CatalystInstanceImpl`) and Bridgeless (`ReactInstance`); direct synchronous JSI (`ffiMode: "jsi"`) on modern RN (`0.84+`), automatic safe `loopback` FFI (`ffiMode: "loopback"`) on older RN (`0.71–0.83`).
