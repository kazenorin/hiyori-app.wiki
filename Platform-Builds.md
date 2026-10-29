# Platform Builds

## Building the Android APK

### Debug APK

```bash
npx tauri android build --debug
```

Output: `src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk`

For a specific device architecture:

```bash
npx tauri android build --debug --target aarch64
```

### Signed release APK

The Gradle release signing configuration reads `src-tauri/gen/android/key.properties` when present. Supply your own keystore and the `storeFile`, `storePassword`, `keyAlias`, and `keyPassword` properties; do not assume a fresh checkout includes signing credentials or commit them to Git. Then:

```bash
npx tauri android build --target aarch64
```

APK output: `src-tauri/gen/android/app/build/outputs/apk/aarch64/release/app-aarch64-release.apk`

Install via File Manager or `adb install -r <path-to-apk>`.

## Cross-compiling the Windows executable from Linux

Add the Windows GNU target and install the MinGW-w64 cross-compiler:

```bash
rustup target add x86_64-pc-windows-gnu
sudo apt install -y gcc-mingw-w64-x86-64 nsis
```

Build the `.exe`:

```bash
npm run tauri build -- --target x86_64-pc-windows-gnu
```
