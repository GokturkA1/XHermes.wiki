<p align="center">
  🌐 <b>Dil / Language:</b> <a href="Build-and-CI">English</a> | <b>Türkçe</b>
</p>

# 🛠️ Kaynak Koddan Derleme, Rust/libffi & CI/CD

XHermes, React Native Android uygulaması + LibXposed API 102 modülü + **Rust (`xhermes_ffi_core`) + `libffi` + C++20 JSI** hibrit native kütüphanesinden (`libxhermes_ffi.so`) oluşur.

---

## 1. Yerel Derleme Gereksinimleri

- **Node.js:** `v22+`
- **JDK:** `17+`
- **Rust:** `stable` + 4 Android hedefi:
  ```bash
  rustup target add \
    aarch64-linux-android \
    armv7-linux-androideabi \
    i686-linux-android \
    x86_64-linux-android
  ```
- **Autotools (`libffi-sys` için):** `autoconf`, `automake`, `libtool`, `make`
- **Android SDK & NDK:**
  - `platforms;android-36`
  - `build-tools;36.0.0`
  - `cmake;3.22.1`
  - `ndk;27.1.12297006`

---

## 2. Derleme Komutları

```bash
# 1. JS bağımlılıklarını kur
npm install

# 2. Rust + libffi birim testlerini çalıştır
cargo test --manifest-path android/xhermes-ffi/rust/Cargo.toml

# 3. Rust + libffi çekirdeğini 4 Android ABI için çapraz derle
export ANDROID_NDK_HOME="${ANDROID_HOME}/ndk/27.1.12297006"
./android/xhermes-ffi/build-rust.sh

# 4. Debug & Release APK'ları derle
cd android
./gradlew assembleDebug assembleRelease
```

Derlenen APK konumları:
- `android/app/build/outputs/apk/debug/app-debug.apk`
- `android/app/build/outputs/apk/release/app-release.apk`

---

## 3. Native Kütüphane Mimarisi (`android/xhermes-ffi`)

- **`rust/` (`xhermes_ffi_core`):** `staticlib` olarak derlenir; `dlopen` handle önbelleği, `libffi` çağrı motoru, `serde_json` marshalling, `xhermes_emit_event` ring buffer ve JNI köprüsünü barındırır.
- **`src/main/cpp/jsi_shim.cpp`:** Yalnızca Hermes `facebook::jsi::Runtime` vtable bağlamasını yapar ve `dl_iterate_phdr` → `PT_DYNAMIC` → `DT_STRTAB` ile linker namespace bağımsız JSI ABI doğrulaması gerçekleştirir.
- **`src/main/cpp/xhermes_ffi.map`:** Linker `--version-script` ile yalnızca `Java_net_gokturka_xhermes_module_NativeFfiBridge_*` ve `xhermes_emit_event` sembollerini dışa aktararak hedef uygulamalardaki kütüphanelerle sembol çakışmasını engeller.

---

## 4. GitHub Actions CI/CD & Sabit Release Keystore

[android-build.yml](https://github.com/GokturkA1/XHermes/blob/main/.github/workflows/android-build.yml) her `main` push'unda ve `v*` etiketinde:
1. Rust + `libffi` birim testlerini çalıştırır (`cargo test`).
2. 4 Android ABI için `libxhermes_ffi_core.a` çapraz derler.
3. Debug ve Release APK'ları derler.
4. `llvm-nm` ve `llvm-readelf` ile 4 ABI'de `libxhermes_ffi.so` varlığını, 6 public sembolün dışa aktarıldığını ve `libjsi.so` bağımlılığı (`DT_NEEDED`) olmadığını doğrular.
5. `v*` etiketlerinde Debug ve Release APK'ları GitHub Release'e yükler.

### Sabit Release Keystore Secrets
Veri kaybetmeden üzerine güncelleme yapabilmek için aşağıdaki 4 GitHub Repository Secret tanımlanabilir (yoksa `debug.keystore` kullanılır):
- `RELEASE_KEYSTORE_BASE64`: `base64 -w 0 release.keystore`
- `RELEASE_KEYSTORE_PASSWORD`: Keystore parolası
- `RELEASE_KEY_ALIAS`: Key alias adı
- `RELEASE_KEY_PASSWORD`: Key parolası
