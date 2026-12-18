# Task Manager Professional

A Task Manager replacement for Windows, written in Rust. It shows more about the machine than the
built-in tool, it can show per-process detail, system counters, hardware readings, network connections, stored
history and diagnostics.

Windows 10 and 11 are the currently supported Operating Systems.


## What works

Process list with search, sorting, list and tree views, grouping, multi-selection, keyboard
navigation and a context menu.

Details pane with command line, owner, integrity level, priority, parent and ancestry, threads,
modules and per-process I/O.

End task and end process tree, with confirmation. The target is revalidated by process ID and
creation time before anything is ended.

Run new task, with arguments, working directory and optional elevation through the Windows
consent prompt.

Run As Date: a selected program sees a shifted clock. (Implemented but currently not working)

System sampling of CPU (total and per core), memory, commit charge, disk and network throughput.

History in SQLite with WAL, tiered retention from 30 days to 3 years, configurable storage cap,
charts over 1 hour to 30 days, a storage report and CSV export.

Pages: Processes, Performance, History, Startup, Users, Details, Services, Networking, Hardware,
Diagnostics, Settings.

Emergency Mode, which reduces optional collection when the machine is under pressure and labels
data it could not refresh.

Opt-in Ctrl+Shift+Esc takeover. Windows' own Task Manager stays installed and keeps working. (Implemented but currently not working)

## Not implemented

SMART and NVMe wear, GPU engines, per-process network and GPU attribution, event log and bug check
readers, driver signatures, DPC and ISR latency, process activity replay, watchdogs, an installer.
The hardware page shows what the firmware exposes and marks everything else as not read.

## Build

Rust 1.95 and, on Windows, the Visual Studio C++ build tools.

## Privacy

No telemetry, no analytics, no accounts, no cloud services, etc. Readings stay on the machine. Data leaves the
program only when you export it. See [PRIVACY_SECURITY.md](PRIVACY_SECURITY.md).

## License

PolyForm Shield License 1.0.0. See [LICENSE](LICENSE).
