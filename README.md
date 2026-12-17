# DeskCore

**Workstation inventory and support tickets for local IT teams**

[Try the interactive demo](https://phungquocduy2005-beep.github.io/DeskCore/#inventory) · [Download releases](https://github.com/phungquocduy2005-beep/DeskCore/releases) · [Installation](#installation) · [Roadmap](#roadmap)

Rust · Windows and Linux x64 · English and Vietnamese

## Overview

DeskCore connects support tickets to the PCs that generated them. When an employee reports a problem, the technician can see the workstation name and IP address, review its last inventory and follow the conversation through to resolution.

The desktop suite runs on your LAN. This repository contains the English website and an interactive demo with fictional records.

> **Inventory reports** — Search device inventory and export a single PC, the filtered results or the full list to Excel or CSV.

## Features

| Area | What you can do |
| --- | --- |
| Workstations | Search by hostname, IP, device ID, OS, CPU, GPU or Office product. Compare the last Agent check-in with the last inventory report. |
| Activation | Review Windows edition, release, build and activation details. Inspect Office versions, license states and channels where the local providers report them. |
| Hardware | Check the computer model, processor, memory, storage and graphics adapters. Read available temperatures in °C. |
| Reports | Export an Excel workbook with **Inventory**, **Office** and **Sensors** sheets, or a UTF-8 CSV with one row per PC. |
| Support | Create tickets, assign ownership, change priority, reply, return requests to the queue and reopen closed tickets. |
| Administration | Review activity and create record backups. Switch between English and Vietnamese or choose a light, dark or hybrid theme. |

## Screenshots

The following desktop views use fictional devices and tickets.

### Inventory

Search the fleet and select a row to open a workstation. The list shown on screen determines which devices are exported.

![Inventory showing two Windows PCs and a device awaiting its first report](assets/inventory.png)

### Workstation details

Review the last reported activation states and hardware readings together. Export from this view to create a single-device report.

![Device details showing Windows and Microsoft 365 activation alongside CPU, memory, storage and temperature readings](assets/device.png)

<details>
<summary>View the helpdesk dashboard and ticket conversation</summary>

![Admin dashboard with device check-ins and an urgent ticket](assets/overview.png)

![Ticket details and ownership controls in dark mode](assets/ticket.png)

</details>

## Architecture

The server stores device records, support conversations and recent activity locally. The other four apps connect over TLS with role-specific profiles.

| Component | Role | Platforms |
| --- | --- | --- |
| Server | Stores the latest inventory, checks permissions and manages tickets | Windows, Linux |
| Agent | Sends check-ins every 15 seconds and collects inventory at startup and roughly every five minutes | Windows, Linux |
| Client | Lets employees submit requests and follow replies for their device | Windows |
| Admin | Handles tickets, reviews devices and exports inventory | Windows |
| Manager | Reviews device reports, exports inventory and creates backups | Windows |

### How to read a report

- **Agent not reporting** means more than 50 seconds have passed since the last check-in. Power state and interactive login are unverified.
- **Unknown** means a licensing state could not be confirmed. A retail or volume SKU describes the product. It does not prove activation. Microsoft 365 results depend on the current user context and access to signed Microsoft diagnostics.
- **N/A** means a reading is unavailable or does not apply. Windows activation checks run only on Windows. Sensor coverage depends on the device and installed providers. An ACPI zone may measure a different location from the CPU.
- Inventory reports exclude product keys, license IDs and Microsoft 365 email addresses. Device names, IPs and system details remain sensitive. Keep local data, profiles, backups and exports private.

## Installation

### Windows x64

1. Download and verify the Windows archive from [Releases](https://github.com/phungquocduy2005-beep/DeskCore/releases). Extract all five applications into one directory.
2. Start `START-LOCAL.cmd` on an isolated test machine. Keep both consoles open.
3. In **Admin** or **Manager**, select **Inventory** and wait for the initial report. Search for an Office product or CPU, or select a PC for details.
4. Choose **Export Excel** or **Export CSV**. Use **Open folder** to locate the report on the exporting computer.
5. Close the three desktop windows and press Ctrl+C in both consoles when finished.

The launcher uses loopback at `127.0.0.1:9477`. Local trial reports are in the `exports` subfolder of the trial directory under `%LOCALAPPDATA%\DeskCore`.

### Linux x64

Use the Linux archive on a compatible system with glibc 2.39 or later and libgcc_s. From the extracted directory, run the following as a regular user.

```sh
export DESKCORE_HOME="$HOME/.local/share/deskcore-trial"
./deskcore-server
```

Open a second terminal in the same directory to send one report.

```sh
export DESKCORE_HOME="$HOME/.local/share/deskcore-trial"
./deskcore-agent --once
```

Omit `--once` to keep Agent running. Linux hardware details depend on the available system interfaces.

### Upgrading

Stop the previous server and back up its private data directory. Install the matching Server, Agent and desktop apps. The local launcher uses a fresh trial directory and leaves earlier trials untouched. Existing records do not require hardware fields. The new Agent supplies them on its next successful inventory report.

## Download

- **[Windows and Linux builds](https://github.com/phungquocduy2005-beep/DeskCore/releases)** — Select the archive for your platform under the release assets.
- **[Interactive demo and sample reports](https://phungquocduy2005-beep.github.io/DeskCore/#inventory)** — Explore three fictional PCs or download the sample workbook and CSV. No installation is required.

> **Evaluation build** — The Windows binaries were cross-compiled, are unsigned and still need a native Windows trial. Local JSON files and reports are unencrypted. Use isolated systems and test data until deployment and recovery have been validated.

## Roadmap

- [x] Workstation inventory and Excel/CSV exports
- [ ] Department groups and device history
- [ ] Ticket notifications
- [ ] Windows service and MSI packaging
- [ ] Backup recovery tests and load testing with 50–200 endpoints

## License

No project license has been specified. Contact the maintainer before reusing or redistributing project materials.
