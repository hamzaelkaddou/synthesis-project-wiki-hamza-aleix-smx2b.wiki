# Synthesis Project Wiki

> Authors: **Hamza El Kaddouri Chikhi** & **Aleix Moscoso Cubero**
> Course: Synthesis Project — NF1 Web Development · NF2 Introduction to Programming · NF3 Cloud Computing · NF4 Synthesis · NF5 Professional English
> Last updated: 21/09/2025

---

## How to paste this into Google Sites (read me first)

Markdown symbols (`#`, `**`, tables…) **don't render** if you paste raw text into Google Sites. Pick one of these workflows:

1. **Easy way** — open this file in a Markdown previewer (VSCode "Open Preview", or paste into https://stackedit.io). Copy from the *rendered* view → paste into Sites. Formatting is preserved.
2. **Cleanest way** — paste the rendered version into Google Docs first, fix anything that looks odd, then copy from Docs into Sites. Sites + Docs share the same editor, so it pastes 1:1.
3. **Manual way** — for each section below, create a new Sites page, set the heading, then copy the body text only and re-apply heading sizes from the Sites toolbar.

Each `═══ PAGE: ... ═══` marker below is the boundary for one Google Sites page.

---

═══════════════════════════════════════════════
**PAGE: HOME**
═══════════════════════════════════════════════

# Synthesis Project Wiki

## About this wiki

This wiki gathers the key terms and concepts we worked on across the five subjects of the Synthesis Project. Instead of listing definitions taken straight from a manual, each entry explains:

- **What the term means** — a short definition in our own words.
- **What we use it for** — the real reason a sysadmin, developer or support tech would care about it.
- **An example** — taken from class, from our setup, or from a tool we actually used.

We split the 15 macro-topics between the two of us. The split is shown below, and each entry is signed at the bottom with the initials of whoever wrote it.

## How the wiki is organised

Each macro-topic is a separate page. Inside the page you'll find:

1. A short intro to the topic.
2. **3–4 key terms** with definition, usage and example.
3. A final **exemplification** (a small practical artefact like a checklist, diagram, screenshot or code snippet) that ties the whole topic together.

If you're looking for a specific term, use the alphabetical glossary at the end.

## Work distribution

| Partner A — 7 topics | Partner B — 8 topics |
|---|---|
| 1. Hardware Setup & Safety | 4. Networking Basics & Incidents |
| 2. Reading Manuals & Documentation | 5. LAN Building & Configuration |
| 3. Operating Systems & Updates | 6. Network Troubleshooting |
| 7. Service Exploitation | 8. Office Tools & Backups |
| 9. Media & User Support | 11. Cloud & Virtualisation |
| 10. Web Apps and CMS | 12. Basic Programming |
| 13. Databases & Forms | 14. Version Control & Projects |
| | 15. Ethical Hacking & Security |

> Tip: keep a shared Google Doc with the agreed split so the jury sees clearly who did what during the defence.

---

═══════════════════════════════════════════════
**PAGE 1: Hardware Setup & Safety**
═══════════════════════════════════════════════

# 1. Hardware Setup & Safety

Before any line of code runs, the hardware has to be assembled and powered safely. This topic covers the basics of preparing a workstation: protecting components from static, identifying the parts inside a tower, and following a sensible installation order.

## ESD (Electrostatic Discharge)

A sudden flow of electricity between two objects with different electrical charges. A small spark you don't even feel can kill a RAM stick or a motherboard.

**What we use this idea for:** to justify why we wear an antistatic wrist strap, work on an antistatic mat, and touch the metal chassis before grabbing a component. ESD damage is silent — sometimes the part still works for weeks before dying.

**Example:** in the lab, before opening any PC, we connect the wrist strap to the PSU case (which is grounded through the wall socket). The first thing we touch inside the box is always a metal screw.

## Antistatic wrist strap

A band with a cable and a crocodile clip that keeps your body at the same electric potential as the equipment.

**What we use it for:** to avoid charging up while moving around — your chair, your jumper or the carpet can all build static.

**Example:** ours has a 1 MΩ resistor inside the cable. That's there to protect *you* in case the chassis is accidentally live; the resistor still lets static drain slowly to ground.

## POST (Power-On Self-Test)

The diagnostic routine the BIOS/UEFI runs as soon as you press the power button. It checks the CPU, RAM and basic peripherals before handing control to the bootloader.

**What we use it for:** as a first troubleshooting step. If POST fails, the OS isn't even the problem yet.

**Example:** three short beeps on an American Megatrends BIOS usually means a base 64K RAM failure. Reseating the modules fixes it half the time.

## PSU (Power Supply Unit)

The box that converts the AC from the wall socket to the different DC voltages the computer needs (+3.3V, +5V, +12V).

**What we use it for:** to feed motherboard, drives, fans and GPU. Choosing the right wattage and 80 PLUS certification matters for stability and electricity bills.

**Example:** for an office PC with an i5 and no dedicated GPU, a 450W Bronze PSU is more than enough. For a workstation with a mid-range GPU we'd go to 650W Gold.

## Exemplification — PC installation checklist

A short checklist we follow when assembling a new tower:

1. Workspace clear, antistatic mat down, tools ready.
2. Wrist strap on, clipped to the PSU chassis.
3. Install **CPU + heatsink** on the motherboard *outside* the case (easier access).
4. Install **RAM** in the correct dual-channel slots (usually A2 + B2).
5. Mount the motherboard on the standoffs.
6. Connect **24-pin** ATX and **8-pin** CPU power.
7. Install **M.2 SSD** before the GPU blocks the slot.
8. Plug SATA drives, route cables behind the tray.
9. Install the **GPU** last.
10. First boot **outside the case** to confirm POST before closing it.

═══════════════════════════════════════════════
**PAGE 2: Reading Manuals & Documentation**
═══════════════════════════════════════════════

# 2. Reading Manuals & Documentation

A big part of our job is reading. Manuals, README files, RFCs, vendor docs… learning to find what you need quickly is faster than asking around.

## `man` pages

The official Linux manual pages, accessible from the terminal with `man <command>`.

**What we use them for:** to look up options and syntax of a command without leaving the shell. Pages are split into sections (1: user commands, 5: file formats, 8: admin commands).

**Example:** `man 5 crontab` shows the file format for cron jobs, while `man 1 crontab` shows the command to edit them. Same name, different sections.

## README

A plain-text or Markdown file at the root of a project that explains what it is, how to install it and how to use it.

**What we use it for:** when we clone any repo from GitHub, the README is the first thing we open. A good README saves hours.

**Example:** the typical structure we follow in our own projects:

```
# Project name
Short description.

## Requirements
- Python 3.10+
- MySQL 8

## Installation
git clone ...
pip install -r requirements.txt

## Usage
python main.py

## Authors
```

## RFC (Request for Comments)

A formal document published by the IETF that defines how internet protocols work.

**What we use it for:** as the ultimate source of truth when there's a doubt about how a protocol should behave. They're free and public.

**Example:** RFC 2616 (now obsoleted by 7230–7235) defines HTTP/1.1. If your browser and your server disagree about a header, the RFC settles it.

## Markdown

A lightweight markup language that turns plain text with simple symbols (`#`, `*`, `-`) into formatted HTML.

**What we use it for:** writing READMEs, wiki pages, technical notes — anything that needs structure without opening Word.

**Example:** GitHub, GitLab, Notion and even Google Sites' embed blocks render Markdown. This wiki was drafted in Markdown before going into Sites.

## Exemplification — Linux manual summary

A one-page cheat sheet we made for the `man` command itself:

| Section | Contents | Example |
|---|---|---|
| 1 | User commands | `man 1 ls` |
| 2 | System calls | `man 2 open` |
| 3 | Library functions | `man 3 printf` |
| 5 | File formats | `man 5 passwd` |
| 7 | Conventions | `man 7 regex` |
| 8 | Admin commands | `man 8 mount` |


═══════════════════════════════════════════════
**PAGE 3: Operating Systems & Updates**
═══════════════════════════════════════════════

# 3. Operating Systems & Updates

The OS is the layer between hardware and applications. In this project we focused on Linux (Mint and a bit of Ubuntu Server), with Windows as a comparison.

## Kernel

The core of the operating system. It manages memory, processes, devices and the file system.

**What we use it for:** every program we run, from `ls` to a web browser, talks to the kernel through system calls.

**Example:** in Linux, `uname -r` shows the running kernel version, like `6.5.0-21-generic`. Updates that change this number usually need a reboot.

## Package manager

A tool that installs, updates and removes software in a controlled way, taking care of dependencies.

**What we use it for:** to avoid downloading random `.exe` or `.deb` files from the web. The package manager checks signatures and integrity.

**Example:** on Linux Mint, `sudo apt update` refreshes the package list, `sudo apt upgrade` actually installs the new versions. On Fedora it would be `dnf`, on Arch `pacman`.

## `sudo`

A command that lets a normal user run another command as root (administrator) for that single execution.

**What we use it for:** to follow the principle of least privilege — you stay as a normal user 99% of the time and only escalate when needed.

**Example:** `sudo apt install nginx` installs the web server. The system asks for *your* password (not root's), checks `/etc/sudoers`, and only then runs the command as root.

## Shell

The program that reads your commands and asks the OS to execute them. The default on most Linux distros is `bash`; many people now use `zsh`.

**What we use it for:** to script repetitive tasks, automate setups and remote-administer servers without a GUI.

**Example:** a tiny script we wrote to update and clean a system in one go:

```bash
#!/bin/bash
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
sudo apt clean
echo "System updated on $(date)"
```

## Exemplification — Linux Mint install + update tutorial

The steps we followed in class:

1. Download the ISO from the official mirror, check the SHA256 sum.
2. Flash a USB stick with **Rufus** (Windows) or `dd` (Linux).
3. Boot from USB, choose *Start Linux Mint*.
4. Run the installer, pick **timezone, keyboard, user**.
5. Choose disk partitioning — for the lab PCs we used "Erase disk and install".
6. Reboot, remove the USB.
7. First boot: open a terminal and run

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
8. Install useful tools: `sudo apt install git curl htop net-tools`.
9. Set up the firewall: `sudo ufw enable`.

---

═══════════════════════════════════════════════
**PAGE 4: Networking Basics & Incidents**
═══════════════════════════════════════════════

# 4. Networking Basics & Incidents

Connecting machines is the first step before any web app or cloud service exists. Here we cover the addresses, names and basic incident reporting that came up in NF3.

## IP address

A numeric identifier assigned to each device in a network. IPv4 uses 4 octets (`192.168.1.10`); IPv6 uses 8 groups of 4 hex digits.

**What we use it for:** to locate machines inside a network and across the internet. It's the equivalent of a postal address for data.

**Example:** in the classroom LAN our PCs get IPs in the range `192.168.1.20–192.168.1.50` from the router's DHCP pool. The router itself sits at `192.168.1.1`.

## Subnet mask

A 32-bit value that tells which part of an IP is the network and which is the host. Commonly written as `/24` (CIDR) or `255.255.255.0`.

**What we use it for:** to know which addresses are "local" (same subnet, direct delivery) and which need a gateway.

**Example:** with `192.168.1.10/24`, addresses `192.168.1.1` through `192.168.1.254` are in the same subnet; anything else goes through the gateway.

## DHCP (Dynamic Host Configuration Protocol)

A protocol that automatically assigns IP, mask, gateway and DNS to clients when they join a network.

**What we use it for:** so we don't have to configure every laptop by hand. The DHCP server keeps a pool of free addresses and leases them with an expiration.

**Example:** on the classroom router, the DHCP pool is `192.168.1.100–192.168.1.200`, lease 24 h. Outside that range, we set static IPs by hand for servers and printers.

## DNS (Domain Name System)

The service that translates human-readable names (`google.com`) into IP addresses (`142.250.184.14`).

**What we use it for:** because nobody wants to remember IPs. DNS is also used by mail servers (MX records) and many other services.

**Example:** `nslookup wikipedia.org` from a terminal shows the IPs Wikipedia is currently using, plus the DNS server that answered.

## Exemplification — IP setup + incident log

A short incident report template we use when something goes wrong on the LAN:

```
INCIDENT REPORT — #2024-014
Date / time:    2024-05-14, 10:35
Reported by:    P. García (lab PC-07)
Affected:       PC-07, no internet
Symptoms:       Browser shows DNS_PROBE_FINISHED_NO_INTERNET.
                Other PCs in the same row work normally.

Diagnosis:
- ipconfig /all -> IP 169.254.x.x (APIPA)
- DHCP did not assign an address
- Ethernet cable was loose at the wall plate

Actions taken:
- Re-seated RJ45 connector at the wall
- Released and renewed lease: ipconfig /release && ipconfig /renew
- New IP: 192.168.1.43

Resolution:    OK, 10:48
Time to fix:   13 minutes
Lessons:       Add cable check as step 1 in lab opening routine.
```


---

═══════════════════════════════════════════════
**PAGE 5: LAN Building & Configuration**
═══════════════════════════════════════════════

# 5. LAN Building & Configuration

A LAN (Local Area Network) is a group of devices connected in a limited area sharing the same physical infrastructure. In NF3 we built one with switches, a router and a couple of access points.

## Switch

A device that forwards frames between devices in the same LAN, based on their MAC addresses.

**What we use it for:** to connect multiple devices with cable in the same network segment. Unlike a hub, a switch only sends each frame to the port where the destination lives.

**Example:** a managed 24-port Cisco Catalyst lets us create VLANs and trunk ports. The unmanaged TP-Link in the back room just forwards traffic with no configuration.

## Router

The device that connects different networks (LAN ↔ internet, or LAN ↔ LAN) and decides where each packet goes.

**What we use it for:** as the gateway out of our LAN, and to apply NAT, firewall rules and port forwarding.

**Example:** the classroom router runs OpenWrt. It does NAT from `192.168.1.0/24` to the school's public IP, and forwards port 2222 to our internal Linux server for SSH practice.

## VLAN (Virtual LAN)

A logical separation of a physical network into multiple broadcast domains.

**What we use it for:** to isolate traffic between groups (students vs teachers vs printers) without buying separate hardware.

**Example:** on our Cisco switch:
- VLAN 10 → students
- VLAN 20 → staff
- VLAN 30 → IoT / cameras

Devices in VLAN 10 cannot ping devices in VLAN 30 unless the router explicitly routes between them.

## RJ45 + Cat6 cabling

The standard connector (RJ45) and cable category (Cat6) for wired Ethernet.

**What we use it for:** physical connectivity up to 1 Gbps over 100 m (10 Gbps up to 55 m).

**Example:** we crimped our own cables in class using the T-568B wiring standard. Pins from left to right with the clip facing down: orange/white, orange, green/white, blue, blue/white, green, brown/white, brown.

## Exemplification — LAN diagram

A simple star topology we drew for the lab:

```
        ┌─────────────┐
        │  Internet   │
        └──────┬──────┘
               │
        ┌──────┴──────┐
        │   Router    │  192.168.1.1
        │  (Gateway)  │
        └──────┬──────┘
               │
        ┌──────┴──────┐
        │   Switch    │  24 ports
        └─┬─┬─┬─┬─┬─┬─┘
          │ │ │ │ │ │
        PC-01..PC-06    Server  Printer
                       .10      .200
```

---

═══════════════════════════════════════════════
**PAGE 6: Network Troubleshooting**
═══════════════════════════════════════════════

# 6. Network Troubleshooting

When something doesn't work, having a fixed troubleshooting routine saves a lot of guessing. These are the tools we lean on first.

## `ping`

Sends an ICMP echo request to a target and waits for the reply. Measures round-trip time and packet loss.

**What we use it for:** as the very first test. If `ping 8.8.8.8` works but `ping google.com` doesn't, it's a DNS problem, not connectivity.

**Example:**

```
$ ping -c 4 8.8.8.8
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=11.9 ms
...
4 packets transmitted, 4 received, 0% packet loss
```

## `traceroute` (Linux) / `tracert` (Windows)

Shows the path packets take to reach a destination, hop by hop.

**What we use it for:** to find *where* a connection breaks. If you stop seeing replies at hop 4, the issue is between hop 3 and hop 4.

**Example:** `traceroute 8.8.8.8` from a lab PC typically shows ~12 hops. The first one is always our own gateway, `192.168.1.1`.

## `nslookup` / `dig`

Tools that query DNS servers directly to resolve names and check records.

**What we use it for:** to confirm that DNS is responding, and to see exactly which IP, MX or CNAME a name points to.

**Example:** `dig +short mx anthropic.com` returns the mail exchange servers for that domain.

## Packet loss

Percentage of packets that don't reach the destination. Above 1–2% sustained, calls start to break and games lag.

**What we use it for:** to characterise a connection quality problem (vs latency or bandwidth).

**Example:** in a `ping -c 100` test, 7 packets lost = 7% packet loss. A common cause is a damaged cable, a saturated link, or Wi-Fi interference.

## Exemplification — ping + traceroute explained

Output and reading from a real test in class:

```
$ ping -c 3 wikipedia.org
PING wikipedia.org (208.80.154.224): 56 data bytes
64 bytes from 208.80.154.224: icmp_seq=0 ttl=51 time=98.2 ms
64 bytes from 208.80.154.224: icmp_seq=1 ttl=51 time=97.8 ms
64 bytes from 208.80.154.224: icmp_seq=2 ttl=51 time=98.0 ms

$ traceroute wikipedia.org
 1  192.168.1.1     1.2 ms     <- our gateway
 2  10.0.0.1        4.5 ms     <- school border router
 3  84.88.x.x       8.9 ms     <- ISP edge
 4  *               *          <- hop hidden (filters ICMP)
 5  ae-0.equinix    45.0 ms    <- internet exchange in Madrid
 ...
12  208.80.154.224  98.0 ms    <- Wikipedia, Amsterdam
```

Reading: 98 ms latency is fine for a server in the Netherlands. The `*` at hop 4 doesn't mean it's broken — many routers are configured to ignore traceroute.

═══════════════════════════════════════════════
**PAGE 7: Service Exploitation**
═══════════════════════════════════════════════

# 7. Service Exploitation

"Service exploitation" here means *running services* — web, FTP, mail — not attacking them. This was the NF1 part where we got our own servers up.

## HTTP / HTTPS

The application-level protocol used to transfer web pages. HTTPS is HTTP wrapped in TLS for encryption.

**What we use it for:** every website on the public internet today should be HTTPS. HTTP is still common inside private networks.

**Example:** in our Apache setup we redirect every HTTP request (port 80) to HTTPS (port 443) with a `RewriteRule`.

## Apache HTTP Server

A free, modular web server, one of the most-used in the world.

**What we use it for:** to host static sites and PHP applications. Its config is based on `.conf` files inside `/etc/apache2/`.

**Example:** to enable a new site we drop a file into `sites-available/`, then `sudo a2ensite mysite.conf && sudo systemctl reload apache2`.

## Virtual host

A configuration block that lets one Apache or Nginx instance serve multiple domain names from the same IP.

**What we use it for:** so one VPS can host `proyecto1.com`, `proyecto2.com` and `proyecto3.com` without three separate servers.

**Example:**

```apache
<VirtualHost *:80>
    ServerName  proyecto1.local
    DocumentRoot /var/www/proyecto1
</VirtualHost>

<VirtualHost *:80>
    ServerName  proyecto2.local
    DocumentRoot /var/www/proyecto2
</VirtualHost>
```

## FTP / SFTP

File Transfer Protocol. FTP sends credentials in plain text (so we avoid it); SFTP runs over SSH and is encrypted.

**What we use it for:** to upload files to a web server. Most hosting providers now ship SFTP-only.

**Example:** from FileZilla we connect to our server on port 22, user `webadmin`, and drop files into `/var/www/html`.

## Exemplification — Apache configuration

The minimal `mysite.conf` we deployed in class:

```apache
<VirtualHost *:80>
    ServerAdmin     admin@localhost
    ServerName      mysite.local
    DocumentRoot    /var/www/mysite

    <Directory /var/www/mysite>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/mysite-error.log
    CustomLog ${APACHE_LOG_DIR}/mysite-access.log combined
</VirtualHost>
```
═══════════════════════════════════════════════
**PAGE 8: Office Tools & Backups**
═══════════════════════════════════════════════

# 8. Office Tools & Backups

Not everything is code. Day-to-day work in any company means spreadsheets, databases, templates and — please — backups.

## Spreadsheet formula

A computation written in a cell that returns a value or text, starting with `=`.

**What we use it for:** to automate calculations, lookups and validations in invoices, reports and budgets.

**Example:** in a small invoice, the VAT line is `=B5*0.21` and the total is `=B5+B6`. With `=VLOOKUP(A2, ProductList, 3, FALSE)` we fetch the price of a product from another sheet.

## Pivot table

A summary tool that groups, sums and averages large tables without writing formulas.

**What we use it for:** to turn 5 000 rows of sales into a one-screen report by region, month or salesperson.

**Example:** dragging "Region" to rows, "Month" to columns and "Amount" to values gives us monthly sales per region in a couple of clicks.

## 3-2-1 backup rule

A simple guideline: **3** copies of your data, on **2** different media, with **1** copy off-site.

**What we use it for:** to survive the obvious disasters (drive failure, ransomware, fire). Most data loss happens because there was only one copy.

**Example:** our setup at school: original on the workstation SSD, second copy on the NAS (different medium), third copy mirrored nightly to a cloud bucket (off-site).

## Database (relational, basic concept)

A structured store of data organised in tables (rows + columns) related to each other through keys.

**What we use it for:** for any application that has to store and query structured information — products, users, invoices, bookings.

**Example:** in LibreOffice Base we built a small "clients + invoices" database with two tables linked by `client_id`. A form let us insert new invoices without touching SQL.

## Exemplification — Invoice template with Calc/Excel formulas

A simplified template we used in class:

| Concept | Quantity | Unit price | Subtotal |
|---|---|---|---|
| Product A | 2 | 12.00 € | =B2*C2 |
| Product B | 5 | 4.50 € | =B3*C3 |
| **Subtotal** | | | =SUM(D2:D3) |
| **VAT (21%)** | | | =D4*0.21 |
| **TOTAL** | | | =D4+D5 |


---

═══════════════════════════════════════════════
**PAGE 9: Media & User Support**
═══════════════════════════════════════════════

# 9. Media & User Support

The "softer" but very real part of an IT job: writing manuals people can actually read, and handling support tickets without losing your patience.

## Helpdesk / ticketing system

A platform where users open requests and the IT team tracks, prioritises and closes them.

**What we use it for:** to avoid losing requests in email chains and to keep history of past incidents.

**Example:** we tried **GLPI** in class — open source, free, and used by lots of schools. Each ticket has a status (new, assigned, pending, solved), a priority, and a category.

## Knowledge base

A searchable repository of articles answering common questions and explaining recurring procedures.

**What we use it for:** so the same question isn't answered ten times by ten different technicians. A user can self-serve, and tier-1 support has a script to follow.

**Example:** "How to reset your school account password" — a single article with screenshots, linked from the helpdesk login screen, cuts down a third of all incoming tickets.

## Tier 1 / Tier 2 / Tier 3 support

The classical escalation model. Tier 1 handles common, scripted problems; Tier 2 deals with harder, technical ones; Tier 3 is engineers and vendor support.

**What we use it for:** to scale a support team without burning out the senior people on password resets.

**Example:** Tier 1 — "have you restarted it?". Tier 2 — checking server logs and applying a patch. Tier 3 — opening a case with Microsoft because the bug is in their product.

## Screencast

A recorded video of the screen, often with voice-over, used to explain a procedure.

**What we use it for:** for visual learners and for procedures where a written manual is too long.

**Example:** we recorded a 3-minute screencast with **OBS Studio** showing how to connect to the school VPN from a Windows laptop. Saved support a lot of repeated explanations.

## Exemplification — user manual page

The structure we follow for every manual entry:

```
TITLE: How to connect to the school Wi-Fi (BYOD)
AUDIENCE: Students bringing their own laptop.
PRE-REQS: Active school account, Windows 10/11 or macOS 12+.

STEPS:
1. Click the Wi-Fi icon, choose "ALUMNES".
2. Username: <yourcode>@school.example
3. Password: your school portal password.
4. Accept the certificate from "ca.school.example".

TROUBLESHOOTING:
- "Wrong password" -> check Caps Lock; reset on portal.
- "Cannot connect" -> forget the network and try again.

LAST UPDATED: 2024-05-10 by IT support
```


---

═══════════════════════════════════════════════
**PAGE 10: Web Apps and CMS**
═══════════════════════════════════════════════

# 10. Web Apps and CMS

A CMS (Content Management System) is software that lets you build and maintain a site without coding every page. WordPress is the dominant one in the world (powers around 40% of sites).

## CMS (Content Management System)

A platform with a database backend, an admin panel and a frontend that renders the content.

**What we use it for:** so non-developers can publish articles, pages and media; and so we don't reinvent login, comments, search and forms from scratch.

**Example:** WordPress, Joomla, Drupal, Strapi, Ghost. WordPress is the easiest entry point; Strapi is "headless" and modern.

## Plugin

A small piece of software that adds a feature to a CMS without touching its core.

**What we use it for:** to add SEO, forms, security, backups, e-commerce… without writing PHP ourselves.

**Example:** in our WordPress site we installed **Contact Form 7** for the contact form, **Yoast SEO** for meta tags, and **UpdraftPlus** for automatic backups.

## Theme

A set of templates and styles that defines the look and layout of a CMS site.

**What we use it for:** to change the design without rewriting the content. A theme can be free or paid, and most can be customised through the admin panel.

**Example:** we used the free **Astra** theme as a base and overrode colours and fonts through the customiser, no code needed.

## LAMP stack

The classic combination behind PHP-based sites: **L**inux + **A**pache + **M**ySQL + **P**HP.

**What we use it for:** to host WordPress, Joomla, Moodle and many traditional applications. Each piece is open source.

**Example:** on our lab server we installed it with:

```bash
sudo apt install apache2 mysql-server php php-mysql libapache2-mod-php
```

After that, WordPress is just unzipping the official package into `/var/www/html`.

## Exemplification — WordPress site with contact form

The minimum recipe for a working site:

1. `sudo apt install` LAMP packages.
2. `sudo mysql_secure_installation` and create a `wordpress` database + user.
3. Download WordPress, extract into `/var/www/html`.
4. Open the site in a browser, follow the installer.
5. Choose a theme (Astra), create the pages "Home / About / Contact".
6. Install the **Contact Form 7** plugin.
7. Paste `[contact-form-7 id="X" title="Contact form 1"]` in the Contact page.
8. Test by submitting and confirming the email arrives in the admin inbox.


---

═══════════════════════════════════════════════
**PAGE 11: Cloud & Virtualisation**
═══════════════════════════════════════════════

# 11. Cloud & Virtualisation

Virtualisation lets one physical machine run several "virtual" ones. Containers go a step further by sharing the host kernel. Cloud providers sell both, by the minute.

## Hypervisor

The software layer that creates and runs virtual machines. Two types: **Type 1** runs directly on the hardware (ESXi, Proxmox); **Type 2** runs on top of a normal OS (VirtualBox, VMware Workstation).

**What we use it for:** to run multiple OS instances on one physical machine — labs, test environments, isolated services.

**Example:** in class we used **VirtualBox** (Type 2) on our Windows machines to host an Ubuntu Server VM where we practised SSH and Apache.

## Virtual Machine (VM)

A full simulated computer, with its own virtual CPU, RAM, disk and network card, running its own OS.

**What we use it for:** when we need full OS isolation (different kernel, different libraries, full network stack).

**Example:** our Ubuntu Server VM has 2 vCPU, 4 GB RAM, 20 GB disk, bridged network so it gets its own IP on the LAN.

## Container (Docker)

A lightweight package that includes an application and its dependencies, sharing the host kernel. Starts in seconds, uses minimal resources.

**What we use it for:** for portable, reproducible deployments. The same container runs the same way on a laptop, a server or AWS.

**Example:**

```bash
docker run -d -p 8080:80 --name web nginx
```

That single line gives us an Nginx server on port 8080.

## `docker-compose.yml`

A YAML file that describes a multi-container application. One command brings everything up.

**What we use it for:** when we need more than one container together (typically a web app + a database).

## Exemplification — docker-compose for WordPress + DB

```yaml
version: "3.8"
services:
  db:
    image: mariadb:10.6
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data:
```

`docker compose up -d` and we have WordPress at `http://localhost:8080`.


---

═══════════════════════════════════════════════
**PAGE 12: Basic Programming**
═══════════════════════════════════════════════

# 12. Basic Programming

NF2 in one page: the building blocks every program is made of. We used Python because the syntax doesn't get in the way of the concepts.

## Variable

A name that points to a value stored in memory.

**What we use it for:** to give meaning to values and to reuse them.

**Example:**

```python
vat_rate = 0.21
price = 100
total = price * (1 + vat_rate)
```

`vat_rate`, `price` and `total` are variables; the code reads like a sentence.

## Function

A block of reusable code that takes inputs, does something, and (optionally) returns a value.

**What we use it for:** to avoid copy-pasting code, and to give a name to a piece of logic.

**Example:**

```python
def vat(amount, rate=0.21):
    return amount * (1 + rate)

print(vat(100))       # 121.0
print(vat(100, 0.10)) # 110.0
```

## Conditional (`if` / `elif` / `else`)

A structure that runs different code depending on a condition.

**What we use it for:** to take decisions inside a program.

**Example:**

```python
age = 20
if age < 18:
    print("Minor")
elif age < 65:
    print("Adult")
else:
    print("Senior")
```

## Loop (`for` / `while`)

A structure that repeats a block of code.

**What we use it for:** to process collections, to retry until a condition is met, to keep a server running.

**Example:**

```python
for n in range(1, 6):
    print(n, "squared is", n*n)
```

## Exemplification — Python VAT calculator + password validator

```python
# vat_calculator.py
def calculate_total(base, rate=0.21):
    return round(base * (1 + rate), 2)

if __name__ == "__main__":
    base = float(input("Net amount: "))
    print(f"Total with VAT: {calculate_total(base)} €")
```

```python
# password_validator.py
import re

def is_strong(pw: str) -> bool:
    if len(pw) < 8:
        return False
    if not re.search(r"[A-Z]", pw):
        return False
    if not re.search(r"[a-z]", pw):
        return False
    if not re.search(r"\d", pw):
        return False
    if not re.search(r"[^\w\s]", pw):
        return False
    return True

pw = input("Choose a password: ")
print("Strong" if is_strong(pw) else "Too weak")
```

---

═══════════════════════════════════════════════
**PAGE 13: Databases & Forms**
═══════════════════════════════════════════════

# 13. Databases & Forms

Most real applications boil down to: a form on the front, a database on the back, some logic in between. We focused on MySQL + PHP because they pair well and are everywhere.

## SQL (Structured Query Language)

The standard language for querying and modifying relational databases.

**What we use it for:** to create tables, insert data, retrieve it, update and delete it.

**Example:**

```sql
SELECT name, email
FROM users
WHERE active = 1
ORDER BY name;
```

## Primary key / Foreign key

A **primary key** uniquely identifies each row in a table. A **foreign key** is a column in one table that references the primary key of another, linking them.

**What we use it for:** to keep data consistent — no orphan invoices pointing at non-existent clients.

**Example:**

```sql
CREATE TABLE clients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);

CREATE TABLE invoices (
    id INT PRIMARY KEY AUTO_INCREMENT,
    client_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (client_id) REFERENCES clients(id)
);
```

## CRUD

The four basic operations on data: **C**reate, **R**ead, **U**pdate, **D**elete.

**What we use it for:** to describe the minimum feature set of almost any application. If your form supports CRUD, you can manage the data.

**Example:** in SQL — `INSERT`, `SELECT`, `UPDATE`, `DELETE`. In a REST API — `POST`, `GET`, `PUT/PATCH`, `DELETE`.

## Prepared statement

A way to send SQL to the database with placeholders, so user input never gets concatenated directly.

**What we use it for:** to prevent **SQL injection** — one of the oldest and most common web attacks.

**Example:** in PHP with PDO:

```php
$stmt = $pdo->prepare(
    "SELECT id FROM users WHERE email = ? AND password_hash = ?"
);
$stmt->execute([$email, $hash]);
```

The driver, not us, handles escaping.

## Exemplification — PHP form connected to MySQL

```html


    
    
    
    Send

```

```php
<?php
// contact.php
$pdo = new PDO("mysql:host=localhost;dbname=site;charset=utf8mb4",
               "siteuser", "secret");
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$stmt = $pdo->prepare(
    "INSERT INTO messages (name, email, body) VALUES (?, ?, ?)"
);
$stmt->execute([
    $_POST["name"],
    $_POST["email"],
    $_POST["message"],
]);

echo "Thanks, we'll get back to you soon.";
```


═══════════════════════════════════════════════
**PAGE 14: Version Control & Projects**
═══════════════════════════════════════════════

# 14. Version Control & Projects

Once more than one person touches a file, you need version control. Git is the standard; GitHub the most popular hosting. For the project itself, a Gantt chart keeps everyone on schedule.

## Git

A distributed version-control system. Every clone of the repository is a full copy with the entire history.

**What we use it for:** to track changes, work in parallel without overwriting each other, and roll back when we break something.

**Example:** the workflow we use:

```bash
git status                     # what changed
git add file.php               # stage
git commit -m "fix login bug"  # commit locally
git pull --rebase              # bring others' changes
git push                       # publish
```

## Repository

A folder under Git control. Contains the working files plus a hidden `.git/` with the full history.

**What we use it for:** as the unit of a project. Each application or library lives in its own repo.

**Example:** our project repo on GitHub: `synthesis-project-2024`, with branches `main` (stable) and `dev` (in progress).

## Branch

An independent line of development that can later be merged back.

**What we use it for:** to work on a feature or a fix without breaking `main`. When ready, we open a **pull request** to merge.

**Example:**

```bash
git checkout -b feature/contact-form   # create + switch
# ...work, commit...
git push -u origin feature/contact-form
# open PR on GitHub, request review, merge
```

## Gantt chart

A bar chart showing tasks against a timeline, with dependencies.

**What we use it for:** to plan a project, see what blocks what, and check during the project if we're on schedule.

**Example:** for this synthesis project we drew one with five rows (Research, Wiki content, Site build, Defence prep, Buffer) over four weeks. Each bar shows start and end; arrows show that "Site build" can't start before "Wiki content" is at least 70 % done.

## Exemplification — Git commit log + Gantt chart


```
*   a1b2c3d (HEAD -> main) Merge pull request #12 from feature/contact-form
|\
| * 9f8e7d6 Add CSS for contact form
| * 4c5b6a7 Add PHP handler
|/
* 1234567 Update README
```



═══════════════════════════════════════════════
**PAGE 15: Ethical Hacking & Security**
═══════════════════════════════════════════════

# 15. Ethical Hacking & Security

Security is not an add-on you bolt on at the end. We covered both the technical side (firewalls, monitoring) and the legal one (GDPR).

## Firewall

A device or software that filters network traffic based on rules.

**What we use it for:** to allow only the traffic we want and block everything else. The default policy on a sensible firewall is **deny**.

**Example:** with `ufw` on our Linux server:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp      # SSH
sudo ufw allow 443/tcp     # HTTPS
sudo ufw enable
sudo ufw status verbose
```

## Penetration testing

An authorised simulated attack on a system to find vulnerabilities before a real attacker does.

**What we use it for:** to validate that the security controls actually work. It's always done with written permission — otherwise it's a crime, not a pentest.

**Example:** we used **Kali Linux** in a virtual lab to scan a vulnerable VM (Metasploitable) with `nmap` and exploit a known weakness in an old FTP service. All inside our own VirtualBox network.

## GDPR

The EU's General Data Protection Regulation, in force since 2018. It defines how personal data of EU residents must be collected, stored and processed.

**What we use it for:** as the legal backbone of any web form, database or service that handles user data. Fines can reach 4% of annual global turnover.

**Example:** our project contact form follows three GDPR basics — explicit consent checkbox, link to a privacy policy, and a contact for the user to request deletion of their data.

## Two-factor authentication (2FA)

A login method that requires two of three factors: something you know (password), something you have (phone, token), something you are (fingerprint).

**What we use it for:** to make stolen passwords useless on their own.

**Example:** GitHub now requires 2FA on every account. We use the **Authy** mobile app: it generates a 6-digit TOTP code that rotates every 30 seconds.

## Exemplification — firewall rule + GDPR mini case

**Firewall rule — before / after.**

```bash
# BEFORE — everything open
sudo ufw status
Status: inactive

# AFTER — only what we need
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw enable

sudo ufw status numbered
[ 1] 22/tcp    ALLOW IN  Anywhere
[ 2] 443/tcp   ALLOW IN  Anywhere
```

**GDPR mini case.**

A school sends end-of-year photos by email, attached as a single ZIP, with all student emails in the *To:* field instead of *BCC:*.

- Breach: personal data (email addresses) shared with third parties without consent.
- Article 5(1)(f) GDPR — integrity and confidentiality.
- Recommended action: notify the school's Data Protection Officer, document the incident, send a corrective email asking recipients to delete the original, train staff on BCC for distribution lists.


---

═══════════════════════════════════════════════
**PAGE: GLOSSARY**
═══════════════════════════════════════════════

# Glossary (alphabetical index)

In Sites, link each term back to its full entry on the corresponding topic page.

Apache · Branch · Cat6 · CMS · Container · CRUD · Database · DHCP · DNS · Docker · ESD · Firewall · FTP · Function · GDPR · Gantt chart · Git · Helpdesk · Hypervisor · IP address · Kernel · LAMP · Loop · `man` pages · Markdown · MySQL · Package manager · Penetration testing · `ping` · Pivot table · Plugin · POST · Prepared statement · Primary key · PSU · Repository · RFC · RJ45 · Router · Screencast · Shell · SQL · Subnet mask · `sudo` · Switch · Theme · Tier 1/2/3 · `traceroute` · Two-factor authentication · Variable · Virtual host · Virtual Machine · VLAN · 3-2-1 backup

---

═══════════════════════════════════════════════
**PAGE: SOURCES**
═══════════════════════════════════════════════

# Sources

Replace this list with the ones you actually used.

- Official `man` pages on our Linux Mint lab installs.
- Mozilla Developer Network — https://developer.mozilla.org
- The Linux Documentation Project — https://tldp.org
- The Docker docs — https://docs.docker.com
- WordPress Codex — https://wordpress.org/documentation
- AEPD (Spanish DPA) summaries of GDPR — https://www.aepd.es
- Class notes and slides from NF1–NF5 (2024 / 2025).

---
