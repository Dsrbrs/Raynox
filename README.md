<p align="center">
  <img src="Raynox/image.png" alt="" width="600">
</p>

<p align="center">
  <img src="https://discord.gg/modvault" alt="Join discord" width="600">
</p>


# Raynox

A root exploit for Meta Quest 2, 3, 3S

Standalone root for Meta Quest 3 (eureka) and Quest 3S (panther) and Quest 2 (hollywod).

Doesnt unlock your bootloader. No Magisk. No soft reboot.

Run it directly on the headset and the process is uid=0 in the running kernel within seconds (estimate of 2s) nothing is written to boot.img, vbmeta or any locked bootloader partition. From it intsalls a SukiSU Nova LKM (KernelSU fork) late loaded into the running kernel with ksud which installs usual /system/bin/su without touching the read only system image.

The backend is 100% C. No Python anywhere.

## Target

| | Quest 3S | Quest 3 |
| :--- | :--- | :--- |
| Codename | `panther` | `eureka` |
| SoC | Snapdragon XR2 Gen 2 | Snapdragon XR2 Gen 2 |
| Kernel | `5.10.252-g3da587732ff5` | `5.10.252` |
| OS | Android 14 | Android 14 |

Per OTA offset profiles are built in. Unknown builds are refused rather than guessed.

Developer
The French Guy @rayzixfr | discord.gg/modvault

Based on Tiramisu
https://github.com/justbytee/tiramisu/tree/release
