# DeskCore

**Device check-ins and support tickets for local IT teams**

Rust · v0.4.0 preview · Windows and Linux x64 · English and Vietnamese

[Try the demo](#download) · [Screenshots](#screenshots) · [Installation](#installation) · [Roadmap](#roadmap)

## Overview

When an employee reports a printer problem, the first question is often “Which computer are you using?” DeskCore attaches the workstation name and IP address from the latest Agent report to each new ticket. Technicians can start troubleshooting immediately and pass the request to a colleague without losing the conversation.

This repository contains the English project website and a browser demo. The desktop suite runs separately on your local network.

> **Preview status** — Use fictional records on an isolated test machine. The desktop suite has not been validated for production use.

## Features

- **Device monitoring** — See when each Agent last checked in, along with the operating system and reported boot time.
- **Ticket triage** — Filter by status, ownership or urgency. Search by ticket number, device, IP address or reply text.
- **Team handoffs** — Claim a request, adjust its priority or return it to the queue. The server records each change and preserves the conversation.
- **Employee follow-up** — Read replies, add context and reopen a ticket if the problem returns.
- **Activity and backups** — Review recent events and create a local backup of server records.
- **Desktop preferences** — Switch between English and Vietnamese and choose a light, dark or hybrid theme.

## Screenshots

These views come from the v0.4.0 desktop interface running with sample records.

### Admin overview

Check device reports, urgent requests and recent activity in one view.

![DeskCore Admin overview in the hybrid theme showing three devices and an urgent printer ticket](assets/overview.png)

### Ticket details

Review the affected workstation and conversation before changing priority, returning the ticket to the queue or closing it.

![Dark theme showing an assigned printer ticket with a technician reply and ownership controls](assets/ticket.png)

## Architecture

Four applications connect to DeskCore Server over TLS. The server checks each profile’s role and stores records locally in JSON files.

| Component | Responsibility | Preview platforms |
| --- | --- | --- |
| **Server** | Manages profiles, device records, ticket history and backups | Windows, Linux |
| **Agent** | Reports workstation details every 15 seconds | Windows, Linux |
| **Client** | Lets employees submit and follow requests from their workstation | Windows |
| **Admin** | Gives technicians a shared queue and device inventory | Windows |
| **Manager** | Shows service activity and starts record backups | Windows |

After 50 seconds without a check-in, DeskCore flags the Agent as no longer reporting. The computer may still be running. The account running the Agent can also differ from the person signed in to the desktop.

## Installation

### Windows x64 · Single-machine trial

The portable preview includes all five applications. It was cross-compiled on Linux, is unsigned and has not been verified on a native Windows installation.

1. Verify the package source and extract the entire archive into one folder.
2. Run `START-LOCAL.cmd`. Keep the Server and Agent consoles open during the trial.
3. Create a sample request in **Client**. In **Admin**, select **Unassigned**, open the request and choose **Assign to me**.
4. Send a reply, verify it in **Client**, then return the request to the queue. Check **Manager** for the activity record.
5. Close the desktop windows and press Ctrl+C in each console to stop the trial.

The launcher binds to `127.0.0.1:9477` and stores trial data under `%LOCALAPPDATA%\DeskCore\Trial-040`.

### Linux x64 · Server and Agent

The Linux package requires glibc 2.34 or later and libgcc_s. From the extracted directory, start the server as a regular user.

```sh
export DESKCORE_HOME="$HOME/.local/share/deskcore-trial-040"
./deskcore-server
```

In a second terminal, open the same directory and send one check-in.

```sh
export DESKCORE_HOME="$HOME/.local/share/deskcore-trial-040"
./deskcore-agent --once
```

Keep profiles, records and backups private. Local JSON files are unencrypted on disk.

## Download

**Browser demo** — Download [index.html](index.html) using GitHub’s **Download raw file** button, then open it in your browser. Select **Try the demo** to work through a fictional ticket. Reload the page to reset the queue.

**Desktop preview** — The Windows and Linux packages are distributed separately. This website repository contains no desktop binaries or Rust source archive.

## Roadmap

The following items are under consideration for future releases.

- [ ] Group workstations by department and expand dashboard statistics.
- [ ] Notify technicians when new requests arrive.
- [ ] Export reports to CSV and Excel.
- [ ] Add a Windows service for Agent, a system tray client and an MSI installer.
- [ ] Test backup recovery and measure performance with 50–200 devices.

## License

No license has been specified for this repository. Contact the maintainer before reusing or redistributing the project materials.
