# GridLock Documentation Wiki (`v0.18.1`)

Welcome to the **GridLock** documentation wiki, organized by reader goal and synchronized automatically from `docs/` on `master`.

![GridLock Workspace Overview](screenshots/workspace_overview.png)

## Getting Started & Tutorials

- [Installation and Building](Installation-and-Building): Linux dependencies (Arch, Ubuntu/Debian, Fedora), standalone AppImages and `.deb` packages on Wayland and X11, Bazel / CMake / Meson builds, and CLI flags.
- [Quickstart and Workflows](Quickstart-and-Workflows): Launching local MPI jobs, attaching to running MPI processes (`Ctrl+Alt+P`), debugging `qemu-user` and `gdbserver` targets, and importing `#SBATCH` scripts.
- [Tutorials Walkthrough](Tutorials-Walkthrough): Step-by-step C++ MPI debugging exercises for all 8 showcase programs and 5 auxiliary demos in `tutorial/`.
- [Hybrid MPI + OpenMP Fortran Tutorial](Tutorial-Fortran-OpenMP): Compiling Fortran 90/2008 + OpenMP + MPI with DWARF symbols, navigating ranks and OpenMP threads, `scheduler-locking`, 1-based slices, and diagnosing barrier stalls.

## Debugging Workflows (How-To Guides)

- [User Manual: UI and Debugging](User-Manual-UI-and-Debugging): Perspectives (`Alt+1..3`, `Alt+8`), native `PieceTable` + Tree-sitter editor, Search Everywhere, execution controls, symbolic/logpoint breakpoints, signals/catchpoints (`Ctrl+Alt+S`), and checkpoints (`Ctrl+Alt+K`).
- [View Modes and Central Workspace Layout](View-Modes-and-Layout): Reference matrix for `SOURCE`, `SPLIT`, `CFG / ASM`, `DECOMPILER`, and `BINARY` modes, splitter ratio persistence, and automatic sourceless frame transitions.
- [Build Diagnostics and Find in Files](Build-and-Find-in-Files): Unified bottom `Build` diagnostics splitter (`Ctrl+B`) and atomic workspace `Find in Files` (`Ctrl+Shift+F` / `Ctrl+Shift+H`).
- [Server Rack View](Server-Rack-View): Triaging stalled multi-rank runs, filtering large rank counts, navigating active rank cards, and per-rank context actions.
- [MPI Diagnostics and HPC Analysis](MPI-Diagnostics-and-HPC-Analysis): Diagnosing MPI deadlocks and collective mismatches, isolating stragglers with the STAT-style Merged Parallel Stack Tree, comparing divergent values across ranks, and managing OpenMP threads.
- [MPI Message Queue (`MPIR` / `mqs_`) Inspector](MPI-Message-Queue-Inspector): Inspecting Posted Receives, Pending Sends, Unexpected Messages, and the interactive 2D Rank-by-Rank Communication Matrix via OpenMPI/MPICH `mqs_` DLLs or PMPI.
- [OpenMP Logical Region, Task & Barrier Inspector (OMPD)](OpenMP-OMPD-Inspector): Inspecting logical `Parallel Region -> Team -> OMP Thread` hierarchies via `libompd.so` (or GDB/LLDB fallback), tracing `omp task` creation backtraces, and collapsing runtime frames (`Hide OMP`).
- [Registers and SIMD Vector Inspection](Registers-and-SIMD-Inspection): Dynamic multi-architecture register discovery (`x86-64`, `AArch64`, `RISC-V`), expandable SIMD vector lanes (`f32`/`f64`/`i32`/`i64`/`hex`), per-lane step diffing, AVX-512 `k0`–`k7` opmask toggles, decoded `RFLAGS`/`MXCSR`/`NZCV`/`FPCR`/`fcsr` bitfields, typed `x/FMT` memory jumps, and hardware watchpoints.
- [Memory, Reverse Engineering, and Profiling](Memory-Reverse-Engineering-and-Profiling): Memory diffing and export, heap/smaps profiling, Programmer's Calculator (`Ctrl+Alt+C`), Array & Field Plotter (`Ctrl+Alt+G`), Pointer Graph, 2D CFG + Decompiler, and Registers.
- [Struct Layout, Cache-Line Inspector & Typed Memory Overlays](Struct-Layout-and-Cache-Line-Inspector): Inspecting DWARF byte offsets, padding holes, 64-byte cache-line straddles, greedy struct packing, and `(StructType*)0x...` overlays in Memory View.
- [Reference Manual and Package Manager Search](Reference-Manual-and-Package-Search): Offline Zeal/Dash `.docset` lookup, built-in MPI/x86-64/GDB cards, live `man` pages, and multi-backend HPC package search (`spack`, `dnf`, `pacman`, `apt`, `zypper`, `eb`).

## Customization & Reference

- [Configuration and Customization](Configuration-and-Customization): Switching across 21 curated catalog themes (28 total built-ins), customizing the main toolbar, rebinding shortcuts, and managing `config.toml` / `.gridlock/settings.toml`.
- [Vim Modal Editing](Vim-Modal-Editing): Opt-in `editor.vim_mode` (`gl.editor.vim_mode`), counted UTF-8 motions, composable operators, registers, AST-aware text objects (`if/af`, `ic/ac`, `il/al`), `.` dot-repeat, `q`/`@` macros, `Ctrl+V` Visual Block, and `:` Ex commands.
- [Keyboard Shortcuts and Quick Reference](Keyboard-Shortcuts-and-Reference): Scannable lookup tables for stepping, Search Everywhere, floating tools, breakpoints, GDB console, and CFG navigation.
- [Preferences Reference](Preferences): Category-by-category visual reference for all 15 `Edit -> Preferences` (`Ctrl+,`) pages plus `Open Config File...`.
- [Language, Runtime & Assembly Reference Index](Reference-Manuals-Index): Categorized hub for all ten systems language, parallel runtime, scheduler, debugger, and CPU ISA manuals.
- [C++ (C++17/20/23) Reference](CPP-Reference): Translation units, ODR, move semantics, RAII vs. `span`/`string_view`/`mdspan`, `concepts`, STL invalidation, atomics, UB/Sanitizers, and DWARF C++ debugging.
- [C (C11/17/23) Reference](C-Reference): Integer promotions, `<stdint.h>`, pointers/arrays & `restrict`, struct alignment/`offsetof` & C99 vtables, safe allocation/string idioms, `<stdatomic.h>`, and `fenv.h`/Valgrind/Memory View debugging.
- [Fortran (90-2018) Reference](Fortran-Reference): Free-form `module` units, `iso_fortran_env`, column-major layout & array descriptors/slicing, `intent` & `allocatable`, `do concurrent`/Coarrays/`mpi_f08`, `iso_c_binding`, and DWARF Fortran debugging.
- [GDB Reference & Cheat Sheet](GDB-Reference): Concise GDB command reference mapped to GridLock's UI and console workflows alongside official GNU GDB documentation.
- [MPI Reference](MPI-Reference): Distributed-memory MPI-3.1/4.0 execution model, communicators, point-to-point, collectives, RMA, and GridLock deadlock/queue diagnostics.
- [OpenMP Reference](OpenMP-Reference): Fork-join thread teams, worksharing, loop scheduling, data-sharing, reductions, task DAGs, and GridLock OMPD inspection.
- [POSIX Threads (Pthreads) Reference](Pthreads-Reference): Thread lifecycle, mutex hierarchy, condition variables, barriers, TLS, signal masks, and multi-threaded debugging.
- [Slurm Workload Manager Reference](Slurm-Reference): `#SBATCH` directives, `srun`/`sbatch`/`squeue`/`sacct`, job-step attachment, and HPC cluster debugging workflows.
- [x86-64 Assembly Reference](x86-64-Assembly-Reference): AT&T vs. Intel syntax, GPR aliasing, System V AMD64 ABI, AVX2/AVX-512, ELF64 sections, and `[Registers & ELF Symbols]` inspection.
- [ARMv8-A (AArch64) Assembly Reference](ARMv8-Assembly-Reference): A64 fixed-width ISA, AAPCS64 calling convention, `ldp`/`stp` & `adrp`, NEON/SVE, and native/QEMU debugging.
- [Screenshot Gallery](Gallery): Visual tour of GridLock's Debug/Binary/MPI perspectives, themes, 2D CFG + Heuristic Pseudo-C, Array Plotter, Pointer Graph, and Memory Profiler.
- [Engineering Roadmap](Roadmap): Completed `v0.18.1` deliverables and planned pre-`v1.0.0` target milestones.

## Extending & Contributing (Architecture & Plugins)

- [Using Plugins in GridLock](Plugins): Installing `.so` plugins and `init.lua` scripts, `--config-dir` sandboxing, `plugins.toml` sync, and workspace `SHA-256` trust.
- [Plugin API v2.1 Hub](Plugin-API-Hub): Quick-decision matrix (Lua/LuaJIT vs. C99 vs. C++23), lifecycle diagram, `--verify-plugin` CI gate, and live Plugin Playground.
- [C99 ABI v2.1 Reference](Plugin-C99-ABI): Zero-core-linkage C99 vtable (`0x00020001u`), 9 modular sub-tables, `plugin.map` symbol hiding, and thread-safety guarantees.
- [C++23 Plugin Guide](Plugin-CPP23-API): Header-only `include/gridlock/plugin_cpp_helpers.hpp` over C99 ABI v2.1, `extern "C"` / `noexcept` exception firewalls, `std::expected` / RAII helpers, `domain_mesh_probe` walkthrough, and Meson/CMake recipes.
- [Lua / LuaJIT `gl.*` API Hub](Lua-API): Startup, sandbox/watchdog, `gl.api`/`gl.core`, plus focused guides for [Editor & Hooks](Lua-Editor-And-Hooks), [Debugger & MPI](Lua-Debugger-Api), [UI, Panels & Colors](Lua-Ui-And-Panels), [Layout](Lua-Layout-Api), and [Git & MCP](Lua-Git-And-Mcp-Api).
- [Plugin Architecture & Lifecycle](Plugin-Architecture-and-Lifecycle): `PluginHostBridge` + `IPluginSubsystem` ownership, direct `BufferEngine` + `AnchorStore` binding, `RTLD_GLOBAL`, `PluginVerifier`, and `PluginInstaller`.
- [Developer Architecture and Testing](Developer-Architecture-and-Testing): System architecture diagrams, native `PieceTable` editor layout, CLI reference, Graphify AST graph, and headless test suites (113 Bazel / 123 CMake / 122 Meson).
- [C++23 Concepts & Qt 6 Developer Reference](Cpp23-and-Qt6-Developer-Reference): Required C++23 idioms (`std::span`, `std::expected`, `deducing this`, `std::as_const`, `std::jthread`), Qt 6 Widgets modules, ownership/threading invariants, and DPI-scaled layout rules.
