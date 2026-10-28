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

The release keystore and Gradle signing config are already set up. Ensure `src-tauri/gen/android/key.properties` points to your keystore, then:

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
