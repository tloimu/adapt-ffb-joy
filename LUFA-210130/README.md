# Vendored LUFA 210130 — trimmed library core

Vendored from `https://github.com/abcminiuser/lufa`, tag `LUFA-210130`
(commit `fa2cc3e1c3abab7c971506bd86ca4e28ecc7d288`).

**This is not the full LUFA package.** It is the tag's `LUFA/` library core only:
`Demos/`, `Projects/`, `Bootloaders/`, `BuildTests/` and `Maintenance/` from
the tag are not included. Within `LUFA/`, only the following non-AVR8 and
host-mode folders were removed (nothing else was changed):

- `LUFA/Drivers/Board/UC3/`
- `LUFA/Drivers/Board/XMEGA/`
- `LUFA/Drivers/Peripheral/XMEGA/`
- `LUFA/Drivers/USB/Core/UC3/`
- `LUFA/Drivers/USB/Core/XMEGA/`
- `LUFA/Drivers/USB/Class/Host/`
- `LUFA/Platform/`

All AVR8 board drivers, `CodeTemplates/` (including the Windows INF templates),
`DoxygenPages/` + `doxyfile`, `Build/` (including DMBS) and
`Drivers/USB/Core/AVR8/Template/` are kept. The last is required by
`EndpointStream_AVR8.c`.

Build integration is in `../makefile`: `LUFA_PATH = LUFA-210130/LUFA`,
`EXTRAINCDIRS = LUFA-210130/` and
`include $(LUFA_PATH)/Build/LUFA/lufa-sources.mk`. The WinAVR/LUFA makefile
template is used, not DMBS. Version and licence: `LUFA/Version.h` and
`LUFA/License.txt`. Library docs, migration notes and changelog:
`LUFA/DoxygenPages/`. The two `CodeTemplates/WindowsINF/` files carry a
Microsoft copyright notice; they are host-side driver templates, not firmware.

Every file under `LUFA/` is an unchanged copy of the tag, so the vendored tree
can be verified against `git ls-tree -r LUFA-210130 LUFA`. To restore any
removed folder (paths relative to this directory):

```sh
git -C <lufa clone> archive LUFA-210130 LUFA/Drivers/Board/UC3 | tar -x
```
