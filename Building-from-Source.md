# Building from source

Prerequisites: `rustup` (the toolchain is pinned in `rust-toolchain.toml`), a C/C++ toolchain, CMake, Ninja,
`pkg-config` and the Linux graphics and desktop-portal development headers. Skia is built from source the first time,
which takes a while and needs network access. Build on disk, not on a RAM-backed `/tmp`.

```sh
./dev.sh desktop     # development build: target/ui/<target>/debug/
./build.sh desktop   # optimized build:   target/ui/<target>/release/
./dev.sh android     # debuggable APK:    target/distribution/android/community/debug/app-community-debug.apk
./build.sh android   # unsigned release APKs and bundles
./check.sh           # the full verification gate
```

Run `peersus-ui` from the build folder; it starts the rest of Peersus when needed.

Android: SDK 36, Java 17, the NDK, `cargo-ndk` and the Rust targets of the ABI you build; set `ANDROID_HOME`,
`ANDROID_NDK_HOME` and `ANDROID_NDK`. `./dev.sh android` signs with Gradle's local debug key: for your own devices only.

None of these commands installs or publishes anything. Details: [development](https://github.com/axxa-dev/Peersus/blob/main/docs/development.md).
