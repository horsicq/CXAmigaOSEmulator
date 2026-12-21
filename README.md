# CXAmigaOSEmulator

Run Motorola 68000-family Amiga Hunk programs with modeled AmigaOS user-mode services.

## Run

```sh
CXAmigaOSEmulator program.hunk
```

Use `CXAmigaOSEmulatorTUI` for the terminal interface or `CXAmigaOSEmulatorGUI` for the desktop interface. Application compatibility depends on the guest instructions and library calls it uses.

## Build and package

Keep the required libraries in a sibling `_mylibs/` directory (`cdisasm`, `xxbyte`, `xxemul`, `xxfclib`, `xxwidgets`, `xxdebugscript`, and `xxdebug`). Keep [CXEmulator](https://github.com/horsicq/CXEmulator) beside this checkout. The Linux GUI requires GTK 3 development headers.

```sh
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
