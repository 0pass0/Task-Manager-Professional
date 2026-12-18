# Task Manager Professional — Local Monitoring History

## 1. Default policy

- Retain monitoring history locally for **30 days by default**.
- Allow users to extend retention up to **3 years (1,095 days)**, with selectable presets and a custom period.
- Offer an option to disable history collection. Never silently shorten the chosen retention period.
- Provide a configurable storage budget and show current database size.
- History is never uploaded, synced, or shared automatically.
- Users can clear all history or selected categories/time ranges.
- Distinguish live readings, historical samples, aggregates, and estimates.

## 2. Recorded data

Subject to hardware/API availability and user settings:

### System-wide metrics
- Total CPU and per-logical-processor utilization; per-core topology where available.
- CPU frequency/effective frequency, temperature, package power, and throttling indicators where exposed.
- Physical memory used/available, committed memory, cache, pools, compression, and paging indicators where available.
- Per-disk read/write throughput, I/O operations, latency/response time, queue depth, and activity.
- Per-network-adapter send/receive throughput, errors, and drops where available.
- Per-GPU utilization by engine, dedicated/shared memory, temperature, clocks, and power where exposed.
- Battery charge/discharge rate, capacity, and estimated runtime where available.
- Battery health history: full-charge capacity versus design capacity, wear estimate, cycle count, voltage, temperature, current, charging state, and charging-rate history when the hardware/firmware exposes them.
- Battery events: AC connect/disconnect, charging start/stop, low/critical battery, sleep/resume, and battery replacement/identity changes where detectable.
- Fan and other sensor readings only when hardware exposes them.

### Per-process metrics
- Process identity uses PID plus process creation time; PID alone is not stable.
- CPU, memory/working set, disk I/O, network attribution, GPU attribution, and power metrics where supported.
- Process start/exit events, parent/child relationships, and observed lifetime.
- Optional detailed per-process recording controlled by the user; explain its storage cost.

### Events and diagnostics
- Threshold crossings and user-defined rule events.
- Process start/exit and selected lifecycle events.
- Hardware throttling and sensor availability changes.
- Application crashes, Windows event references, system warnings, and diagnostic markers when enabled.
- User-created bookmarks/annotations.

Avoid storing command lines, document paths, account identifiers, and other sensitive process metadata in long-term history by default. If a feature requires such data, make it opt-in, explain the sensitivity, and keep it local.

## 3. Sampling and retention tiers

Initial defaults, to be validated by benchmarks:

| Data tier | Default cadence | Retention |
|---|---:|---:|
| Live UI metrics | 1 second while visible | Not necessarily persisted |
| Detailed system samples | 5 seconds | 24 hours |
| System rollups | 1 minute | 30 days |
| Hourly rollups | 1 hour | Up to 3 years when selected by the user |
| Detailed process recording | 5–15 seconds when enabled | Configurable; default 7 days |
| Process/app rollups | 1 minute | 30 days |
| Events and annotations | On event | 30 days by default |

At minimum, retain one-minute system-level CPU, memory, disk, network, GPU (where available), and battery history for the full selected retention period, 30 days by default and up to 3 years. Use tiered aggregation: high-resolution recent samples, minute summaries for recent history, and hourly/daily rollups for long-term history. Preserve min/max/average and sample counts so long-term peaks remain visible. Do not silently discard data before the selected retention period except when a user-defined storage cap is reached; disclose it and show the affected range.

Sampling cadence is configurable through safe presets. Higher-detail sampling can increase storage and overhead; show an estimate before enabling it.

## 4. Storage design

- SQLite database in the user's local application data directory.
- WAL mode, transactional batched writes, schema versioning, and migrations.
- One bounded writer queue; UI queries use read-only/read-mostly connections.
- Store UTC timestamps and render in local time; handle daylight-saving changes correctly.
- Use typed metric identifiers and normalized numeric values with units.
- Store source/capability/validity metadata so missing sensors are not mistaken for zero.
- Compact numeric columns; avoid one row per metric per process if a more compact sample representation performs better.
- Index by timestamp, metric, device, and process identity as needed; benchmark indexes against write amplification.
- Rollups retain min, max, average, sample count, and time-weighted average where appropriate. Document aggregation semantics.
- Convert counter deltas to rates; handle counter resets and process exits.
- Corruption or abrupt shutdown must not block app startup. Provide integrity checks and recoverable migrations.

Suggested logical entities:
- system_samples: timestamped system metric snapshots.
- device_samples: per-core, disk, adapter, GPU, battery, and sensor observations.
- process_samples: optional process snapshots keyed by PID plus creation time.
- process_events: process lifecycle and identity events.
- metric_rollups: minute/hour aggregates.
- diagnostic_events: rule alerts, throttling, crash references, and system events.
- user_annotations: bookmarks and notes.
- history_metadata: schema, retention, sampling, and storage-budget settings.

The final physical schema may be normalized or compacted based on measured SQLite performance; this logical model does not mandate a particular table layout.

## 5. History UI

- Time ranges: last hour, 6 hours, 24 hours, 7 days, 15 days, 30 days, and custom.
- Synchronized CPU, memory, disk, network, GPU, and detailed battery charts where data exists.
- Battery history views for charge level, charge/discharge rate, estimated runtime, temperature, voltage, capacity/health, and charging sessions where supported.
- Per-core, per-device, per-adapter, and per-process drill-downs.
- Min/average/max summaries and clear units.
- Zoom, pan, cursor inspection, and time-range selection.
- Overlay diagnostic events, process starts/exits, crashes, and annotations.
- Compare time windows, such as today versus yesterday or this week versus last week.
- Find busiest processes during a historical interval when process recording was enabled.
- Show data gaps and explain whether they resulted from app exit, sleep, disabled collection, unavailable hardware, or storage limits.
- CSV export and user-selected report export.

## 6. Storage budget and controls

- Show database size and estimated growth at selected sampling detail.
- Storage cap must be configurable and sized for up to 3 years. Initial default cap is a benchmark-dependent proposal, not a fixed limit; show projected usage and allow users to raise it.
- Separate controls for system history, process history, hardware sensors, and event history.
- When approaching the cap, notify the user and offer lower sampling detail, a larger cap, or earlier retention.
- Never silently upload, sync, or delete history outside the disclosed retention/storage policy.
- Clearing history is explicit and does not remove user-exported files.

## 7. Privacy and verification

- All history stays on-device. No telemetry or remote diagnostics. No account/cloud requirement.
- Sensitive fields are excluded by default.
- Exports are user-initiated and disclose included fields.
- Test 30-day default, retention up to 3 years, custom retention; storage-cap behaviour; sleep/resume gaps; daylight-saving changes; PID reuse; counter resets; migrations; crash recovery; and long-duration write performance.
- Verify with packet capture that history data is never transmitted.
