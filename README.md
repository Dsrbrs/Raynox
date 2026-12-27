<p align="center">
  <img src="image.png" alt="Raynox Logo" width="600">
</p>

<p align="center">
  <a href="https://discord.gg">
    <img src="https://shields.io" alt="Join Discord">
  </a>
</p>

# Raynox

**Standalone kernel root exploit for Meta Quest 2 (`hollywood`), Quest 3 (`eureka`), and Quest 3S (`panther`).**

> **Status: Discontinued for now.** Development is paused because there is currently no reliable CVE exploit available.

* No bootloader unlock required
* No Magisk
* No soft reboot

Run it directly on the headset and the process gets `uid=0` in the **running** kernel within seconds (~2s). Nothing is written to `boot.img`, `vbmeta`, or any locked bootloader partition. From there, it installs a SukiSU Nova LKM (KernelSU fork) late-loaded into the running kernel via `ksud`, which sets up the standard `/system/bin/su` without touching the read-only system image.

The backend is written in **100% C** — no Python anywhere.

## Target

| | Quest 2 | Quest 3S | Quest 3 |
| :--- | :--- | :--- | :--- |
| **Codename** | `hollywood` | `panther` | `eureka` |
| **SoC** | Snapdragon XR2 Gen 1 | Snapdragon XR2 Gen 2 | Snapdragon XR2 Gen 2 |
| **Kernel** | *TBA* | `5.10.252-g3da587732ff5` | `5.10.252` |
| **OS** | Android 12L | Android 14 | Android 14 |

> **Note:** Per-OTA offset profiles are built in. Unknown builds are refused rather than guessed.

## Credits

* **Developer:** The French Guy ([@rayzixfr](https://discord.gg))
* **Based on:** [Tiramisu](https://github.com/justbytee/tiramisu/tree/release) by justbytee
