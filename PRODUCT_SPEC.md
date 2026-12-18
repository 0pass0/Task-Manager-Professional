# Task Manager Professional — Product Specification

## Product direction

Task Manager Professional is a Windows-first, lightweight, high-performance replacement and expansion of Windows Task Manager. Linux support is a later milestone.

The product must feel familiar to Windows users while delivering substantially deeper process, hardware, networking, history, and diagnostic capabilities. It is an independent implementation: no other task manager's source code, visual design or implementation is copied.

Performance ambition: low interaction latency and low resource overhead. Any speed claim must come from reproducible benchmarks against Windows Task Manager on the same hardware.

## Non-negotiable principles

- Zero telemetry: no analytics, tracking, usage reporting, behavioural collection, telemetry endpoints, or account/cloud requirement.
- System information and history remain local to the device by default.
- No hidden privilege escalation. Run with normal user permissions by default; explain and ask before any elevation.
- Never silently replace or disable Windows Task Manager. Ctrl+Shift+Esc replacement is optional, requires explicit user approval, and must include a reliable restore path and access to the original Task Manager.
- Destructive or security-sensitive actions require clear confirmation and safeguards.
- Be honest about hardware sensor availability and the limits of reversibility.

## Navigation and visual system

The default appearance is named **Native Theme**. Preserve the seven familiar Windows Task Manager sections as first-class navigation entries:

1. Processes
2. Performance
3. App history
4. Startup apps
5. Users
6. Details
7. Services

Add four first-class sections:

8. Networking
9. History
10. Hardware
11. Diagnostics

The navigation is customizable: reorder, hide/show, pin, resize, and restore defaults. Preserve discoverability of the original seven sections.

### Theme system

Provide extensive user customization, including navigation arrangement, density, typography, spacing, colours, surfaces, borders, icons, chart presentation, table columns, row height, accent, light/dark modes, and dashboard layouts. Users can save, import, and export themes. Theme files must be declarative data (for example, validated JSON), not executable scripts. Validate imported themes, reject unknown/unsafe fields, and provide a one-click reset to Native Theme. Themes must not change security, permissions, or data collection behaviour.

## Required feature scope

All categories below are product requirements, not optional ideas.

### A. Process Inspector Pro

- Process Inspector Pro with comprehensive process metadata and live resource metrics.
- Process ancestry timelines and parent/child process trees.
- Side-by-side process comparison.
- Resource leak diagnosis and abnormal process behaviour indicators.
- DLL/module inspector.
- Thread inspector.
- Handle inspector.
- Memory inspector.
- Process dependency graph.
- Intelligent application grouping, with transparent grouping rules and user override.
- Process search, filtering, sorting, configurable columns, multiselect, and bulk actions.
- CPU, memory, disk, I/O, GPU, network, power, thread, handle, runtime, and other supported metrics.
- Command line, executable path, publisher/version, architecture, user, integrity/elevation, parent, and other available metadata.
- End process, end process tree, suspend/resume, priority controls, efficiency controls, and window actions where supported.
- Process resource usage recording and historical comparison.
- Process termination safeguards, including warnings for critical/system processes and clear impact information.
- Reversible action history where the underlying Windows operation genuinely supports reliable reversal. Never imply termination or other irreversible actions can be undone.

### B. Advanced System Diagnostics

1. Bottleneck detector across CPU, RAM, GPU, storage, and network.
2. Actual boot and sign-in impact analyzer.
3. Installed driver inventory, versions, providers, and signing status.
4. Windows crash-event and application-failure analysis.
5. BSOD diagnostic integration.
6. Windows Event Log explorer.
7. System stability timeline.
8. Hardware throttling detection.
9. Thermal throttling history.
10. DPC and ISR latency monitoring.
11. Disk latency and I/O queue analysis.
12. Memory pressure and paging analysis.
13. System resource exhaustion warnings.
14. Application responsiveness and hung-window detection.
15. Service dependency visualization.

Diagnostics must distinguish measured facts, inferred causes, and unavailable data. No AI-based interpretation.

### C. Advanced Hardware Monitoring

- Per-core CPU utilization and effective clocks.
- CPU topology and supported P/E-core information.
- Detailed GPU engine breakdown.
- VRAM allocation and usage attribution where the driver exposes it.
- SSD wear indicators and estimates based on available SMART/NVMe data.
- NVMe controller and PCIe link diagnostics.
- RAM module specifications and supported memory timings where firmware exposes them.
- Motherboard sensor monitoring.
- Fan speed monitoring; fan control remains read-only/out of scope for initial releases.
- CPU/GPU thermal and power correlation.
- Battery discharge rate and estimated remaining runtime.
- Dedicated Battery page/panel with Battery Guru-inspired depth for Windows: charge percentage and state; charging/discharging power and rate; current and voltage; battery and, where available, cell temperature; design capacity, full-charge capacity, current capacity, wear/health estimate, cycle count, manufacturer/model/serial only when locally available; AC adapter and charging status; estimated time to full/empty; charging-session history; discharge-rate history; battery health trends; and configurable low/critical/temperature/charge threshold alerts.
- Battery history is part of the 30-day default system history and supports up to 3 years of user-selected retention, using rollups for older data.
- Sensor availability, provenance, freshness, and reliability indicators.

Never fabricate unsupported sensor values. Clearly label estimates and unavailable readings.

### D. Networking Pro

- Live connections and listening endpoints.
- Per-process bandwidth attribution where supported.
- DNS lookup history, locally retained and configurable.
- Remote IP information.
- Connection latency and packet-loss tests.
- Network adapter diagnostics.
- Per-application bandwidth history.
- Indicators for unusual endpoints, based on explainable local rules rather than AI.
- Connection timeline.
- Socket and port ownership inspector.
- TCP/UDP and IPv4/IPv6 visibility, filtering, and process attribution.

### E. Additional professional capabilities

- User-defined monitoring rules.
- Configurable threshold notifications.
- Abnormal process behaviour detection using deterministic, explainable rules.
- On-device system health reports.
- Benchmark mode with repeatable test conditions.
- Exportable reports.
- Process resource recording.
- Process termination safeguards.
- Reversible action history wherever technically reliable.
- Custom dashboards, views, columns, layouts, and themes.

### F. Native Task Manager workflows

Include a **Run new task** action in the familiar location and interaction pattern. Support launching a command or executable, optional working directory and arguments, and a clearly visible option to request administrative privileges. Support running under another permitted user identity only with explicit credentials/authorization and clear warnings. Add a separate **Run with specified date/time** utility comparable in purpose to NirSoft RunAsDate: launch a selected application with a virtualized date and time visible to that target process, without changing the actual Windows system clock. Clearly explain compatibility limits: it depends on which Windows time APIs the target uses, and protected, sandboxed, anti-cheat, security-sensitive, or unusual applications may not work. Do not use this feature to bypass licensing, security controls, or expiration checks. Show the selected virtual date/time, target executable, arguments, and compatibility warning before launch. This is not scheduling a future launch; scheduling is a separate optional Windows Task Scheduler workflow with review and confirmation. Provide Explorer restart and other familiar workflows with appropriate confirmation.

## Privacy and security requirements

- No telemetry code, analytics SDKs, tracking identifiers, usage pings, or telemetry network destinations.
- No cloud dependency for core functionality.
- Local history retention is configurable and visible; users can clear it.
- Network diagnostics are local and user-initiated; do not upload IPs, DNS history, process names, command lines, or event logs.
- Optional exports are created only at the user's request and saved to a location they choose.
- Default to least privilege. Elevation is per-action, explained, and consent-based.
- Separate read-only inspection from actions that modify system state.
- Audit sensitive local actions for the user's own review, without sending them anywhere.
- Do not silently install services, drivers, scheduled tasks, startup entries, or shell integrations.
- Any optional Ctrl+Shift+Esc replacement must be opt-in, reversible, and accompanied by a recovery mechanism.

## Engineering and performance requirements

- Keep collection and rendering independent so slow hardware queries cannot block the UI.
- Prefer incremental updates, cached metadata, event-driven collection where reliable, and virtualized tables.
- Avoid full UI rebuilds for each sample.
- Use adaptive sampling and reduce work when minimized/hidden, while making sampling behaviour configurable.
- Benchmark startup, navigation, sorting, selection, refresh cost, memory footprint, CPU overhead, and data freshness.
- Publish reproducible benchmark methodology and raw results; compare identical hardware, OS build, permissions, workload, and measurement method.
- Windows first; design platform boundaries for a possible later Linux implementation.

## Delivery principle

Implement the full feature scope in staged, testable milestones. Do not claim a feature is complete until it is implemented, tested on supported Windows versions, and documented. Keep the application lightweight despite its breadth.


## Resilience under system stress — critical product requirement

Task Manager Professional must remain launchable, interactive, and useful when the computer itself is under severe load or partially unresponsive. This is a defining requirement, not an optional optimization.

- The UI must start and become interactive before optional collectors, hardware inventory, history queries, diagnostics, theme extras, or other nonessential services finish initializing.
- Keep the UI thread free of blocking I/O, synchronous process enumeration, sensor calls, database work, network lookups, and expensive calculations.
- Use strict timeouts, cancellation, bounded queues, bounded memory, incremental rendering, and backpressure for every background subsystem.
- A slow or hung collector must not stall navigation, keyboard input, process termination requests, or other independent actions.
- Provide a deliberately lightweight **Emergency / Reduced Activity mode** that pauses nonessential collectors, expensive visual effects, animations, deep metadata enrichment, and background analysis while preserving core process visibility and essential controls.
- Automatically detect severe resource pressure and offer or enter a clearly indicated reduced-activity state according to user settings. Never silently hide that collection has been reduced.
- Prioritize core process and system counters, user input, navigation, and safety-critical actions over optional diagnostics and decorative work.
- Use cached last-known data when fresh data cannot be obtained, with a prominent timestamp and stale/unavailable indicator. Never disguise stale data as live.
- Handle partial Windows shell hangs, Explorer restarts, process churn, low-memory conditions, disk saturation, and collector failures without taking down the UI.
- Keep startup independent of the history database being healthy or immediately available. If history is locked, corrupt, full, or undergoing recovery, launch the main interface and report history status separately.
- Provide a minimal recovery view if settings, themes, plugins (if any future non-AI extensions are approved), or history data fail to load. A broken customization must never prevent launch; fall back safely to Native Theme.
- Avoid a single point of failure in which a collector, storage worker, diagnostics engine, or rendering subsystem can freeze the entire application.
- Do not solve responsiveness by starving Windows or other applications. Keep process priority conservative and configurable only with clear explanation.
- Establish and test measurable launch-to-interactive and input-response budgets under CPU saturation, memory pressure, disk saturation, GPU load, and process storms.

## Familiar shortcuts and Task Manager replacement behaviour

- Preserve familiar Windows Task Manager keyboard shortcuts and command behaviour inside Task Manager Professional wherever practical. Provide a searchable shortcut reference and allow users to customize in-app bindings.
- Do not globally intercept or replace Ctrl+Shift+Esc by default.
- Add a clearly worded setting asking whether Task Manager Professional should intercept Ctrl+Shift+Esc and open itself instead of Windows Task Manager. This setting is off by default and requires explicit opt-in.
- Before enabling interception, explain the effect, provide a test/recovery path, and ensure users can still launch the original Windows Task Manager through an obvious fallback.
- Never silently change the system shortcut, file associations, startup behaviour, or shell registration. Restore the original behaviour when the setting is disabled or the application is uninstalled.

## Expanded product experience and workflow requirements

Keep the initial/default experience close to Windows Task Manager: familiar navigation, terminology, table-first process view, expected command placement, Native Theme, and sensible default columns. Advanced capability must not make the default interface intimidating. Expose depth progressively through details panes, context menus, tabs/subpages, and advanced views.

Include the following additional capabilities:

### System overview and performance investigation
- System health scorecard covering CPU, memory, storage, GPU, network, battery, thermals, drivers, and stability. Every warning must expose its underlying measurements, source, timestamp, and whether it is a measured fact or an inference.
- Before-and-after performance comparison: capture a local baseline and compare resource use, responsiveness, startup, thermals, power, storage, and network before/after a user-selected change or time range.
- Process activity replay: replay locally recorded process creation/exit, resource spikes, crashes, hangs, and network events on a synchronized timeline. Clearly show recording gaps and which events were not captured.
- Hardware capability and compatibility report: inventory detected hardware, driver/firmware details where available, supported sensors, missing capabilities, and measurement limitations.
- System snapshots: user-triggered local snapshots of selected system state for later comparison. Let users choose what is included and exclude sensitive fields by default.
- Driver change history, storage saturation/latency diagnosis, power-efficiency analysis, and local application inventory with version and startup-entry details.
- Diagnostic bundles containing only user-selected local logs, metrics, and system information, exported only to a user-chosen location after preview.

### Professional monitoring and workflow tools
- Resource budgets and per-process CPU, memory, and bandwidth thresholds.
- Process watchdog rules for crash, hang, unexpected exit, and sustained resource-limit conditions. Watchdogs alert only; they must not automatically terminate or modify processes unless the user creates a separate explicit rule with confirmation and safeguards.
- Custom workspaces for different tasks, with saved layouts, dashboards, columns, filters, and collector profiles.
- Floating mini-monitors for selected CPU, GPU, RAM, temperature, battery, disk, or network readings.
- Per-monitor window placement and layout preferences.
- Portable mode with user-controlled local history location and clear data portability behaviour.
- Offline installation and normal offline operation; no account or network connection required for core functionality.
- Crash-safe recovery for preferences, themes, and the local history database.
- Import/export of settings, themes, dashboards, workspaces, rules, and selected reports using validated declarative formats.
- Hardware sensor calibration notes and reliability annotations, without pretending to recalibrate hardware.

### Customization scope
Customization should be exceptionally extensive across all practical user-facing surfaces: navigation order/visibility/size, page layouts, panels, dashboards, table columns/order/width/visibility/pinning/grouping, sorting, filters, density, row height, typography, font scaling, colours, accents, borders, spacing, icons, chart types/scales/colours, animations, motion reduction, light/dark/system theme, tray appearance, mini-monitors, shortcuts, refresh cadence, collector profiles, alert rules, and workspace presets. Provide reset-to-default at both global and per-page levels. Customization must remain optional; Native Theme and default layouts should remain coherent and familiar.

## Built-in benchmark and stress-testing laboratory

Provide an internal benchmark and stress-testing environment for repeatable local testing. It must measure and report:
- Cold and warm launch-to-interactive time.
- Navigation, sorting, selection, search, and refresh latency.
- Input-to-visible-response latency.
- UI thread stalls and frame/render responsiveness.
- CPU and memory overhead at idle, active, minimized, and under stress.
- Collector freshness, sample latency, dropped/coalesced samples, and queue pressure.
- History write/query cost, database growth, rollup cost, and recovery time.
- Behaviour with 1,000+ processes, rapid process churn, large service/connection lists, heavy disk/network activity, high-frequency sampling, and long histories.
- Resilience under CPU saturation, memory pressure, disk-full/slow-disk conditions, GPU load, collector hangs, and forced application termination.
- Identical-machine comparisons against Windows Task Manager using documented workloads, permissions, OS build, and methodology.

Benchmark results remain local unless the user explicitly exports them. Do not collect or transmit benchmark results. Do not claim a universal speed multiplier; report per-operation results and test conditions.


## Two operating modes — foundational product principle

Task Manager Professional has two first-class operating modes, designed and tested from the beginning:

### Normal Mode
The familiar, full-featured experience: all enabled collectors, detailed process inspection, hardware and network monitoring, history, charts, diagnostics, dashboards, and customization. It must still be efficient and must not assume an idle or powerful computer.

### Emergency Mode
A deliberately engineered low-resource operating mode for use when Windows or the computer is severely lagging, overloaded, low on memory, or partially unresponsive. Its purpose is to keep Task Manager Professional open, responsive, and useful when other applications and even system tools struggle.

Emergency Mode is not merely a visual simplification. It changes the application's workload and resource policy:
- Keep the UI shell, input, navigation, basic process list, essential CPU/memory indicators, timestamps, and safe essential actions available.
- Stop or sharply reduce nonessential collectors, deep process enrichment, sensor polling, historical queries/rollups, diagnostics, background reports, process replay, and optional recording. Preserve user-configured essential history capture only when it can run within strict resource budgets.
- Disable animations, expensive effects, complex charts, and nonessential rendering; use a simple low-overhead presentation.
- Use bounded, short-deadline operations and small memory/queue budgets. Never wait synchronously for a slow subsystem.
- Keep process termination and other essential actions independently operable, with normal safety checks and confirmations.
- Show which readings are live, stale, paused, unavailable, or last updated, and identify which collectors have been suspended.
- Provide a prominent, immediate manual switch into and out of Emergency Mode.
- Allow user-configurable automatic activation based on sustained system pressure or Task Manager Professional's own resource pressure. Explain activation and make it visible; avoid mode flapping with sensible hysteresis and minimum dwell periods.
- Offer a minimal safe-launch path if normal settings, themes, history, or optional subsystems fail.
- Returning to Normal Mode must restart collectors gradually, not all at once, and must not cause a new resource spike.

The application must never sacrifice safety or misrepresent data to appear responsive. Emergency Mode should prefer a smaller truthful dataset over a large stale or misleading one. Normal and Emergency modes must both be independently tested and benchmarked under severe system load. Emergency Mode is a defining product promise and a release-blocking quality requirement.
