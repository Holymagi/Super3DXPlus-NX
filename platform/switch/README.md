# Switch backend (`super3dx+nx`)

This folder contains the self-contained Nintendo Switch frontend (`main_switch.c`),
POSIX/GLES shims (`nxport.h`, `include/sys/mman.h`), and build scripts for
**Super3DX+ NX** (based on upstream Super3DX+ v1.1.2). Upstream `src/` files
stay unmodified.

- **Guided Switch setup (recommended — reuses an already-built Linux/Windows/macOS port):**
  `./setup-switch.sh [path/to/Super3DXPlus-Export]` (or `setup-switch.bat` on Windows)
- **Direct NRO build (devkitPro `make` — Windows MSYS2 / Linux / macOS):**
  `make -C platform/switch` (requires `DEVKITPRO`, `switch-sdl2`, `switch-mesa`, `switch-zlib`)
- **Direct NRO build (portable Linux x86_64 toolchain — no system devkitPro required):**
  `python3 platform/switch/build_switch.py`
- **Full instructions, controls, and SD-card layout:** [`docs/SWITCH.md`](../../docs/SWITCH.md)
- **Output:** `platform/switch/super3dx+nx.nro`, installed as `sdmc:/switch/super3dx+nx/super3dx+nx.nro`

No copyrighted game data or assets are stored here; copy your own converted
`data/` folder beside the `.nro` on the SD card.
