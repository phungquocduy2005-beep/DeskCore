# DeskCore

**IT support for your local network** · Rust · v0.4.0 preview

DeskCore brings workstation check-ins and support tickets together for an internal IT team. A ticket carries the device name and IP address so technicians can identify the affected PC before sending their first reply.

## Try the interactive demo

Open the [project page](index.html) locally in a browser or visit the GitHub Pages site for this repository. The demo runs entirely in your browser and uses fictional data.

1. Open **Shipping labels won’t print** and select **Assign to me**.
2. Choose **Mine** to find the tickets you own. Switch the priority and select **Return to queue**.
3. Find the ticket under **Unassigned**, claim it again, then close it. Select **Closed** to reopen it.
4. Use **Reset demo** to restore the initial queue.

## The desktop suite

| Component | Role |
| --- | --- |
| Agent | Sends periodic workstation reports. |
| Client | Lets employees report problems and follow replies. |
| Server | Stores device records, tickets and activity locally. |
| Admin | Gives technicians a searchable queue with ownership and priority controls. |
| Manager | Shows server activity and creates record backups. |

The desktop interface supports English and Vietnamese with light, dark and hybrid themes. The Windows trial includes all five apps. Server and Agent also target Linux x64.

## Scope

This repository contains the English website and sample workflow only. The desktop software is an evaluation build. A missing Agent report is not proof that a computer is powered off. The live suite does not yet provide Active Directory integration, remote desktop or power controls.

## Hosting

The page has no external dependencies. To host it on GitHub Pages, select **Settings → Pages → Deploy from a branch**, choose the branch containing these files, set the folder to **/ (root)** and save. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
