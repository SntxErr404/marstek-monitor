<p align="center"><img src="icon.svg" width="56" alt=""></p>
<h1 align="center">Marstek Monitor</h1>
<p align="center">Local monitoring for Marstek Venus E 3.0 on Windows</p>
<p align="center"><b>English</b> · <a href="Guide.uk.md">Українська</a></p>
<p align="center">
  <a href="https://github.com/SntxErr404/marstek-monitor/releases/download/v1.2.5/Marstek-Monitor-Setup-1.2.5.exe"><b>⬇ Download for Windows · v1.2.5</b></a>
  &nbsp; · &nbsp; <a href="https://github.com/SntxErr404/marstek-monitor/releases/tag/v1.2.5">Release notes &amp; SHA-256</a>
</p>

See when the battery charged, how much power the backup output supplied and how temperatures changed over time. The app reads your station over the local network without a cloud account or changes to station settings.

![Dashboard showing charge, battery power, grid and backup power, and temperature over 24 hours](overview-en.png)
*Example readings over 24 hours. Choose a range from one hour to 30 days.*

## Connect your station

1. Run **Marstek-Monitor-Setup-1.2.5.exe** on Windows 10 or 11 (x64). Setup needs administrator access. The installer uses a self-signed certificate, so Windows may show an unknown publisher warning.
2. Connect the PC and station to the same local network. For the most detail, connect the station to your router with an Ethernet cable.
3. Click **Find station** and choose your device. If discovery fails, enter the station’s IPv4 address and click **Refresh**.

| Mode | Default port | What you can see | Default refresh |
| --- | --- | --- | --- |
| **LAN** · Modbus TCP (recommended) | TCP 502 | Power, charge, cycles, 16 cell voltages, temperatures and faults | 5 s |
| **Wi-Fi** · Local API | UDP 30000 | Charge, power and energy counters, battery temperature and health | 10 s for power and charge, 30 s for battery details |

The buttons select how the app talks to the station. A PC on Wi-Fi can use **LAN** if Modbus TCP is reachable. For **Wi-Fi** mode, enable Local API on the station and match its UDP port. Discovery also checks port 30001.

## Read the charts and keep a history

- **Battery power** is positive while charging and negative while discharging. Hover over **?** for a short explanation of each metric.
- **Missing readings** leave gaps in the charts. If a Wi-Fi response is late, the app marks the last known value with its measurement time.
- **Error history** records faults observed locally in LAN mode while the monitor is running. Earlier events are not imported from the station.
- **Settings** let you choose tabs, start with Windows and adjust logging separately from polling. The default logging interval is 60 seconds. Minimize to the system tray to keep monitoring.

<details>
<summary>View settings and storage location</summary>

![Settings for startup, polling intervals, logging and visible tabs](settings-en.png)

The installed app saves logs in `%LOCALAPPDATA%\Marstek Monitor\logs`. Remove private details before sharing logs or screenshots.

</details>

---

Independent project by [SyntaxError_404](https://github.com/SntxErr404) · [Report a problem or suggest a feature](https://github.com/SntxErr404/marstek-monitor/issues)
