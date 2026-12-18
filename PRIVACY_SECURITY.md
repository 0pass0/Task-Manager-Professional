# Privacy and security

Task Manager Professional is a local Windows utility. It has no telemetry, no analytics, no
tracking, no crash uploads and no remote diagnostics. There are no accounts and no cloud service,
and the program works without a network connection.

- Process, hardware, network and history data stay on the machine. The history database and the
  settings file live in the local application data directory and nowhere else.
- Data leaves the program only when you export it, and the export goes where you choose.
- The program runs with normal user permissions. Elevation is requested per operation, after an
  explanation, and only for operations that need it.
- Nothing is installed at startup: no service, no driver, no scheduled task, no startup entry.
- Windows' own Task Manager is never removed or modified. The Ctrl+Shift+Esc takeover is off by
  default, and turning it off returns the shortcut to Windows.
- Alerts never end a process unless you configure a rule that says so and confirm it.
