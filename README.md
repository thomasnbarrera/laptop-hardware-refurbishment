# laptop-hardware-refurbishment
Hardware refurbishment of an aging HP laptop through battery replacement, memory expansion, component compatibility research, and post installation hardware verification.

# Laptop Hardware Refurbishment

## Background

I wanted a secondary computer that would allow me to step away from my desktop while still being able to work on school assignments and complete tasks that aren't particularly resource intensive.

While I considered purchasing a newer laptop, I realized I had an older HP laptop that was still in fairly good condition. Rather than replacing it entirely, I decided to extend its useful life by addressing its two primary hardware limitations: memory capacity and battery degradation.

## Initial Hardware Assessment

| Component | Specification |
|---|---|
| Laptop | HP 15-dy1xxx |
| Processor | Intel Core i3-1005G1 |
| Memory | 8 GB DDR4-3200 |
| Storage | 256 GB NVMe SSD |
| Graphics | Intel UHD Graphics |
| Operating System | Windows 11 |

The existing battery provided approximately 45 minutes of runtime and eventually began triggering an HP BIOS battery warning (Error 601).

The laptop also had an available SODIMM slot, allowing me to increase its memory capacity without replacing the existing module.

## Component Selection

After reviewing the existing hardware specifications, I purchased the following components:

- Micron 8 GB DDR4-3200 SODIMM (MTA4ATF1G64HZ-3G2E2)
- HT03XL replacement lithium-ion battery (11.55 V, 41.7 Wh rated capacity)

The additional memory module closely matched the specifications of the original module.

## Hardware Installation

1. Powered down the laptop and disconnected external power.
2. Removed the bottom chassis cover.
3. Inspected the internal components and available memory slot.
4. Disconnected and removed the degraded battery.
5. Installed the additional 8 GB memory module.
6. Installed and connected the replacement battery.
7. Reassembled the laptop and successfully booted into Windows.

## Post-Installation Verification

I used Windows Task Manager and the Windows battery report to verify that both components were properly recognized.

Battery report command:

```powershell
powercfg /batteryreport
```

| Measurement | Before | After |
|---|---|---|
| Installed memory | 8 GB | 16 GB |
| Memory speed | 3200 MT/s | 3200 MT/s |
| Occupied memory slots | 1 of 2 | 2 of 2 |
| Reported full charge capacity | 26,981 mWh | 43,243 mWh |

The upgrade doubled the available memory capacity and increased the reported full charge capacity by approximately 60%.

## Conclusion

Rather than purchasing a new laptop, I was able to repurpose existing hardware into a secondary computer better suited to my everyday needs.

This project provided practical experience with hardware diagnostics, component compatibility, laptop disassembly, hardware installation, and post-installation verification.
