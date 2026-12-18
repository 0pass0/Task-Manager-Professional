# Architecture

## Crates

| Crate | Contents |
| --- | --- |
| `taskmanager-core` | Process and system models, collector scheduling, in-memory history, SQLite store, diagnostics rules, formatting. No operating-system calls. |
| `taskmanager-app` | egui/eframe shell, the pages, and the `platform` module that wraps every operating-system API. |
| `taskmanager-timeshim` | Time-offset library loaded into a single process by Run As Date. |

## Threads

The UI thread drains snapshots and draws. It never enumerates processes, reads sensors or touches
SQLite.

- Each collector owns a thread and publishes snapshots through a bounded channel. The channel holds
  one snapshot, so a slow UI cannot build a backlog; the collector also stamps each snapshot with
  the time it was taken, and the UI labels anything older than three intervals as stale.
- The history writer owns the database and applies queued writes on its own thread. The UI reads
  through a separate read-only connection, with queries bucketed so a month of history stays small.
- Process actions run on a worker and report back through a channel.
- Emergency Mode pauses optional collectors and history writes when the machine is under sustained
  pressure, then resumes them in stages.

## Platform boundary

`crates/taskmanager-app/src/platform/mod.rs` is the only place that calls the operating system.

| Module | Purpose |
| --- | --- |
| `process.rs` | Process enumeration through the Tool Help and `NtQuerySystemInformation` APIs, and process creation. |
| `process_control.rs` | Owner, integrity level, priority, command line, modules, threads, suspend and resume. |
| `system.rs` | CPU, memory, commit charge, disk and network counters through `NtQuerySystemInformation`, `GetPerformanceInfo` and PDH. |
| `windows_hardware.rs` | Battery, firmware tables, disk latency and window responsiveness. |
| `windows_inventory.rs` | Startup entries, services and signed-in sessions. |
| `windows_net.rs` | Connections and adapters through the IP Helper API. |
| `windows_integration.rs` | Ctrl+Shift+Esc takeover, window activation, Explorer reveal, startup-entry toggling. |
| `dev_host/` | `/proc` and `/sys` stand-in used to run the interface on a Linux development host. It refuses every action that would change a process. |

Unsafe code is allowed only in the Windows modules, each block carrying a `SAFETY` note. The
application crate sets `#![forbid(unsafe_code)]` everywhere else.

## Data rules

- A value that could not be read is `None` and is displayed as `—`. Nothing is estimated to fill a
  gap.
- Process identity is the process ID together with its creation time, because Windows reuses IDs.
  Every action revalidates both before it touches a process.
- History is stored in UTC and displayed in UTC until a time-zone source is added.
- The store keeps detailed samples for a day, minute rollups for 30 days and hourly rollups for the
  configured retention period. A storage cap trims the oldest data first and reports that it did.

## Interface

`crates/taskmanager-app/src/ui` holds one module per page plus three shared ones: `theme.rs` for
colours, spacing and widget styling, `widgets.rs` for cards, buttons, checkboxes and table helpers,
and `mod.rs` for the shell, navigation and shared state. Repaints follow collector notifications,
with one heartbeat (3 s focused, 10 s in the background) for the age label.
