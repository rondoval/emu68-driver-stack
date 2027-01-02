# emu68-driver-stack — Agent Notes

Top-level superbuild of an AmigaOS 3.x driver stack for a classic Amiga with a **PiStorm + Raspberry Pi 4 / CM4** running the **Emu68** m68k JIT. Code is cross-compiled to 68040 with `-ffreestanding -nostdlib -nostartfiles`; Emu68 exposes the Pi's peripherals (GIC-400, GENET, BCM2711 PCIe, VL805 xHCI, NVMe, VideoCore) through a device tree. Options, layout, packaging and the release steps: [DEVELOPING.md](DEVELOPING.md).

## Components

Git submodules under `components/`, mostly with notes of their own. `add_stack_project()` in `CMakeLists.txt` holds the build order.

| Component | What it is |
|---|---|
| `emu68-common` | Shared utilities: debug output, DMA memory, iomem, devicetree wrappers, the `emu68check` probe |
| `emu68-gic400-library` | Library over the ARM GIC-400: MSI and all hardware interrupts |
| `emu68-interrupt-library` | `interrupt.library` 2 with `gic-400.intc`, `rp1.intc`, `bcm2712-mip.intc` and a `gic400.library` forwarder: interrupt servers on any controller. Embedded in our Emu68, where the RP1 path of both xhci drivers uses it; in no archive (`docs/devicetree-plan.md`, section 5) |
| `emu68-pcie-library` | BCM2711 PCIe bring-up, BAR assignment, MSI, the openpci API |
| `emu68-xhci-driver-context` | `xhci.device` 6.x (branch `context_release`): Neptune's context HCD ABI only, a **matched pair** with the Neptune repo (`rondoval/neptune-usb-stack`, local checkout `neptune`), whose `docs/neptune-context-hcd-abi.md` and `docs/implementation-plan.md` govern the ABI |
| `emu68-xhci-driver-legacy` | `xhci-legacy.device` 5.x (branch `main`, same repo): classic V1/V2 HCD ABI, for Poseidon 4.x; also runs on Neptune, without real USB 3.0 or streams |
| `emu68-genet-driver-netdev` | `genet.device` 5.x: one driver with both interfaces, the netdev ABI for `lwip-amiga` and SANA-II for any other stack; `genet-stats` |
| `emu68-nvme-driver` | `nvme.device`: the Linux NVMe core adapted to AmigaOS |
| `lwip-amiga` | lwIP plus `bsdsocket.library`; drives NICs over the netdev ABI |
| `emu68-vchiq-driver` | VideoCore: `vchiq.device`, `videocore.audio`, `VCHIQInfo`; experimental, unticked in the Install script. The video libraries (`videocodec.library`, its codec drivers, `vcjpeg.datatype`, `VCGrab`, `VCInfo`) left in 2.4.0 for `videocodec-library` and `rpivid-codec`, which Kinora builds and ships |

## Build

**Build only through `./scripts/docker-build.sh`: never `cmake` on the host, never a component from its own directory.** `build/` is configured at `/work` inside the container, so a host-side build fails on a CMakeCache path mismatch and a host reconfigure clobbers the cache. CI runs this same wrapper.

```sh
./scripts/docker-build.sh                        # configure + build everything
./scripts/docker-build.sh --target lwip-amiga    # one component (superbuild target name)
./scripts/docker-build.sh --target package       # + build/package/emu68-drivers-<version>.lha
```

Arguments go to `cmake --build`; configure-time options go through `EMU68_CONFIGURE_ARGS`.

- **`./build.sh` with no flags builds and uploads to a live Amiga.** Use `--build` for a build alone; `./build.sh --help` has the knobs.
- The wrapper never pulls: `proto/devicetree.h: No such file` means a stale image, so `docker pull ghcr.io/rondoval/amiga-build-container:gcc-v16.2` once. The `devicetree.resource`, `mailbox.resource`, `cma.resource` and Picasso96 headers come with that image.
- Headers are the image's NDK 3.2 and nothing else: no compatibility code for other NDKs (const
  probes, `#ifndef` guards around NDK list macros, defensive includes). `minlist.h`'s
  `_NewMinList` stays: it spares the Kickstart V45 requirement.
- Edit `installer/*.in`, never the generated `Install` and `ReadMe`.
- After editing a C file, build the affected target and confirm zero errors and zero warnings before reporting done.

### Debug output and cache-op flavor

- `EMU68_DEBUG_BACKEND` (`pistorm`, `serial`, `off`) applies stack-wide; `emu68-common` owns the mechanism. `Kprintf` formats with `fmt_vformat`: C argument rules, so `%d` is 32-bit and needs no `l`.
- `EMU68_FORCE_LVO_CACHE_OPS` (`FLAVOR=lvo|rangeops` in `build.sh`) picks exec's cache calls (the default and every release) or the inline Emu68 range opcodes, kept for a comparison. Read [*The dcache extensions*](DEVELOPING.md#the-dcache-extensions) before reading benchmark numbers.
- Emu68 has the extensions since 26.0, the oldest Emu68 the stack supports on any board.

## Driver source rules

### SysBase

Never read the Exec base from address 4: on PiStorm that is an Amiga-bus cycle (~1.5 µs) per call. Every driver `.c` file opens, before any include, with:

```c
#define __NOLIBBASE__
#define EXEC_BASE_NAME SysBase /* a local in every function, from its context's sysBase */
```

Every function that calls Exec, `pool_*`, `cache_pre_dma`/`cache_post_dma` and other emu68-common macros included, starts with `struct ExecBase *SysBase = p->sysBase;`, `p` being one of its parameters. The init function stores the base from a6 in the device or library base, and each context struct gets a copy when created. Interrupt servers and init functions name their a6 parameter `SysBase`; a header `static inline` binds it from its own context parameter.

`__NOLIBBASE__` comes first: without it a missing local compiles silently against a global `SysBase` and fails only at link time. No build check enforces this rule. Only the debug sinks (`src/debug.c` of emu68-common, in debug builds) and the nvme mounter's boot point may read address 4.

### Warnings

All components build with `-Wall -Wconversion -Wsign-conversion -Wshadow -Wmissing-prototypes -Wstrict-prototypes`:

- Size and count arithmetic uses `ULONG`; don't mix `s32` `min()`/`max()` with unsigned operands, use a ternary.
- Every non-`static` function has a visible prototype at its definition; a function with no parameters is `f(void)`.

`cmake/toolchain.cmake` owns the code-generation flags: never put `-m68040`, `-msoft-float` or `-fomit-frame-pointer` in a component.

### Code style

- Braces on their own line for functions, control statements, `case` blocks, `else` and struct,
  union and enum heads; an initializer's brace stays on the `= {` line. `case` sits at its
  `switch`'s level, one label per line. `/* */` comments only.
- Indent as the file does: tabs in `emu68-common` and `emu68-vchiq-driver`, 4 spaces in nvme's
  device layer. The mounter's files other than the vdrive ones keep their K&R layout and `//`.
- Declare variables at first use, initialised there; loop counters in the `for`. Code taken from
  Linux or U-Boot loses its top-of-function declarations too.
- Full-word names (`device`, `unit`, `transfer`, `count`); `io`, `i`, `SysBase`, `cdb` and `lba`
  stay. `return x;`, never `return(x);`.
- Every function has a kernel-doc comment: `/** name() - What it does.`, an `@param:` line for
  each parameter (an LVO's base with its register, `(A6)`), and `Return:` when it returns a value.
  Comments start with a verb and use the API's own names (`GetMsg()`, `io_Error`).
- Every structure field has a trailing comment saying what it holds: unit, special values, which
  context writes it. A pad says what it keeps aligned.
- No magic numbers: opcodes, status codes and flag bits get names; wire formats are packed structs
  with a `_Static_assert` on their size, and lengths come from `sizeof` and `offsetof`.
- An enum's values live in the enum's type wherever they are stored, passed or returned; a stored
  one gets a fixed underlying type of its width (`enum x : UBYTE`).
- Functions stay below cyclomatic complexity 10 and never pass 15, unless the component's gate
  sets its own limit; repeated logic becomes one helper, repeated data one table.

### Memory

Only Emu68 Fast RAM (the Pi's DRAM, the device tree's `/memory`) is DMA-reachable; Chip RAM and Zorro III or accelerator Fast RAM are not. Use `pool_alloc` for non-DMA structs, `dma_alloc` for DMA buffers and `slab_alloc` for hot-path fixed-size DMA objects. Free `dma_alloc` memory only with `dma_free`, never `dma_pool_region_free` or `FreePooled`. Signatures are in `emu68-common`'s README.

### Lifecycle

- Exec calls `OpenDevice()`, `CloseDevice()` and the expunge under `Forbid()`, which any wait in
  them breaks. A driver whose open or close waits serialises all three with a semaphore in its
  base (`openLock` in xhci and genet): open and close hold it around their work, the expunge
  defers (`LIBF_DELEXP`) unless `AttemptSemaphore()` gets it, and a close runs a pending expunge
  after releasing it. An expunge never waits.
- An interrupt server reads the task slot it signals once and skips a NULL one: a close stops the
  unit task before it removes the server, and `drv_task_exit()` clears the slot. Don't reorder
  instead: a task still running could open the interrupt gate again after the server is gone.
- A flag or counter word changed by one instruction (`or.l`, `and.l`, `addq`) loses no update on
  the one 68k; a C read-modify-write across statements can. Bits that several tasks change go
  through `bitops.h`.
- Read what a teardown step needs before the step that frees it: xhci's deregister clears the
  controller, so the unit's close takes the PCI device first, or the board stays owned and a
  re-add fails with "PCI device already owned".

### Module layout and LTO

The reasons are in `emu68-common/cmake/` (`Emu68CommonModuleLayout.cmake`, `Emu68CommonLto.cmake`, `Emu68CommonIsrCheck.cmake`).

- **`emu68_module_layout(<target> [WRITABLE])`** links through `ldscripts/module.lds`, the module contract. Pin the entry stub and the romtag with `__attribute__((used, section(".text.entry")))` and `(".text.modhdr")`. `used` is load-bearing and `ENTRY()` is no substitute: without it LTO discards the module and still emits a valid, empty HUNK file. The stub must start with `moveq #-1,d0; rts`, with no waiver. Pass `WRITABLE` only for a module that never goes in ROM.
- **`emu68_enable_lto(<target>)`** is the only way in; never write `-flto`. `EMU68_LTO` defaults to ON. The native toolchain cannot do LTO, and the build warns rather than fails.
- **A TU whose payload is file-scope `asm()`** opts out with `emu68_lto_keep_real_objects(<t> <src>…)`, or its symbols vanish and the link fails. First ask whether it should be a `.S`: it needs C only for `offsetof()` through `"i"` operands. Then keep the block in a TU of its own, since opting out takes the whole TU. An interrupt server is no reason to opt out.
- **`emu68-common`'s `memory.c` stays a real object.** GCC synthesises `memcpy`, `memset`, `memmove` and `memcmp` calls at ltrans, when only a real archive member can satisfy them, and `__attribute__((used))` does not help.
- **An Exec interrupt server** is marked `EMU68_INTSERVER(<name>)` (`<intserver.h>`) and named in `emu68_isr_z_check(<t> SERVERS <name>…)`, which fails the build on the linked module if an exit leaves Z from anything but D0, a server tail-calls out, or a server ships undeclared. A server in file-scope `asm()` says `.section .text.isr.<name>,"ax"` itself and hands `.text` back at the end, or the rest of the TU lands in its section.

## Output layout

[*Output layout*](DEVELOPING.md#output-layout) is the single source. When touching install rules: `emu68check` ships in `C/` but is never copied to `C:`.

## Installer

- A new or renamed shipped file touches every list of them: `installer/Install.in` (the copy and its `getsize` line, and the summary and closing screens for a new topic), `installer/ReadMe.in`, the `package` target and `Licenses` map in `CMakeLists.txt`, the *Output layout* table and, for a new top-level drawer, `build.sh`'s `TREES`.
- `Install.in` opens with its text budget: a screen is at most ten lines of 50 columns, a choice label at most 40. The closing screen is already at ten lines.
- `AND` and `OR` take two operands: nest them.
- Every question comes before the summary screen, and nothing is written before it, except the newer-file question and the Installer's own `startup` confirmation, which need the copy phase.
- A query that must run in Pretend mode needs `(safe)`, or it returns 0 there.
- The Installer language has no greyed-out choice: an empty string in a `choices` list hides that
  choice (Installer 42.6 and later), and that is the only way to take one away.
- `gic400.library` is built but never packaged, installed or uploaded: Emu68 carries it. The
  script asks `emu68check VERSION` whether this is Emu68 26.0 or newer, and `emu68check GIC400`
  whether the copy in `LIBS:` is unused and can go.
- `emu68-interrupt-library` installs its five binaries to `Emu68/interrupt/` of the install tree, which
  no archive takes, and the `package` target removes its autodoc, FD file and generated headers from
  `Developer/`: it is released when Emu68 carries it and a driver uses it.
- `emu68check`'s file queries look for a string only our build of that file carries; the string's first character must not recur in it.

## Validation

- Validate stack-wide from this repo when a change touches exported headers, generated SFD headers or CMake package config.
- If a downstream component stops configuring, check that the upstream one was rebuilt **and installed** into the shared prefix first.
- A missing component-local `build/` is no failure: the superbuild creates build trees lazily.
- No automated tests at this level; correctness is verified on-device. Every component but `emu68-gic400-library` and `lwip-amiga` has a pytest suite in its `tests/`, started with `tests/run.sh`; those of `emu68-genet-driver-netdev` and `emu68-vchiq-driver` have hardware tests too, the others host tests alone. They build on the common harness in `emu68-common/testing/` (its `README.md`), which they take from the install tree: build the stack before running one, and put shared test code there, not in a component.
