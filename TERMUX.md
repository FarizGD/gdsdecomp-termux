# Native Termux build (experimental)

This project is being adapted to produce a **native Android/Bionic ARM64 executable**. The intended result runs directly from the Termux shell. It does not use Debian, PRoot, a chroot, or root access.

## Build status

The native workflow is experimental. It cross-compiles the Godot linuxbsd headless CLI using the Android NDK toolchain, targeting AArch64 and Android API 24. This is deliberately different from Godot's normal Android application build, which produces Android application libraries rather than a shell executable.

A build artifact is published only after the workflow verifies:
- ELF machine type is AArch64.
- ELF interpreter is Android's /system/bin/linker64.
- No glibc symbol-version requirements are present.

These checks do **not** prove that every runtime dependency or OS call works on every Android device. The first artifact still needs an on-device smoke test in Termux before it can be called working.

## Get the build

1. Open the repository's **Actions** tab.
2. Open the latest successful **Native Termux ARM64 CLI** run.
3. Download the gdre-tools-native-termux-arm64 artifact and extract its .tar.xz archive.

## Run in Termux

After extracting the archive into Termux storage:

```sh
cd gdre-tools
chmod +x gdre_tools
./gdre_tools --headless --path=standalone --gdre-help
```

If the binary reports a missing shared library or an unsupported syscall, capture the complete error output. Do not install PRoot as a workaround; those failures should be fixed in the native build.

## Current build scope

- ARM64 / AArch64.
- Android Bionic userspace, Android API 24 minimum target.
- Headless Godot template with desktop display backends disabled.
- GDRE CLI, GDScript decompilation, PCK/APK handling and resource conversion are intended to remain enabled.
- Godot Mono decompilation and GIFSKI are disabled in this initial native build to reduce platform-specific dependencies.

## Important limitation

The engine fork and GDRE module contain platform-specific code originally intended for desktop Linux or Android applications. A successful compile and ELF check are only the first milestone. Actual execution and recovery tests on a real Termux device are required before this port is considered complete.
