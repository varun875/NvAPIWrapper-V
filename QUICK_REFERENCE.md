# NvAPIWrapper-V Quick Reference (9.0.4 / net8.0)

## Build Status
- Repo library target: **net8.0**
- Tests: 219 tests in `NvAPIWrapper.Tests`
- Published NuGet `9.0.4`: **net6.0**
- `master` also includes unreleased driver-first power telemetry
- The `net8.0` retarget is unreleased until the next tagged package

## What Was Updated

### 1. Memory Type Detection
```csharp
GPUMemoryType enum - Added modern memory types:
GDDR6       - RTX 40 series desktop
GDDR6X      - RTX 4090/4080
HBM2/HBM2e  - RTX 6000 Ada professional
GDDR7       - RTX 50 series
HBM3/HBM3e  - H100/H200 data center
LPDDR5      - Mobile/Edge GPUs
DDR5        - Embedded solutions
```
**File**: `NvAPIWrapper/Native/GPU/GPUMemoryType.cs`

### 2. Foundry Support
```csharp
GPUFoundry enum - Added:
Samsung              - Blackwell variant manufacturer
IntelFoundryServices - Future partnership option
```
**File**: `NvAPIWrapper/Native/GPU/GPUFoundry.cs`

### 3. System Type Classification
```csharp
SystemType enum - Added modern categories:
Workstation   - RTX 6000, professional cards
DataCenter    - H100, H200, Tesla series
Hyperscale    - GH200, multi-GPU training clusters
Edge          - Orin, AGX Orin embedded
```
**File**: `NvAPIWrapper/Native/GPU/SystemType.cs`

### 4. Clock Domain Monitoring
```csharp
PublicClockDomain enum - Added:
BaseClock     - Ada+ core clock
VideoEncode   - NVENC encoder clock
Tensor        - Separate tensor clock (H100+)
Display       - Display engine clock
```
**File**: `NvAPIWrapper/Native/GPU/PublicClockDomain.cs`

### 5. Voltage Domain Control
```csharp
PerformanceVoltageDomain enum - Added:
PCIeCore  - PCIe subsystem voltage control
SOCCore   - System-on-Chip voltage
Memory    - Memory voltage (data center)
```
**File**: `NvAPIWrapper/Native/GPU/PerformanceVoltageDomain.cs`

### 6. PCIe Generation Support
```csharp
PCIeGeneration enum - Added:
PCIe4  - RTX 40 series standard
PCIe5  - RTX 50 series standard
```
**File**: `NvAPIWrapper/Native/GPU/PCIeGeneration.cs`
**Updated**: `NvAPIWrapper/GPU/PCIeInformation.cs` - ToString() method

### 7. GPU Family Classifier
```csharp
GPUFamilyClassifier:
DetectFamily()       - Identifies architecture (Kepler through Blackwell/Hopper/Orin)
SupportsNVLink()     - Family-level NVLink hint
UsesModernMemory()   - Check if GDDR6+/HBM
SupportsModernPCIe() - Check PCIe 4.0/5.0
GetFamilyDescription() - Human-readable names
```
**File**: `NvAPIWrapper/GPU/GPUFamilyClassifier.cs`

`PhysicalGPU.IsNVLinkSupported` uses the live NVAPI capability query when the driver exposes it.

### 8. Driver-first power telemetry
```csharp
GPUPowerTelemetrySnapshot prefers NVML watt readings.
GPUPowerValue records watts, source, and whether the value is estimated.
GPUPowerTelemetryOptions controls NVML, explicit references, and opt-in TDP estimates.
```
**Files**: `NvAPIWrapper/GPU/GPUPowerTelemetrySnapshot.cs`, `GPUPowerValue.cs`, `GPUPowerTelemetryOptions.cs`

---

## Usage Examples

### Detect GPU Architecture
```csharp
using NvAPIWrapper.GPU;
using NvAPIWrapper.Native.GPU;

var gpu = PhysicalGPU.GetPhysicalGPUs()[0];
var archInfo = gpu.ArchitectInformation;

var family = GPUFamilyClassifier.DetectFamily(archInfo.ShortName);
Console.WriteLine($"GPU: {family}");
Console.WriteLine(GPUFamilyClassifier.GetFamilyDescription(family));
// Example: "Ada Lovelace (2022-2023)"
```

### Check Memory Type
```csharp
var memInfo = gpu.MemoryInformation;
Console.WriteLine($"Memory: {memInfo.RAMType}");

bool isModern = GPUFamilyClassifier.UsesModernMemory(memInfo.RAMType);
if (isModern)
    Console.WriteLine("Supports high bandwidth operations!");
```

### Verify PCIe Support
```csharp
var pcieInfo = gpu.PCIeInformation;
Console.WriteLine(pcieInfo.ToString());
// Example: "PCIe 4.0 x16 - 16000 MTps"
// Example: "PCIe 5.0 x16 - 32000 MTps"

bool isPcie5Ready = pcieInfo.Version == PCIeGeneration.PCIe5;
```

### Check NVLink Support
```csharp
Console.WriteLine($"NVLink supported: {gpu.IsNVLinkSupported}");

var family = GPUFamilyClassifier.DetectFamily(gpu.ArchitectInformation.ShortName);
bool familyOftenHasNVLink = GPUFamilyClassifier.SupportsNVLink(family);
```

### Read board power
```csharp
if (gpu.TryGetPowerTelemetrySnapshot(out var snapshot) && snapshot != null)
{
    Console.WriteLine(snapshot.BoardPower); // watts, source, estimated flag
}

var options = new GPUPowerTelemetryOptions(boardPowerReferenceInWatts: 450);
if (gpu.TryGetPowerTelemetrySnapshot(options, out snapshot) && snapshot != null)
{
    Console.WriteLine(snapshot.BoardPower);
}
```

---

## GPU Support Matrix

| GPU Series | Arch | Memory | PCIe | Status |
|-----------|------|--------|------|--------|
| GTX 750/960 | Kepler/Maxwell | GDDR | 2.0/3.0 | Original support |
| GTX 1060/1080 | Pascal | GDDR5 | 3.0 | Original support |
| RTX 2060/2080 | Turing | GDDR6 | 3.0 | Original support |
| RTX 3060/3090 | Ampere | GDDR6X | 4.0 | Original support |
| RTX 4060/4090 | Ada | GDDR6/6X | 4.0 | Added in this fork |
| RTX 6000 Ada | Ada | HBM2e | 4.0/5.0 | Added in this fork |
| H100/H200 | Hopper | HBM3/3e | 5.0 | Added in this fork |
| RTX 5090 | Blackwell | GDDR7 | 5.0 | Enum/classifier coverage |
| Orin | Orin | LPDDR5 | 3.0 | Added in this fork |

Hardware validation on each listed GPU is still recommended.

---

## Testing

```powershell
dotnet build NvAPIWrapper.Net.sln -c Release
dotnet test NvAPIWrapper.Tests\NvAPIWrapper.Tests.csproj -c Release
```

### Hardware checks
- RTX 4090 / 4070 Ti (GDDR6X or GDDR6, PCIe 4.0)
- RTX 6000 Ada / L40
- H100 / H200
- RTX 50 series (GDDR7, PCIe 5.0)
- Confirm NVML board watts on a machine with the NVIDIA driver installed

---

## Deployment Notes

### For NuGet Package
```powershell
dotnet build NvAPIWrapper\NvAPIWrapper.csproj -c Release -p:SignAssembly=false
dotnet pack NvAPIWrapper\NvAPIWrapper.csproj -c Release -p:SignAssembly=false
```

### Installation
```powershell
dotnet add package Varun.NvAPIWrapper.Net --version 9.0.4
```

### Version Recommendation
**Published package**: 9.0.4
**Repo package version**: 9.0.4

---

## Documentation Files

1. **README.md** - Package overview, quick start, and power-watt notes
2. **CHANGELOG.md** - Canonical per-version log
3. **RELEASE_NOTES_9.0.x.md** - Consolidated 9.0.x history
4. **GPU_SUPPORT_UPGRADE_GUIDE.md** - Modernization status and remaining work
5. **QUICK_REFERENCE.md** - This file
6. **NvAPIRealtimeMonitor/README.md** - Realtime monitor usage

---

## Known Limitations

1. **NVAPI Updates**: Compatible with NVAPI R410+, but some advanced features require newer drivers
2. **GPU Detection**: Relies on NVIDIA drivers having the GPU definition
3. **Power watts**: Direct readings need NVML; otherwise watts stay unavailable unless a caller supplies a reference or opts into database estimates
4. **NVLink topology**: Capability detection exists; fabric/peer topology is not implemented yet

---

**Last Updated**: 2026-12-26
