# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **fork of OrcaSlicer** that restores full BambuNetwork support for Bambu Lab printers. The core addition is a Linux bridge (`pjarczak_bambu_linux_host`) that loads Bambu's proprietary shared libraries via `dlopen()` and communicates with OrcaSlicer through a JSON-based RPC protocol over stdin/stdout. This enables cloud printing, printer discovery, camera streaming, and job management on all platforms -- even where Bambu's libraries don't natively run (Windows via WSL, macOS via Lima/Docker).

Repository: `flabanabba8/OrcaSlicer-bambulab` (fork, not upstream `OrcaSlicer/OrcaSlicer`)

## Build Commands

### Prerequisites (Linux)
```bash
# Install system dependencies
sudo apt-get install -y build-essential cmake ninja-build git \
    libgtk-3-dev libgl1-mesa-dev libglu1-mesa-dev libdbus-1-dev \
    libssl-dev libcurl4-openssl-dev libudev-dev libwayland-dev

# Build dependencies first (one-time, cached in deps/build/)
./build_linux.sh -drlL
```

### Building on Linux
```bash
# Configure
cmake -S . -B build -G "Ninja Multi-Config"

# Build
cmake --build build --config RelWithDebInfo --target all
```

### Building on macOS
```bash
# Build deps + slicer (arm64)
./build_release_macos.sh -dx -1 -a arm64 -t 11.3    # deps
./build_release_macos.sh -s -n -x -1 -a arm64 -t 11.3  # slicer

# Or just the build step after configure:
cmake --build build/arm64 --config RelWithDebInfo --target all
```

### Building on Windows
```bash
# Build deps then slicer
.\build_release_vs.bat deps
.\build_release_vs.bat slicer

# Or manual cmake build:
cmake --build . --config Release --target ALL_BUILD -- -m
```

### Building the Linux Bridge (standalone)
```bash
cmake -S . -B build -G "Ninja Multi-Config" -DORCA_TOOLS=ON
cmake --build build --config Release --target pjarczak_bambu_linux_host
bash tools/pjarczak_bambu_linux_host/package_linux_host_runtime.sh build
```

### Build System
- Uses CMake with minimum version 3.13 (maximum 3.31.x on Windows)
- Primary build directory: `build/`
- Dependencies are built in `deps/build/`
- The build process is split into dependency building and main application building
- Windows builds use Visual Studio generators
- macOS builds use Xcode by default, Ninja with -x flag
- Linux builds use Ninja generator

### Testing
Tests are located in the `tests/` directory and use the Catch2 testing framework. Test structure:
- `tests/libslic3r/` - Core library tests (21 test files)
  - Geometry processing, algorithms, file formats (STL, 3MF, AMF)
  - Polygon operations, clipper utilities, Voronoi diagrams
- `tests/fff_print/` - Fused Filament Fabrication tests (12 test files)
  - Slicing algorithms, G-code generation, print mechanics
  - Fill patterns, extrusion, support material
- `tests/sla_print/` - Stereolithography tests (4 test files)
  - SLA-specific printing algorithms, support generation
- `tests/libnest2d/` - 2D nesting algorithm tests
- `tests/slic3rutils/` - Utility function tests
- `tests/sandboxes/` - Experimental/sandbox test code

Run all tests after building:
```bash
cd build && ctest --output-on-failure
```

Run individual test suites:
```bash
cd build && ctest -R libslic3r
cd build && ctest -R fff_print
cd build && ctest -R sla_print
```

## Architecture

### Bridge Architecture (Fork-Specific)

This fork's key addition is the Linux bridge for Bambu Lab network connectivity:

- **`tools/pjarczak_bambu_linux_host/`** - Core bridge executable
  - Loads `libbambu_networking.so` and `libBambuSource.so` via `dlopen()`
  - Exposes BambuNetwork API over binary RPC protocol (stdin/stdout)
  - Builds two ABI variants (`_abi0`/`_abi1`) for library compatibility
  - Handles auth, device discovery, print jobs, camera streaming, FTP tunnels

- **`tools/pjarczak_bambu_macos_linux_wrapper/`** - macOS bridge
  - Runs the Linux host via Lima VM, Docker, or custom command

- **`tools/pjarczak_bambu_runtime/`** - Runtime packaging
  - `wsl/` - Windows WSL integration scripts
  - `rootfs/` - Minimal WSL rootfs builder
  - `macos/` - Lima-based macOS runtime
  - `release/` - Release packaging scripts

- **`src/slic3r/Utils/PJarczakLinuxBridge/`** - GUI integration
  - Platform-specific launchers (Linux, macOS, Windows)
  - RPC client, event pump, BambuNetwork API forwarder

### Core Libraries
- **libslic3r/**: Core slicing engine and algorithms (platform-independent)
  - Main slicing logic, geometry processing, G-code generation
  - Key classes: Print, PrintObject, Layer, GCode, Config
  - Modular design with specialized subdirectories:
    - `GCode/` - G-code generation, cooling, pressure equalization, thumbnails
    - `Fill/` - Infill pattern implementations (gyroid, honeycomb, lightning, etc.)
    - `Support/` - Tree supports and traditional support generation
    - `Geometry/` - Advanced geometry operations, Voronoi diagrams, medial axis
    - `Format/` - File I/O for 3MF, AMF, STL, OBJ, STEP formats
    - `SLA/` - SLA-specific print processing and support generation
    - `Arachne/` - Advanced wall generation using skeletal trapezoidation

- **src/slic3r/**: Main application framework and GUI
  - GUI application built with wxWidgets
  - Integration between libslic3r core and user interface
  - GUI code in `src/slic3r/GUI/`

### Key Algorithmic Components
- **Arachne Wall Generation**: Variable-width perimeter generation using skeletal trapezoidation
- **Tree Supports**: Organic support generation algorithm
- **Lightning Infill**: Sparse infill optimization for internal structures
- **Adaptive Slicing**: Variable layer height based on geometry
- **Multi-material**: Multi-extruder and soluble support processing
- **G-code Post-processing**: Cooling, fan control, pressure advance, conflict checking

### File Format Support
- **3MF/BBS_3MF**: Native format with extensions for multi-material and metadata
- **STL**: Standard tessellation language for 3D models
- **AMF**: Additive Manufacturing Format with color/material support
- **OBJ**: Wavefront OBJ with material definitions
- **STEP**: CAD format support for precise geometry
- **G-code**: Output format with extensive post-processing capabilities

### External Dependencies
- **Clipper2**: Advanced 2D polygon clipping and offsetting
- **libigl**: Computational geometry library for mesh operations
- **TBB**: Intel Threading Building Blocks for parallelization
- **wxWidgets**: Cross-platform GUI framework
- **OpenGL**: 3D graphics rendering and visualization
- **CGAL**: Computational Geometry Algorithms Library (selective use)
- **OpenVDB**: Volumetric data structures for advanced operations
- **Eigen**: Linear algebra library for mathematical operations

## File Organization

### Resources and Configuration
- `resources/profiles/` - Printer and material profiles organized by manufacturer
- `resources/printers/` - Printer-specific configurations and G-code templates
- `resources/images/` - UI icons, logos, calibration images
- `resources/calib/` - Calibration test patterns and data
- `resources/handy_models/` - Built-in test models (benchy, calibration cubes)

### Internationalization and Localization
- `localization/i18n/` - Source translation files (.pot, .po)
- `resources/i18n/` - Runtime language resources
- Translation managed via `scripts/run_gettext.sh` / `scripts/run_gettext.bat`

### Platform-Specific Code
- `src/libslic3r/Platform.cpp` - Platform abstractions and utilities
- `src/libslic3r/MacUtils.mm` - macOS-specific utilities (Objective-C++)
- Windows-specific build scripts and configurations
- Linux distribution support scripts in `scripts/linux.d/`

## Development Workflow

### Code Style
- **C++17 standard** with selective C++20 features
- `.clang-format` enforces style: 4-space indents, 140-column limit
- Run `clang-format -i <file>` before committing
- **Naming**: PascalCase for classes, snake_case for functions/variables, SCREAMING_CASE for constants
- **Headers**: `#pragma once`, self-contained
- **Memory**: Prefer smart pointers, RAII patterns
- **Threading**: Use TBB for parallelization, be mindful of shared state

### Codebase Navigation
- Use search tools extensively - codebase has 500k+ lines
- Key entry points: `src/OrcaSlicer.cpp` for application startup
- Core slicing: `libslic3r/Print.cpp` orchestrates the slicing pipeline
- Configuration: `PrintConfig.cpp` defines all print/printer/material settings

### Claude Code Commands
- `/commit-push-pr` - Commit changes, push branch, and open a PR
- `/dedupe` - Find duplicate GitHub issues
- `/oncall-triage` - Triage and label critical issues
