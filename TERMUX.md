# Running GDRE Tools on Android with Termux

## Important: this is a PRoot build, not a native Android executable

The Godot `linuxbsd` target is a glibc Linux executable. Android uses Bionic, so the ARM64 binary produced by this workflow must run inside a Linux userspace. The supported setup here is Debian through `proot-distro`. It does not require root or bootloader changes.

## Get the build

1. Open the repository's **Actions** tab.
2. Open the latest successful **Termux ARM64 CLI** run.
3. Download the `gdre-tools-termux-arm64` artifact and extract the `.tar.xz` archive.

The workflow builds on an ARM64 Linux runner, checks shared-library resolution, and runs GDRE's CLI help command before uploading the artifact.

## Install Debian in Termux

In Termux:

```sh
pkg update
pkg install proot-distro
proot-distro install debian
proot-distro login debian
```

Inside Debian, install the runtime libraries:

```sh
apt update
apt install -y libstdc++6 libgcc-s1 zlib1g libx11-6 libxcursor1 \
  libxinerama1 libgl1 libglu1-mesa libasound2t64 libpulse0 libudev1 \
  libxi6 libxrandr2 libwayland-client0 libwayland-cursor0 \
  libwayland-egl1 libfontconfig1 libfreetype6 xz-utils
```

Copy the downloaded archive into Debian's `/root` directory (using Termux shared storage or another file-transfer method), then inside Debian:

```sh
cd /root
tar -xJf gdre-tools-linux-arm64.tar.xz
cd gdre-tools
chmod +x gdre_tools
./gdre_tools --headless --path=standalone --gdre-help
```

Use it against your game files, for example:

```sh
./gdre_tools --headless --path=standalone --decompile='/path/to/game/**/*.gdc'
./gdre_tools --headless --path=standalone --recover=/path/to/game.apk
```

Quote paths and glob patterns so the shell does not expand them before GDRE receives them.

## Build details

- Target: Linux ARM64 (AArch64), headless Godot template.
- Runtime: Debian ARM64 inside Termux PRoot.
- Engine: `nikitalita/godot`, branch `gdre-wb-f964fa714f5`.
- The build keeps the GDRE module's CLI, PCK/APK handling, GDScript decompiler, and resource conversion code.
- This is not a native Bionic binary and does not run directly from the ordinary Termux shell.
