# GridLock Documentation Wiki (`v0.10.0`)

Welcome to the **GridLock** documentation wiki, synchronized automatically from `docs/` on `master`.

![GridLock Workspace Overview](screenshots/workspace_overview.png)

## Getting Started & Workflows

- [Installation and Building](Installation-and-Building): Linux dependencies (Arch, Ubuntu/Debian, Fedora), AppImage usage on Wayland and X11, Meson/Ninja build, tutorial compilation, and CLI options (`--verify-plugin`, `--snapshot`, `--headless`).
- [Quickstart and Workflows](Quickstart-and-Workflows): Launching local MPI jobs, attaching to live `/proc` OpenMPI/MPICH/SLURM jobs (`Ctrl+Alt+P`), debugging `qemu-user -g` and `gdbserver` targets (`target remote`), and importing `#SBATCH` scripts.
- [Tutorials Walkthrough](Tutorials-Walkthrough): Step-by-step exercises for all 8 primary C++ MPI showcase programs (including `catchpoint_exceptions.cpp`) and 5 auxiliary demos in `tutorial/`.
- [Hybrid MPI + OpenMP Fortran Tutorial](Tutorial-Fortran-OpenMP): Compiling Fortran 90/2008 + OpenMP + MPI with DWARF symbols, navigating ranks and OpenMP threads, `scheduler-locking`, 1-based column-major slices and Z-slices in `ArrayPlotDialog`, and diagnosing OpenMP/MPI barrier stalls.
- [Screenshot Gallery](Gallery): Visual tour of GridLock's Debug/Binary/MPI perspectives, themes, 2D CFG + Decompiler, Array Plotter, Pointer Graph, and Memory Profiler.

## User Reference

- [Keyboard Shortcuts and Quick Reference](Keyboard-Shortcuts-and-Reference): Scannable lookup tables for execution controls (`nexti`, `Ctrl+F10`, PC jump, early return), Search Everywhere (`Double Shift`, `Ctrl+P`, `Ctrl+Shift+P`), floating tools (`Ctrl+Alt+C/G/S/K/P`), breakpoint lifecycle, GDB readline bindings, and CFG shortcuts.
- [GDB Reference & Cheat Sheet](GDB-Reference): Concise GDB command reference mapped to GridLock's UI and console workflows alongside official GNU GDB documentation links.
- [User Manual: UI and Debugging](User-Manual-UI-and-Debugging): Perspectives (`Alt+1..4`), Search Everywhere, non-linear execution, non-destructive/temporary/regex breakpoints, `SignalCatchpointDialog` (`Ctrl+Alt+S`), `CheckpointDialog` (`Ctrl+Alt+K`), and `GdbConsoleWidget` readline ergonomics.
- [MPI Diagnostics and HPC Analysis](MPI-Diagnostics-and-HPC-Analysis): MPMD FIFO coordinator mechanics, `ServerRackView`, `DeadlockAnalyzer`, `MpiNetworkLogWidget`, `DifferentialGrid` outlier highlighting, and `Package Manager` (`spack`, `dnf`, `pacman`, `apt`).
- [Server Rack View & Multi-Rank Topology](Server-Rack-View): Custom `ServerNodeDelegate` rank blade cards, `RUN`/`BRK`/`DLOCK`/`DIV`/`EXIT` badges, state filters, keyboard navigation, cross-dock synchronization, and `GRIDLOCK_SURFACE_RANK_LIST` context actions.
- [Reference Manual & HPC Package Manager Search](Reference-Manual-and-Package-Search): Offline Zeal/Dash `.docset` browser, built-in MPI-3.1/x86-64/GDB-MI cards, live `man -Thtml` viewer, and multi-backend `HpcConsoleWidget` package search (`spack`, `dnf`, `pacman`, `apt-cache`, `zypper`, `eb`).
- [Memory, Reverse Engineering, and Profiling](Memory-Reverse-Engineering-and-Profiling): `MemView` (`process_vm_readv`, `Diff Ranks`, `Export`), `MemoryProfilerWidget` (`smaps` + `LD_PRELOAD` heap callers), `ProgrammerCalculatorDialog` (`Ctrl+Alt+C`), `ArrayPlotDialog` (`Ctrl+Alt+G`), persistent `PointerGraphDialog`, `DisassemblyView` (2D CFG + Decompiler + Xrefs + `Alt+P` patching), and `RegisterView`.
- [Configuration and Customization](Configuration-and-Customization): `PreferencesDialog`, 19 built-in dark and light theme palettes, `config.toml` and `.gridlock/` session files, and build auto-detection.

## Plugins & C99 Extension Ecosystem

- [Using Plugins in GridLock](Plugins): Discovering `gridlock-plugin` repositories, installing from GitHub, GitLab subgroups, Codeberg, Gitea, or custom Git URLs, declarative `plugins.toml` + user-global `plugins-lock.toml` sync, `Version (<commit_short>)` provenance, `Update` / `Update All`, live **Hot-Reload Now**, workspace `SHA-256` trust approval, and `gridlock --verify-plugin <path>`.
- [Plugin Architecture, Lifecycle, Security & Build Pipeline (Vol. 1)](Plugin-Architecture-and-Lifecycle): Host subsystem diagrams, pre-`dlopen` `SHA-256` verification, `PluginVerifier`, live `hotReloadPlugins` (`STB_GNU_UNIQUE` detection + session replay), silent MI channels (`m_pendingPluginEvals` / `m_pendingPluginMemReads`), resource quotas, and `PluginInstaller`.
- [C99 Plugin ABI & C++23 Wrapper Specification (Vol. 2)](Plugin-C99-ABI-Reference): Exact 64-bit byte-offset tables for all 9 ABI structs, fixed-width enums, all 28 `GridLockHostApi` callbacks (including zero-call `query_type_info` and `resolve_contiguous_range`), and `include/gridlock/plugin_cpp_helpers.hpp`.
- [Plugin Authoring, UI Surfaces & Build Recipes (Vol. 3)](Plugin-Authoring-and-UI-Surfaces): Interactive/CI scaffolding with `scripts/init_plugin.lua`, zero-call DWARF container reads, 5 context-menu surfaces, nested `Tools -> Plugins` menus, status badges, inline annotations, `PluginReportDockWidget`, `plugin.map` version scripts, `domain_mesh_probe`, and `--verify-plugin` CI gating.

## Architecture, Testing & Roadmap

- [Developer Architecture and Testing](Developer-Architecture-and-Testing): Sub-500-line modular architecture, CLI flag reference, per-directory `README.md` guides, Graphify AST graph, all 24 Meson test suites, coverage, screenshot generation, and Wiki sync.
- [Engineering Roadmap](Roadmap): Completed `v0.10.0` deliverables and planned pre-`v1.0.0` target milestones (`v0.11.0`).
