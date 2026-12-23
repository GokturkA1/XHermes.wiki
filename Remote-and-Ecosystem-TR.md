<p align="center">
  🌐 <b>Dil / Language:</b> <a href="Remote-and-Ecosystem">English</a> | <b>Türkçe</b>
</p>

# 🌐 Uzak Sunucu, VS Code Uzantısı, Canlı REPL & MCP

XHermes ekosistemi, JSON-RPC 2.0 over WebSocket tabanlı **XHMP v1** protokolü üzerinden Android cihazınızı bilgisayarınızla çift yönlü senkronize eder.

---

## 1. XHermes Remote Server (`xhermes-remote-server`)

Depo: [GokturkA1/XHermes-Remote-Server](https://github.com/GokturkA1/XHermes-Remote-Server)

### Kurulum (Global npm CLI)
```bash
npm install -g xhermes-remote-server
xhermes-server --port 9090 --token gizli-token
```

### Özellikler
- **Web Studio Arayüzü:** Sözdizimi renklendirmeli JS editörü, hedef uygulama yönetimi, `.so` yükleme ve ELF sembol inceleyici, `.xhermes` bundle detayları & `options` ayarları, Frida Gadget yönetimi.
- **QR Kod ile Tek Dokunuşta Eşleştirme (`xhermes://pair`):** Web Studio ayarlarında üretilen QR kodu Android XHermes içindeki **QR Tara** butonuyla okutarak sunucu adresi (yerel IP veya ngrok) ve Auth Token'ı otomatik kaydedebilirsiniz.
- **Canlı Hermes REPL & Boyutlandırılabilir Konsol:** Alt konsol çubuğundan hedef uygulamanın Hermes çalışma zamanında anlık JS ifadeleri (`globalThis.__XHermes`, `HermesInternal` vb.) çalıştırabilirsiniz.
  - *Android 11+ `AppsFilter` / HMA Dayanıklılığı:* Hedef uygulama `content://net.gokturka.xhermes.provider` adresine doğrudan erişemediğinde XHermes otomatik olarak ayar/kütüphane IPC'si için **LibXposed `RemotePreferences` / `RemoteFile`** kanalına, canlı REPL değerlendirme ve hook kaydı için ise **kimlik doğrulamalı `127.0.0.1` loopback REPL broker**'ına (`RemotePreferences` üzerinden paylaşılan rastgele port + token) geçerek kesintisiz çalışır.
- **Bundle Paketleyici CLI:**
  ```bash
  xhermes-server pack ./my-module-folder -o my-module.xhermes
  ```
- **HTTPS / WSS & ngrok Desteği:** İsteğe bağlı TLS sertifikası ve ngrok tünel uyumluluğu.

---

## 2. MCP (Model Context Protocol) Entegrasyonu

`XHermes-Remote-Server`, AI ajanlarının (Antigravity, Claude Desktop, Cursor vb.) doğrudan bağlı Android cihazdaki XHermes ile etkileşime geçebilmesi için **24 yerleşik MCP aracı** sunar:
- Uygulama listeleme, yapılandırma, etkinleştirme/devre dışı bırakma ve **uzaktan yeniden başlatma** (`xhermes_restart_app`)
- Pre/Post betik okuma/yazma, `.so` yükleme/sembol listeleme, `.xhermes` bundle kurulumu ve ayar yönetimi
- **Canlı logcat okuma** (`xhermes_get_logs`) ve **Canlı Hermes REPL değerlendirme** (`xhermes_eval`)
- Yedekleme / geri yükleme (Backup & Restore)

---

## 3. VS Code Uzantısı (`XHermes-VSCode`)

Depo: [GokturkA1/XHermes-VSCode](https://github.com/GokturkA1/XHermes-VSCode)

- `.vsix` paketleri doğrudan [XHermes-VSCode Releases](https://github.com/GokturkA1/XHermes-VSCode/releases) sayfasından indirilebilir.
- VS Code yan çubuğundan bağlı cihazları, uygulamaları, betikleri, `.so` kütüphanelerini (gömülü sembol listesi dahil) ve `.xhermes` modül paketlerini yönetin.
- `XHermes: Pack & Install Bundle from Folder` ile açık çalışma klasörünüzü tek komutla `.xhermes` paketine dönüştürüp telefona yükleyin.
- `XHermes: Evaluate JS in Target App` komutuyla VS Code içinden canlı Hermes REPL çalıştırın ve `XHermes Device Logs` çıktı kanalından canlı logları izleyin.
