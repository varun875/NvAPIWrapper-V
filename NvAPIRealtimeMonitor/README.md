# NvAPI Realtime Power Monitor

A lightweight, real-time GPU monitoring console application built with NvAPIWrapper.

## Features

- **Live Power Draw (Watts)**: Prefers direct NVML board-power readings and shows the value source.
- **Unavailable samples stay unavailable**: Missing power readings are skipped in peak/average stats instead of being treated as zero.
- **Sparkline Graphs**: 30-second history for Power, GPU Usage, Temp, Clocks, and Fan Speed.
- **Throttle Detection**: Instantly shows if performance is limited by Power, Thermal, Voltage, or No Load.
- **Per-fan RPM and NVLink status**: Cached capability data is shown alongside live telemetry.
- **Zero-Flicker UI**: Uses ANSI escape codes for smooth updates.

Model-level TDP database estimates are not used unless a caller opts in through `GPUPowerTelemetryOptions.AllowReferenceDatabaseEstimates`.

## How to Run

1. Build the solution:
   ```powershell
   dotnet build NvAPIWrapper.Net.sln
   ```

2. Run the monitor from the output directory:
   ```powershell
   ./NvAPIRealtimeMonitor/bin/Debug/net8.0/NvAPIRealtimeMonitor.exe
   ```

The monitor needs an NVIDIA GPU, a current driver, and Windows. Direct watt readings also need the NVML driver library.

## Controls

- **[Q]** or **[Esc]**: Quit the application.
- **[R]**: Reset peak/average statistics and history graphs.
