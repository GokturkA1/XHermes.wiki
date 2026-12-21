<p align="center">
  🌐 <b>Language / Dil:</b> <b>English</b> | <a href="Build-and-CI-TR">Türkçe</a>
</p>

# 🛠️ Building from Source, Rust/libffi & CI/CD

XHermes combines a React Native Android app, a LibXposed API 102 module, and a **Rust (`xhermes_ffi_core`) + `libffi` + C++20 JSI** hybrid native library (`libxhermes_ffi.so`).

---

## 1. Local Build Requirements

- **Node.js:** `v22+`
- **JDK:** `17+`
- **Rust:** `stable` + all 4 Android targets:
  ```bash
  rustup target add \
    aarch64-linux-android \
    armv7-linux-androideabi \
    i686-linux-android \
    x86_64-linux-android
  ```
- **Autotools (for `libffi-sys`):** `autoconf`, `automake`, `libtool`, `make`
- **Android SDK & NDK:**
  - `platforms;android-36`
  - `build-tools;36.0.0`
  - `cmake;3.22.1`
  - `ndk;27.1.12297006`

---

## 2. Build Commands

```bash
# 1. Install JS dependencies
npm install

# 2. Run Rust + libffi unit tests
cargo test --manifest-path android/xhermes-ffi/rust/Cargo.toml

# 3. Cross-compile Rust + libffi core for all 4 Android ABIs
export ANDROID_NDK_HOME="${ANDROID_HOME}/ndk/27.1.12297006"
./android/xhermes-ffi/build-rust.sh

# 4. Build Debug & Release APKs
cd android
./gradlew assembleDebug assembleRelease
```

Output APKs:
- `android/app/build/outputs/apk/debug/app-debug.apk`
- `android/app/build/outputs/apk/release/app-release.apk`

---

## 3. Native Library Architecture (`android/xhermes-ffi`)

- **`rust/` (`xhermes_ffi_core`):** Built as a `staticlib`; owns the `dlopen` handle cache, `libffi` calling engine, `serde_json` marshalling, `xhermes_emit_event` ring buffer, and `jni` entrypoints.
- **`src/main/cpp/jsi_shim.cpp`:** Thin C++20 adapter for Hermes `facebook::jsi::Runtime` vtable calls, using `dl_iterate_phdr` → `PT_DYNAMIC` → `DT_STRTAB` for namespace-independent JSI ABI verification.
- **`src/main/cpp/xhermes_ffi.map`:** Linker `--version-script` exporting only `Java_net_gokturka_xhermes_module_NativeFfiBridge_*` and `xhermes_emit_event` to prevent symbol collisions inside target apps.

---

## 4. GitHub Actions CI/CD & Fixed Release Keystore

[android-build.yml](https://github.com/GokturkA1/XHermes/blob/main/.github/workflows/android-build.yml) runs on every push to `main` and every `v*` tag:
1. Runs Rust + `libffi` unit tests (`cargo test`).
2. Cross-compiles `libxhermes_ffi_core.a` for all 4 Android ABIs.
3. Builds Debug and Release APKs.
4. Verifies via `llvm-nm` and `llvm-readelf` that `libxhermes_ffi.so` is present in all 4 ABIs, exports all 6 public symbols, and has zero `DT_NEEDED` dependency on `libjsi.so`.
5. Uploads Debug and Release APKs to GitHub Releases on `v*` tags.

### Fixed Release Keystore Secrets
Configure these 4 Repository Secrets to sign Release APKs with a fixed keystore (otherwise CI falls back to `debug.keystore`):
- `RELEASE_KEYSTORE_BASE64`: `base64 -w 0 release.keystore`
- `RELEASE_KEYSTORE_PASSWORD`: Keystore password
- `RELEASE_KEY_ALIAS`: Key alias
- `RELEASE_KEY_PASSWORD`: Key password
