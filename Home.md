# GridLock Documentation Wiki (`v0.18.0`)

Welcome to the **GridLock** GitHub Wiki for release **`v0.18.0`**. For the full searchable documentation site, visit **[HPCDebug.com](https://hpcdebug.com)**.

![GridLock Workspace Overview](screenshots/workspace_overview.png)

## What's New in `v0.18.0`

- **Refactoring & Code Generation:** Multi-language refactoring framework (C, C++, Fortran, Assembly, plus async `LspRefactorAdapter`) with local C/C++ Extract Function/Method, Constructor, Rule of 5 Special Members, Comparison Operators (`==`/`!=` and C++20 defaulted `<=>`), synchronized `.hpp` <-> `.cpp` definition moves, single-step atomic undo (`WorkspaceEditTransaction`), themed dialogs, and top-level **`Refactor`** and **`Window`** menus.
- **Detachable Panes & Window Control:** Unified `DetachablePaneHost` and `PaneLayoutController` across all tool windows with resizable floating windows, a single left-side **Pop Out / Redock** toggle, a themed right-click **Move To** context menu (`Bottom`, `Left`, `Right`, `Pop Out / Float`, `Redock`), and Lua `gl.layout.*` scripting.
- **Git Workbench & New Preferences Pages:** Standalone **Git** dock (Notes, Staging & Hunks, Commit Graph & Split Inspector, History/Reflog/Bisect, Worktrees/Maintenance, Branches/Tags/Remotes), built-in merge conflict resolution, top-level **`VCS`** menu, plus new **`Git`** (including local `.git/info/exclude` pattern management without modifying tracked `.gitignore`) and **`Refactor`** pages in **Preferences**.
- **Editor, Lua & HPC Capabilities:** Soft word wrap, optional Emacs editing mode, optional file/tab color highlighting, formatted Doxygen completion previews, headless `--batch-script` Lua automation, `<config_dir>/init.lua` configuration, split Lua API guides, binary-compatible C99 Plugin ABI `v2.1`, 1:1 OS-thread deadlock detection, and tabbed per-rank/per-thread memory diffs.
- **Build & Install Workflow:** **CMake** first-class for user builds, **Meson** supported for builds and packaging, and **Bazel** as the primary CI and developer test runner.

## Quick-Start Paths

| Goal | Start Here |
|---|---|
| **Install & Build** | [Installation and Building](Installation-and-Building) |
| **First Debug Session** | [Quickstart and Workflows](Quickstart-and-Workflows), [Tutorials Walkthrough](Tutorials-Walkthrough) |
| **Remote, MPI & Slurm** | [Remote TOML Guide](Remote-TOML-Guide), [MPI Diagnostics and HPC Analysis](MPI-Diagnostics-and-HPC-Analysis), [Hybrid MPI + OpenMP Debugging](Hybrid-MPI-OpenMP-Debugging) |
| **Editor & Refactoring** | [User Manual: UI and Debugging](User-Manual-UI-and-Debugging), [Preferences Reference](Preferences), [Vim Modal Editing](Vim-Modal-Editing), [Emacs Mode](Emacs-Mode) |
| **Lua Scripting & Plugins** | [Init Lua Configuration](Init-Lua), [Lua / LuaJIT API Hub](Lua-API), [CLI and Automation](CLI-and-Automation), [Plugin API Hub](Plugin-API-Hub) |

## Documentation Guide

### Getting Started & Tutorials
- [Installation and Building](Installation-and-Building): Linux dependencies, standalone AppImages (x86_64 and AArch64), CMake/Meson/Bazel builds, Nix flake, and installer scripts.
- [Quickstart and Workflows](Quickstart-and-Workflows): Launching local MPI runs, attaching to running ranks, `qemu-user` and `gdbserver` targets, and `#SBATCH` imports.
- [Tutorials Walkthrough](Tutorials-Walkthrough): Step-by-step C++ MPI debugging exercises for all showcase programs in `tutorial/`.
- [Hybrid MPI + OpenMP Fortran Tutorial](Tutorial-Fortran-OpenMP): Fortran + OpenMP + MPI DWARF debugging, 1-based array slices, and barrier triage.
- [CLI and Automation](CLI-and-Automation): Command-line flags, headless `--batch-script` Lua execution, and automated inspection workflows.
- [Screenshot Gallery](Gallery): Dark and Light `2x` HiDPI tour of perspectives, themes, commit graph, profilers, and remote SSH views.

### Debugging, HPC & Profiling
- [User Manual: UI and Debugging](User-Manual-UI-and-Debugging): Perspectives, native `PieceTable` + Tree-sitter editor, refactoring workflows, breakpoints, catchpoints, and checkpoints.
- [Server Rack View](Server-Rack-View): Large-scale rank triage, state filtering, and per-rank navigation.
- [MPI Diagnostics and HPC Analysis](MPI-Diagnostics-and-HPC-Analysis): Collective deadlock diagnostics, Merged Parallel Stack Tree, and rank divergence comparison.
- [MPI Message Queue Inspector](MPI-Message-Queue-Inspector): Posted receives, pending sends, unexpected messages, and 2D rank communication matrix.
- [MPI RMA and Deterministic Replay](MPI-RMA-and-Deterministic-Replay): One-sided RMA audit windows and deterministic replay workflows.
- [OpenMP OMPD Inspector](OpenMP-OMPD-Inspector): Parallel region, team, task DAG, and barrier inspection via `libompd.so` or debugger fallback.
- [Hybrid MPI + OpenMP Debugging](Hybrid-MPI-OpenMP-Debugging): Coordinating MPI ranks and OpenMP threads across multi-node runs.
- [Remote TOML Guide](Remote-TOML-Guide): Configuring SSH, remote clusters, and Slurm targets via `remote.toml`.
- [Caliper Integration](Caliper-Integration) & [Caliper Matmul Example](Caliper-Matmul-Example): Runtime LLNL Caliper `.cali` profiling, flamegraphs, timelines, and multi-run comparisons.
- [Registers and SIMD Inspection](Registers-and-SIMD-Inspection): Multi-architecture registers (`x86-64`, `AArch64` including SVE `z0`-`z31`, `RISC-V`), SIMD lane diffing, and hardware watchpoints.
- [Memory, Reverse Engineering, and Profiling](Memory-Reverse-Engineering-and-Profiling): Tabbed rank/thread memory diffs, heap/smaps profiling, Array Plotter, Pointer Graph, and 2D CFG + Decompiler.
- [Struct Layout and Cache-Line Inspector](Struct-Layout-and-Cache-Line-Inspector): DWARF byte offsets, padding holes, cache-line straddles, and typed memory overlays.

### Editor, Panes & Configuration
- [View Modes and Layout](View-Modes-and-Layout): `SOURCE`, `SPLIT`, `CFG / ASM`, `DECOMPILER`, `BINARY` modes, detachable panes, and `Window` menu controls.
- [Build and Find in Files](Build-and-Find-in-Files): Bottom `Build` diagnostics, `Code Diagnostics`, and atomic workspace `Find in Files`.
- [Preferences Reference](Preferences): Category-by-category guide including the new `Git` (`.git/info/exclude`) and `Refactor` pages.
- [Configuration and Customization](Configuration-and-Customization) & [TOML Configuration Reference](TOML-Configuration-Reference): Themes, static theme importer, toolbars, layout profiles, and `config.toml`.
- [Vim Modal Editing](Vim-Modal-Editing), [Emacs Mode](Emacs-Mode), [Snippets](Snippets), and [Keyboard Shortcuts](Keyboard-Shortcuts-and-Reference).
- [Reference Manual and Package Search](Reference-Manual-and-Package-Search): Offline Zeal/Dash docsets, built-in manuals, `man` pages, and package search.

### Lua Scripting, Plugins & Architecture
- [Init Lua Configuration](Init-Lua) & [Custom Distributions](Custom-Distributions): Global `<config_dir>/init.lua` configuration, modular `require(...)`, and custom team setups.
- [Lua / LuaJIT `gl.*` API Hub](Lua-API): Focused guides for [Editor & Hooks](Lua-Editor-And-Hooks), [Debugger & MPI](Lua-Debugger-Api), [UI, Panels & Colors](Lua-Ui-And-Panels), [Layout](Lua-Layout-Api), and [Git & MCP](Lua-Git-And-Mcp-Api).
- [Using Plugins](Plugins), [Plugin API Hub](Plugin-API-Hub), [C99 ABI Reference](Plugin-C99-ABI), [C++23 Plugin Guide](Plugin-CPP23-API), and [Plugin Architecture and Lifecycle](Plugin-Architecture-and-Lifecycle).
- [Reference Manuals Index](Reference-Manuals-Index): Offline C++, C, Fortran, GDB, MPI, OpenMP, Pthreads, x86-64, and ARMv8-A references.
- [Developer Architecture and Testing](Developer-Architecture-and-Testing), [C++23 and Qt 6 Developer Reference](Cpp23-and-Qt6-Developer-Reference), [Roadmap](Roadmap), and [v0.18 Roadmap](Roadmap-v0.18).
