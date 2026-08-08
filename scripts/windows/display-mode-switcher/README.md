# Display Mode Switcher

A small Windows 11 utility for switching the primary display between two presets:

- 3840 × 2400, 200% display scaling, 25% brightness, and muted audio
- 2560 × 1600, 200% display scaling, minimum brightness, and muted audio

## Use

Keep `Display Mode Switcher.cmd` and `Display Mode Switcher.ps1` in the same folder, then double-click the `.cmd` file. The launcher runs the PowerShell UI without changing the machine-wide execution policy.

Display scaling is applied to the primary display and verified after Windows accepts the change. Brightness control depends on whether the display exposes a Windows WMI brightness interface.
