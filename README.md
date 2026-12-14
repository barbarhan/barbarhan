![Barış Albayrak • Cloud and DevOps Engineer • Sydney, Australia](./sydney.png)

I build and run Linux systems, automate deployments and track down failures across desktop apps, gateways and embedded devices.

**Open to platform, cloud and DevOps roles in Sydney** · [LinkedIn](https://www.linkedin.com/in/bcalbayrak/) · [App Store](https://apps.apple.com/au/developer/baris-can-albayrak/id1882717816)

## Fixes I've shipped upstream

**OpenClaw Desktop · Linux / NVIDIA**  
A dashboard that crashed seconds after launch turned out to be exhausting file descriptors. I traced it to WebKitGTK’s DMA-BUF renderer and fixed the crash on NVIDIA systems. [Read the investigation →](https://github.com/openclaw/openclaw/pull/216837)

**ESP OpenClaw Node · M5Stack Tab5**  
The display UI could exhaust its 64 KiB memory pool before startup finished. I switched LVGL to the system heap so it could use PSRAM and break the boot loop. [See the firmware fix →](https://github.com/openclaw/esp-openclaw-node/pull/278)

**OpenClaw · Session reliability**  
I helped [recover final answers in long Codex conversations](https://github.com/openclaw/openclaw/pull/143081) and [preserve paired session references across gateway restarts](https://github.com/openclaw/openclaw/pull/121478).

<details>
<summary>More merged work · browser tooling, WhatsApp and Turkish localisation</summary>

- OpenClaw: [Chrome MCP screenshot handling](https://github.com/openclaw/openclaw/pull/74685) and [WhatsApp slash-command replies](https://github.com/openclaw/openclaw/pull/81972).
- CrossPoint Reader: [introduced Turkish translations](https://github.com/crosspoint-reader/crosspoint-reader/pull/1192) and kept them current in [#1487](https://github.com/crosspoint-reader/crosspoint-reader/pull/1487) and [#2758](https://github.com/crosspoint-reader/crosspoint-reader/pull/2758).

</details>

## Things I build

- **[Roastpool](https://apps.apple.com/au/app/roastpool/id6767501725)** · An iOS app for keeping score, tracking rivalries and settling arguments after racket-sport matches.
- **Broiler Batch Manager** · A local-first app for tracking poultry batches on farms, even without a reliable connection.

## My workbench

**Infrastructure** · Linux, Docker, Proxmox, Azure fundamentals  
**Delivery & operations** · CI/CD, automation, monitoring, troubleshooting  
**App delivery** · TestFlight, App Store Connect, iOS releases

