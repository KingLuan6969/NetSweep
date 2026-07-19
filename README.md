NetSweep
LAN / IP Network Scanner for Windows Built with C# + WinForms on .NET 8 · by Luan van Niekerk

NetSweep is a lightweight Windows tool that sweeps your local network — or a remote machine network over a VPN — and lists every connected device in seconds. It ships as a single self-contained .exe: nothing to install or configure.

Features
Parallel scanning — multi-threaded sweep of a full subnet in seconds.
Adapter auto-detect — fills the IP and subnet from your active network card.
Vendor lookup — built-in IEEE OUI database names manufacturers offline, industrial makers included.
Identify over VPN — names Siemens & Rockwell gear via EtherNet/IP + S7 where ARP can't reach.
CSV + PDF export — one-click spreadsheet or printable report.
Single-file build — self-contained .exe, no installation.
Quick start
Choose your network. Pick your connection from the Network dropdown; its IP and subnet mask fill in automatically. Click Save to set the scan target. (Save only sets the range to scan — it never changes your real adapter settings.)
Run the scan. Click Scan Network to sweep every host in the subnet. Tune Timeout and Threads as needed. Rows appear live; click Stop (or press Esc) to cancel.
Review & export. Each row shows IP, hostname, MAC, vendor, status and response time. Export CSV and Export PDF unlock once a scan finishes.
Act on a device. Right-click (or double-click) any row to copy its IP/MAC, open http://<ip> in your browser, or send a Wake-on-LAN packet.
Scanning over a VPN
Through an eWON / IXON tunnel, MAC, vendor and hostname come back blank because ARP can't cross a router. Keep Identify devices (EtherNet/IP + S7) ticked — it's on by default — to ask each device directly:

EtherNet/IP (UDP 44818): Rockwell / Omron return vendor + product.
S7 (TCP 102): Siemens PLCs & HMIs return their module type or order number.
Over a slow tunnel, drop Threads to ~24 so devices aren't dropped.

Tips
Run as administrator for full access to ARP data and reliable MAC/vendor detection on local networks.
Vendor data is built in — the IEEE database ships inside the .exe. Drop an oui.csv beside it to update.
About
Product	NetSweep v1.0.0
Type	LAN / IP network scanner
Developer	Luan van Niekerk
Built with	C# + WinForms on .NET 8
Vendor data	IEEE OUI database, embedded in the exe
Release notes — v1.0.0
First public release.

Parallel subnet sweep with adjustable timeout and thread count
Automatic adapter detection (IP + subnet auto-fill)
Offline vendor lookup via embedded IEEE OUI database (industrial makers included)
Device identification over VPN via EtherNet/IP (UDP 44818) and S7 (TCP 102)
Per-device actions: copy IP/MAC, open in browser, Wake-on-LAN
CSV and PDF export
Single self-contained .exe — no installation required
