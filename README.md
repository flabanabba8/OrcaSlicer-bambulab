<div align="center">

<picture>
  <img alt="OrcaSlicer logo" src="resources/images/OrcaSlicer.png" width="15%" height="15%">
</picture>

# OrcaSlicer with BambuNetwork Bridge

**Full Bambu Lab cloud printing restored.** Not limited to LAN only.

This fork of [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) adds a Linux bridge that restores BambuNetwork connectivity for Bambu Lab printers -- printer discovery, cloud printing, camera streaming, and job management work over the internet, just like before.

</div>

## How It Works

Bambu Lab's networking libraries (`libbambu_networking.so`, `libBambuSource.so`) are Linux-only shared objects. This fork ships a **bridge process** that:

1. Loads Bambu's proprietary `.so` libraries at runtime via `dlopen()`
2. Exposes the full BambuNetwork API through an RPC protocol over stdin/stdout
3. Communicates with OrcaSlicer's GUI regardless of host platform

This means:
- **Linux**: Bridge runs natively
- **Windows**: Bridge runs inside a lightweight WSL 2 distro
- **macOS**: Bridge runs via Lima (Linux VM) or Docker

## Installation

### Windows

Windows requires WSL 2 enabled. Before first launch, open **Command Prompt or PowerShell as Administrator** and run:

```bat
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Restart Windows, then launch OrcaSlicer. The bridge runtime is bundled and installs automatically on first launch.

### Linux

Install OrcaSlicer normally. The bridge runs natively -- no additional setup required.

### macOS

The bridge runs via [Lima](https://github.com/lima-vm/lima) (a lightweight Linux VM). Install Lima first:

```bash
brew install lima
```

Then launch OrcaSlicer. The runtime scripts are in `tools/pjarczak_bambu_runtime/macos/`.

## Downloading

Check the [Releases](https://github.com/flabanabba8/OrcaSlicer-bambulab/releases) page for pre-built packages:
- **Windows**: Portable ZIP or NSIS installer
- **Linux**: Portable tarball or AppImage
- **macOS**: Universal DMG (Intel + Apple Silicon)

## Building from Source

### Linux

```bash
# Install dependencies
sudo apt-get install -y build-essential cmake ninja-build git \
    libgtk-3-dev libgl1-mesa-dev libglu1-mesa-dev libdbus-1-dev \
    libssl-dev libcurl4-openssl-dev libudev-dev libwayland-dev

# Build deps (one-time, cached)
./build_linux.sh -drlL

# Configure and build
cmake -S . -B build -G "Ninja Multi-Config"
cmake --build build --config RelWithDebInfo --target all
```

### macOS

```bash
brew install automake texinfo libtool cmake ninja

# Build deps + slicer (arm64)
./build_release_macos.sh -dx -1 -a arm64 -t 11.3
./build_release_macos.sh -s -n -x -1 -a arm64 -t 11.3

# For universal (Intel + Apple Silicon):
./build_release_macos.sh -dx -1 -a x86_64 -t 11.3
./build_release_macos.sh -s -n -x -1 -a x86_64 -t 11.3
./build_release_macos.sh -u -x -1 -a universal -t 11.3
```

### Windows

Requires Visual Studio 2022 with C++ workload.

```bat
build_release_vs.bat deps
build_release_vs.bat slicer
```

### Docker (any platform)

```bash
scripts/DockerBuild.sh
```

## Architecture

```
OrcaSlicer GUI (C++ / wxWidgets)
    |
    v
PJarczakLinuxBridge (src/slic3r/Utils/PJarczakLinuxBridge/)
    |  RPC over stdin/stdout
    v
pjarczak_bambu_linux_host (tools/pjarczak_bambu_linux_host/)
    |  dlopen()
    v
libbambu_networking.so / libBambuSource.so (Bambu proprietary)
```

The bridge builds two ABI variants (`_abi0` and `_abi1`) to handle different `_GLIBCXX_USE_CXX11_ABI` settings, ensuring compatibility across library versions.

### Key Directories

| Path | Description |
|------|-------------|
| `src/slic3r/Utils/PJarczakLinuxBridge/` | GUI-side bridge integration (RPC client, event pump, API forwarder) |
| `tools/pjarczak_bambu_linux_host/` | Bridge executable (loads Bambu .so, serves RPC) |
| `tools/pjarczak_bambu_macos_linux_wrapper/` | macOS launcher (Lima/Docker/custom) |
| `tools/pjarczak_bambu_runtime/wsl/` | Windows WSL runtime (install, launch, verify) |
| `tools/pjarczak_bambu_runtime/macos/` | macOS Lima runtime |
| `tools/pjarczak_bambu_runtime/rootfs/` | Minimal WSL rootfs builder |

## Configuration

The bridge behavior can be controlled via environment variables:

| Variable | Description |
|----------|-------------|
| `PJARCZAK_BAMBU_PLUGIN_DIR` | Override plugin directory path |
| `PJARCZAK_BAMBU_NETWORK_SO` | Path to `libbambu_networking.so` |
| `PJARCZAK_MAC_LIMA_INSTANCE` | Lima instance name (macOS) |
| `PJARCZAK_MAC_DOCKER_IMAGE` | Docker image for bridge (macOS) |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Windows: "WSL not installed" | Run the `dism.exe` commands above as Administrator, then restart |
| Windows: Bridge times out | Check `wsl --status` works. Try `wsl --update` |
| macOS: Bridge not found | Install Lima (`brew install lima`) and verify `limactl` is on PATH |
| Linux: Network features missing | Ensure `libbambu_networking.so` is in the plugin directory |
| ABI mismatch errors | The bridge builds two ABI variants -- try the other one |
| Camera stream not working | Check firewall allows the Agora SDK connections |

## BMCU

[BMCU](https://github.com/flabanabba8) is a custom firmware companion project. Check the repositories for the latest firmware files.

## Credits

- [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) by SoftFever
- [Bambu Studio](https://github.com/bambulab/BambuStudio) by Bambu Lab
- Linux bridge by [pjarczak](https://github.com/pjarczak)

## License

Licensed under the GNU Affero General Public License v3.0. See [LICENSE.txt](LICENSE.txt) for details.

**Note:** This fork loads Bambu Lab's proprietary shared libraries at runtime. These libraries are not included in this repository and are subject to Bambu Lab's own licensing terms. Users are responsible for ensuring compliance with applicable licenses.
