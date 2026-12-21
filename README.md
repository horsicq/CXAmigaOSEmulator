# CXAmigaOSEmulator

Run Motorola 68000-family Amiga Hunk programs with modeled AmigaOS user-mode services.

## Run

```sh
CXAmigaOSEmulator program.hunk
```

Use `CXAmigaOSEmulatorTUI` for the terminal interface or `CXAmigaOSEmulatorGUI` for the desktop interface. Application compatibility depends on the guest instructions and library calls it uses.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
