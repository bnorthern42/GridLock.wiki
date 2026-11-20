# GridLock Documentation Wiki (`v0.8.66`)

Welcome to the **GridLock** documentation wiki, synchronized automatically from `docs/` on `master`.

![GridLock Workspace Overview](screenshots/workspace_overview.png)

## Getting Started & Workflows

- [Installation and Building](Installation-and-Building): Linux dependencies (Arch, Ubuntu/Debian, Fedora), AppImage usage on Wayland and X11, Meson/Ninja build, tutorial compilation, and CLI options.
- [Quickstart and Workflows](Quickstart-and-Workflows): Launching local MPI jobs, attaching to live `/proc` OpenMPI/MPICH/SLURM jobs (`Ctrl+Alt+P`), debugging `qemu-user -g` and `gdbserver` targets (`target remote`), and importing `#SBATCH` scripts.
- [Tutorials Walkthrough](Tutorials-Walkthrough): Step-by-step exercises for all 7 primary C++ MPI showcase programs and 5 auxiliary demos in `tutorial/`.

## User Reference

- [User Manual: UI and Debugging](User-Manual-UI-and-Debugging): Perspectives (`Alt+1..3`), menus, toolbars, docks, `clangd` LSP, conditional breakpoints, logpoints, hardware watchpoints, and keyboard shortcuts.
- [MPI Diagnostics and HPC Analysis](MPI-Diagnostics-and-HPC-Analysis): MPMD FIFO coordinator mechanics, `ServerRackView`, `DeadlockAnalyzer`, `MpiNetworkLogWidget`, `DifferentialGrid` outlier highlighting, and `Package Manager` (`spack`, `dnf`, `pacman`, `apt`).
- [Memory, Reverse Engineering, and Profiling](Memory-Reverse-Engineering-and-Profiling): `MemView` (`process_vm_readv`, `Diff Ranks`, `Export`), `MemoryProfilerWidget` (`smaps` + `LD_PRELOAD` heap callers), `PointerGraphDialog`, `DisassemblyView` (2D CFG + Decompiler + Xrefs + Patching), and `RegisterView`.
- [Configuration and Customization](Configuration-and-Customization): `PreferencesDialog`, 12 built-in dark and light theme palettes, `config.toml` and `.gridlock/` session files, and build auto-detection.

## Architecture, Testing & Roadmap

- [Developer Architecture and Testing](Developer-Architecture-and-Testing): Repository structure, `GdbRankCoordinator` / `DapCoordinator` / `ProcessScanner` internals, all 22 Meson test suites, coverage, and screenshot generation.
- [Engineering Roadmap](Roadmap): Planned milestones from `v0.8.7` through `v1.0.0`.
