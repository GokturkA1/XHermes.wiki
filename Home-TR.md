<p align="center">
  🌐 <b>Dil / Language:</b> <a href="Home">English</a> | <b>Türkçe</b>
</p>

# 🪽 XHermes Wiki

**XHermes**, Android ortamında React Native (**Hermes**, **Static Hermes** ve **JSC**) tabanlı uygulamalarda JavaScript bundle yüklemesine müdahale etmek, harici betikler çalıştırmak, native `.so` kütüphaneleri enjekte edip senkron JSI / Rust + `libffi` üzerinden çağırmak, **Frida Gadget** yönetmek, canlı **Hermes REPL** çalıştırmak ve uzak yönetim (**Web Studio / VS Code / MCP**) sağlamak için geliştirilmiş bir **Xposed / LSPosed / [Vector](https://github.com/JingMatrix/Vector) / [NPatch](https://github.com/7723mod/NPatch)** modülüdür.

---

## 📚 Dokümantasyon Rehberi

| Sayfa | İçerik |
|---|---|
| **[⚡ Native `.so`, `JNI_OnLoad` & FFI / JSI](FFI-and-Native-TR)** | Doğrudan `JNI_OnLoad`, Rust + `libffi` FFI köprüsü (`libxhermes_ffi.so`), senkron JSI `HostFunction`, karışık tip & 32 argüman desteği, `xhermes_emit_event` olay kuyruğu ve `globalThis.__XHermes` tam API referansı. |
| **[📦 `.xhermes` Bundle & Manifest Şeması](Bundle-Manifest-TR)** | Modül paketleme (`.xhermes` / `.zip`), `manifest.json` alanları, `options` kullanıcı ayarları şeması, gömülü `.so` dizin izolasyonu (`SONAME` / `DT_NEEDED`) ve paketleyici CLI. |
| **[🌐 Uzak Sunucu, VS Code, REPL & MCP](Remote-and-Ecosystem-TR)** | `XHermes-Remote-Server` (`npm i -g xhermes-remote-server`), Web Studio, QR kod eşleştirme (`xhermes://pair`), Canlı Hermes REPL, VS Code eklentisi ve 24 araçlık MCP sunucusu. |
| **[🛠️ Derleme, Rust/libffi & CI/CD](Build-and-CI-TR)** | 4 Android ABI (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) için Rust + `libffi` çapraz derleme, Android SDK/NDK gereksinimleri ve GitHub Secrets ile sabit Release Keystore imzalama. |

---

## 🚀 Hızlı Kurulum

1. **[Releases](https://github.com/GokturkA1/XHermes/releases)** sayfasından güncel `XHermes-v*-release.apk` (veya `debug.apk`) dosyasını kurun.
2. **[Vector](https://github.com/JingMatrix/Vector) / LSPosed** (rootlu, LibXposed API `101` / `102`) üzerinden XHermes modülünü aktifleştirip hedef React Native uygulamasını kapsama ekleyin veya rootsuz kurulum için hedef APK'yı **[NPatch](https://github.com/7723mod/NPatch)** (LibXposed API `101` / `102`) ile yamalayın.
   - Self-scope aktiflik göstergesi için isteğe bağlı olarak `net.gokturka.xhermes` paketini de kapsamda tutabilirsiniz.
   - `android` sistem paketi **asla** kapsama eklenmemelidir.
3. *(Opsiyonel)* Tek tıkla hedef uygulama yeniden başlatma (`apps.restart`) ve canlı logcat akışı için **Shizuku / Sui** izni verin.
4. XHermes uygulamasından betiklerinizi, `.so` kütüphanelerinizi, `.xhermes` modül paketlerinizi veya **Frida Gadget** ayarlarınızı yapılandırıp hedef uygulamayı yeniden başlatın.

---

## 📋 Gereksinimler & Desteklenen Platformlar

- **Android:** Android 7.0 (API 24) ve üzeri
- **Desteklenen ABI'ler:** `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`
- **Xposed API:** LibXposed API `102` (`minApiVersion=101`, `targetApiVersion=102`) — **[Vector](https://github.com/JingMatrix/Vector)** / modern LSPosed (rootlu) ve **[NPatch](https://github.com/7723mod/NPatch)** (rootsuz)
- **Android 11+ Paket Görünürlüğü (`AppsFilter` / HMA):** Hedef uygulamalar `SettingsProvider`'a doğrudan erişemediğinde XHermes, yapılandırma ve `.so` aktarımı için LibXposed **`RemotePreferences` / `RemoteFile`** IPC'sine; canlı REPL ve hook kaydı için ise kimlik doğrulamalı **`127.0.0.1` loopback REPL broker** kanalına sorunsuz geçiş yapar.
- **React Native:** Legacy (`CatalystInstanceImpl`) ve Bridgeless (`ReactInstance`); RN `0.75–0.77` (`pre79`), `0.79–0.80`, `0.81`, `0.82–0.85` ve `0.86–0.89` için vendored 5 adaptörlü çoklu-ABI senkron JSI (`ffiMode: "jsi"`), eşleşmeyen/eski (`<=0.74`, `0.78` vb.) veya bilinmeyen gelecek RN sürümleri için otomatik güvenli `loopback` HTTP fallback (`ffiMode: "loopback"`).
