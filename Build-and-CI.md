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
- **`third_party/jsi/` (Vendored Multi-ABI JSI + Meta MIT `LICENSE`):** Self-contained minimal JSI headers and `.cpp` sources with **zero `node_modules/react-native` dependency**, decoupling XHermes's native FFI/JSI bridge from UI React Native upgrades.
- **`src/main/cpp/jsi_shim.cpp` & `jsi_adapter.cpp`:** Compiles **5 namespace-isolated C++20 JSI ABI adapters** (`pre79`: RN `0.75–0.77`, `79_80`: `0.79–0.80`, `81`: `0.81`, `82_85`: `0.82–0.85`, `86_89`: `0.86–0.89`) into `libxhermes_ffi.so`. At runtime, `dl_iterate_phdr` → `PT_DYNAMIC` → `DT_STRTAB` symbol probing selects the matching adapter (with positive-anchor validation for `pre79`); unmatched/older (`<=0.74`, `0.78`, etc.) or unknown future RN versions safely fall back to the loopback HTTP bridge.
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
