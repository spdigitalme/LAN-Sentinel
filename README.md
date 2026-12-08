# LAN Sentinel — End-User Guide & Feature Handbook

**LAN Sentinel** is a local-first network surveyor, asset management ledger, and continuous subnet watchdog for Windows. It discovers active devices on your network without requiring Administrator/UAC prompts and stores all history locally in SQLite.

---

## Table of Contents
0. [Understanding the Screen (Main Components)](#0-understanding-the-screen-main-components)
1. [Quick Start: Scanning Your Network](#1-quick-start-scanning-your-network)
2. [Device Ledger & Status Indicators](#2-device-ledger--status-indicators)
3. [16×16 Subnet Heatmap View](#3-1616-subnet-heatmap-view)
4. [Device Inspector & Quick Actions](#4-device-inspector--quick-actions)
5. [Asset Management (Corporate Inventory & Conflict Detection)](#5-asset-management-corporate-inventory--conflict-detection)
6. [Vendor Configuration (IEEE OUI Registry)](#6-vendor-configuration-ieee-oui-registry)
7. [Latency, Jitter & Ping Diagnostics](#7-latency-jitter--ping-diagnostics)
8. [Scan Diff (Baseline Comparison)](#8-scan-diff-baseline-comparison)
9. [Scan History](#9-scan-history)
10. [IP History Tracker](#10-ip-history-tracker)
11. [Sentinel Watchdog & Live Alerts](#11-sentinel-watchdog--live-alerts)
12. [System Configuration (Settings)](#12-system-configuration-settings)
13. [Exporting Reports (Excel, HTML, CSV)](#13-exporting-reports-excel-html-csv)
14. [Keyboard Shortcuts](#14-keyboard-shortcuts)
15. [About LAN Sentinel & License](#15-about-lan-sentinel--license)

---

## 0. Understanding the Screen (Main Components)

Before running your first scan, here is a simple guide to each part of the **LAN Sentinel** window:

| Component | Where It Is | What It Does (In Simple Words) |
| :--- | :--- | :--- |
| **Top Bar (Command Bar)** | Top of the window | Pick your network adapter, enter the IP range to scan, click **Scan network**, or open **Export**, **Settings**, **Alerts**, and **About**. |
| **Left Menu (Navigation Rail)** | Left side | Switch between status filters (**All**, **Online**, **Offline**, **Free IP**, **Assets**) and open tools like **Asset management**, **Vendor configuration**, **Latency and jitter**, **Scan diff**, **History**, and **Watchdog**. |
| **Subnet Bar, Presets & Search** | Just above the table | Shows subnet utilization, quick filter chips (**Open Ports**, **Conflicts**), a **Presets** dropdown, and a real-time search box. |
| **Main Area (Table / Heatmap)** | Center | Shows your devices either as a **Table** (rows with columns) or a **16×16 Heatmap** (colored squares for every IP from `.1` to `.254`). |
| **Device Inspector** | Right side (opens on click) | Shows full details for the selected device (open ports, OS, MAC, vendor) plus one-click buttons like **Ping**, **Wake-on-LAN**, and **Tag as Asset**. |
| **Bottom Status Strip** | Bottom of the window | Shows live progress while scanning and short messages (for example, when a scan finishes or an IP is copied). |
| **Background Worker** | Runs quietly in Windows | Does the actual network scanning in the background without asking for Administrator permission, and keeps **Sentinel Watchdog** running if enabled. |

---

## 1. Quick Start: Scanning Your Network

![LAN Sentinel Device Ledger](images/field_instrument_enhanced_ledger.png)

### Why use it?
To get an accurate, real-time map of every IP address on your subnet — which hosts are online, which are offline from previous scans, and which IPs are free.

### How to use it
1. **Select Adapter**: Choose your active network interface from the **Adapter** dropdown in the top command bar. LAN Sentinel automatically fills in the matching subnet range (e.g., `192.168.1.1-254`).
2. **Edit Target Range (Optional)**: Enter any CIDR (`192.168.1.0/24`), IP range (`192.168.1.1-254`), or comma-separated targets. Use the `▾` button inside the target box to save or switch between **Saved Subnet Profiles**.
3. **Click `Scan network`** (or press `F5` / `Ctrl+R`):
   - Results stream live into the table as hosts respond.
   - Ports scanned come from your **Port scan range** in **System Configuration** (default: `21, 22, 80, 443, 445, 3389, 8080`).
   - Click **Stop scan** (or press `Esc`) at any time to cancel cleanly.

---

## 2. Device Ledger & Status Indicators

### Why use it?
The Device Ledger gives you a structured, searchable, sortable table of every discovered host with clear visual status badges.

### Status Vocabulary
| Glyph | Status | Meaning |
| :--- | :--- | :--- |
| `●` | **Online (Alive)** | Host responded to ARP, TCP quick probe, or ICMP Echo. |
| `◐` | **Offline (Known)** | Host was seen in a previous scan or registered in Asset Management, but is currently silent. |
| `◇` | **Free IP** | No response; unallocated address available for assignment. |
| `★` | **Starred Asset** | Device is registered in **Asset Management**. |

### How to filter & search
- Use the **Left Navigation Rail** chips (`All`, `Online`, `Offline`, `Free IP`, `Assets`) or the **Subnet Bar** quick chips (**Open Ports**, **Conflicts**) to filter by status.
- Use the **Presets** dropdown in the Subnet Bar to apply one-click filters:
  - `Presets: All` — Show all devices.
  - `Unknown MAC / Vendor` — Alive/offline hosts missing a resolved MAC or vendor.
  - `Open SSH / RDP` — Hosts with port `22` or `3389` open.
  - `Web Interfaces` — Hosts with port `80`, `443`, `8080`, or `8443` open.
  - `High Latency (>50ms)` — Online hosts with response time above `50 ms`.
  - `Asset Conflicts` — Hosts with Asset Management IP/MAC mismatches.
- Use the **Search bar** (`Ctrl+F`) above the table to filter instantly by IP, hostname, MAC address, vendor, or asset alias.

---

## 3. 16×16 Subnet Heatmap View

![16x16 Subnet Heatmap](images/field_instrument_enhanced_heatmap.png)

### Why use it?
When managing a `/24` subnet (`.1` to `.254`), a 16×16 visual matrix makes it effortless to spot IP clustering, free address blocks, and offline gaps at a glance.

### How to use it
1. Switch to the **Heatmap** view using the view toggle (`Ctrl+2`; press `Ctrl+1` to return to the Table).
2. Hover over any cell to see its IP, status, hostname, and latency.
3. Click any cell to select that host and inspect its details in the right-hand **Device Inspector**.

---

## 4. Device Inspector & Quick Actions

![Device Inspector Panel](images/field_instrument_enhanced_inspector.png)

### Why use it?
To view full hardware, port, OS, and asset details for a single device and run direct actions without leaving the main window.

### How to use it
1. Click any row in the table (or cell in the heatmap) and press `Space` (or click the inspector toggle) to open the **Device Inspector**.
2. Review **IP, MAC, Vendor, Hostname, OS / Device Type, Open Ports**, and **Asset Validation** status (`Match` or `Conflict`).
3. Run quick actions:
   - **Ping Host / Jitter Test**: Measure live latency and packet loss.
   - **Wake-on-LAN (WOL)**: Send a UDP magic packet to power on a sleeping machine by MAC address.
   - **Open HTTP / HTTPS / RDP / Copy IP & MAC**: Connect directly or copy identifiers.
   - **Register / Edit Asset**: Tag the device with a category, alias, and notes.

---

## 5. Asset Management (Corporate Inventory & Conflict Detection)

![Asset Management Dialog](images/field_instrument_assets.png)

### Why use it?
To maintain an authoritative registry of known workstations, servers, gateways, printers, and IoT devices — and automatically detect **IP/MAC conflicts** (e.g., if a registered MAC moves to a different IP, or another device claims a reserved IP).

### How to use it
1. Open **Asset management** from the Left Rail (or press `Ctrl+Shift+A`).
2. Add or edit assets with **MAC Address, Expected IP, Custom Alias, Category**, and **Notes**.
3. Manage custom categories (`Workstation`, `Server`, `Infrastructure / Gateway`, `Printer / Scanner`, `Storage / NAS`, `IoT / Embedded`, or your own).
4. During every scan, LAN Sentinel automatically compares discovered hosts against your Asset registry and flags any **Match** or **Conflict**.

---

## 6. Vendor Configuration (IEEE OUI Registry)

![Vendor Configuration Dialog](images/field_instrument_vendor.png)

### Why use it?
MAC address prefixes (OUI) identify hardware manufacturers (Cisco, Dell, Apple, Ubiquiti, etc.). Custom OUI entries let you label internal virtual machines, lab hardware, or newly released NICs.

### How to use it
1. Open **Vendor configuration** from the Left Rail.
2. Search the 115+ built-in IEEE OUI prefixes or add custom `XX:XX:XX` → `Vendor Name` mappings.
3. New and existing scans immediately resolve MAC vendors using your updated registry.

---

## 7. Latency, Jitter & Ping Diagnostics

![Latency and Jitter Diagnostics](images/field_instrument_jitter.png)

### Why use it?
A host being "Online" doesn't always mean the connection is healthy. Ping & Jitter profiling helps diagnose Wi-Fi interference, cable faults, and packet loss.

### How to use it
1. Open **Latency and jitter** from the Left Rail (or from a device's context menu / Inspector).
2. Enter or pick a target IP and configure the test duration (2–60 seconds).
3. Click **Start Ping** to watch live terminal output, then review the latency chart and KPI cards: **MIN, AVG, MAX, JITTER**, and **PACKET LOSS %**.

---

## 8. Scan Diff (Baseline Comparison)

![Scan Diff Dialog](images/field_instrument_diff.png)

### Why use it?
To quickly answer *"What changed on my network since yesterday or before maintenance?"*

### How to use it
1. Open **Scan diff** from the Left Rail.
2. Select a **Baseline Scan** and a **Current Scan**.
3. Review the categorized differences: **Newly Appeared Hosts**, **Disappeared / Offline Hosts**, **Status Changes**, and **IP/MAC/Port Changes**.

---

## 9. Scan History

![Scan History Dialog](images/field_instrument_history.png)

### Why use it?
Every completed manual scan and Watchdog sweep is archived in SQLite for auditing and trend review.

### How to use it
1. Open **Scan history** from the Left Rail.
2. Browse past sessions with timestamp, target range, duration, and Alive / Offline / Free counts.
3. Click any session to inspect its recorded hosts or load it as a reference.

---

## 10. IP History Tracker

![IP History Tracker Dialog](images/field_instrument_ip_history.png)

### Why use it?
To trace the timeline of a specific IP address across all scans — useful for spotting DHCP lease changes, rogue devices, or intermittent drops.

### How to use it
1. Open **IP history tracker** from the Left Rail.
2. Enter or select an IP address to view its complete chronological appearance log, MAC changes, and hostname history.

---

## 11. Sentinel Watchdog & Live Alerts

### Why use it?
Sentinel Watchdog monitors your subnet autonomously on a recurring schedule (even after you close the GUI window, if enabled) and alerts you immediately when an **unfamiliar MAC address** appears.

### How to use it
1. Click **Sentinel watchdog** in the Left Rail (or via the system tray menu) to activate continuous monitoring. Sentinel starts an initial sweep immediately (if no scan has run yet in the session) and automatically updates the main Device Ledger and Heatmap.
2. When an unfamiliar device joins the network, the **Alerts bell icon** in the top command bar lights up and (when enabled) a **Windows desktop toast notification** is shown from the system tray.
3. Click the **Alerts bell icon** to open the floating Alerts popover, review timestamps/IPs/MACs, trust a host, click an alert to jump straight to that device, or clear history.

---

## 12. System Configuration (Settings)

![System Configuration Dialog](images/field_instrument_settings.png)

### Why use it?
To tune scan speed, timeout sensitivity, port scan ranges, Watchdog intervals, UI density, and logging/maintenance.

### How to use it
1. Click the **Settings gear icon** in the top command bar.
2. Adjust:
   - **Scanning**: Concurrency (`10–512`), Socket probe timeout (`50–3000 ms`), and **Port scan range** (comma-separated ports or `start-end` ranges).
   - **Sentinel Watchdog**: Auto-start on launch, polling cycle interval (`10–300 s`), **Show desktop toast notifications for alerts**, and **Scheduled auto-scan** (`Off`, `15 min`, `30 min`, `1 hour`, or `6 hours` while the app is open).
   - **Appearance**: Table row height (`Comfortable` / `Compact`) and UI motion transitions.
   - **Data Retention & Maintenance**: Log level (`INFO` by default, or `DEBUG` / `WARNING` / `ERROR`; launch with `python main.py --debug` to force debug logging), **Background worker** status & **Restart worker**, **Open log file**, and **Compact SQLite DB**.

---

## 13. Exporting Reports (Excel, HTML, CSV)

### Why use it?
To share network audits, asset inventories, or free-IP lists with teammates or management.

### How to use it
- Click the **Export icon** in the top command bar (or press `Ctrl+E`) and choose:
  - **Excel Workbook (`.xlsx`)**: Multi-sheet styled report.
  - **Official HTML Report (`.html`)**: Standalone printable cartography audit report.
  - **CSV (`.csv`)**: Raw tabular export for scripts and spreadsheets.

---

## 14. Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `F1` | Open online User Guide in default browser |
| `F5` or `Ctrl+R` | Start or Stop network scan |
| `Ctrl+F` | Focus real-time device search bar |
| `/` | Focus target IP range input |
| `Ctrl+E` | Open Export menu |
| `Ctrl+1` / `Ctrl+2` | Switch between Table Ledger and 16×16 Heatmap |
| `Space` | Toggle Device Inspector panel |
| `Ctrl+Shift+A` | Open Asset Management |
| `Ctrl+Shift+D` | Open Discovered Devices summary |
| `Ctrl+C` / `Ctrl+Shift+C` | Copy selected device IP / MAC |
| `Esc` | Stop active scan or close overlays |

---

## 15. About LAN Sentinel & License

1. Click the **About** button in the top command bar to inspect:
   - **4-Stage Discovery & Resolution Pipeline** (`SendARP`, `Asyncio TCP + ICMP Echo`, `NetBIOS/mDNS/rDNS Resolver`, `Port Scanner & IEEE OUI DB`).
   - **Architecture & Privacy Guarantees** (zero-UAC separate background worker and 100% local SQLite storage with zero telemetry).
   - **System Environment & Active Configuration** (live worker PID, log level, scan parameters, DB stats, and one-click **Copy Diagnostics Summary**, **Open Log Folder**, **Open System Configuration**, and **User Guide & Help** browser link).
   - **Developer Profile & Field Releases** (links to `@spdigitalme`, GitHub Releases, and Issue Tracker).
2. **License**: LAN Sentinel is distributed as **Proprietary Freeware** — free for personal and internal organizational use (not open-source). See [LICENSE](../LICENSE) for full terms.
