# LINUX NETWORKING, NMAP & WI-FI MONITOR MODE
## Complete learning notes and practical guide

**System:** Ubuntu 22.04
**External Wi-Fi adapter:** TP-Link Archer T2U Plus
**Chipset:** Realtek RTL8821AU
**Driver:** rtw88_8821au
**Kernel:** 7.0.0-44-generic
**Internal Wi-Fi interface:** wlp3s0
**External Wi-Fi interface:** wlx1869458fdb01

---

# PART 1 — MY COMPUTER AND NETWORK ADAPTER

I have two wireless adapters.

### 1. Internal Wi-Fi adapter

- Interface: wlp3s0
- Driver: rtw89_8852be
- Chipset: Realtek RTL8852BE
- Connected to: iQOO Z10x 5G hotspot
- PHY: phy1

This adapter provides my internet connection. I want to keep it connected while experimenting with the external adapter.

### 2. External USB Wi-Fi adapter

- Model: TP-Link Archer T2U Plus
- Chipset: RTL8821AU
- USB ID: 2357:0120
- Interface: wlx1869458fdb01
- Driver: rtw88_8821au
- PHY: phy0

This is the adapter I use for monitor-mode experiments.

### Driver information

The Linux kernel already provides a driver called rtw88_8821au.

We verified that:

- The adapter is detected.
- Its firmware loads.
- The driver is loaded.
- It can scan for Wi-Fi networks.
- Its wireless capabilities advertise monitor-mode support.

We previously encountered an older third-party driver called 8812au. The in-kernel rtw88_8821au driver is currently working, so I should not randomly install or replace drivers.

---

# PART 2 — NETWORKING FUNDAMENTALS

### What is a network?

A network is a collection of devices that communicate with one another.

Examples:
- Laptop
- Smartphone
- Router
- Printer
- Server
- Smart TV

### What is an IP address?

An IP address identifies a device's network interface at the IP networking layer.

Example:

192.168.1.10

An IP address helps devices communicate across networks.

### What is a MAC address?

MAC stands for Media Access Control.

It is an address associated with a network interface.

Example:

18:69:45:8f:db:01

We saw MAC addresses in our Wi-Fi scan.

### What is a router?

A router forwards network traffic between different networks.

### What is a gateway?

A default gateway is the router or next-hop device that a computer uses to reach destinations outside its local network.

### What is a port?

A port identifies a particular application or service on a device.

Examples:

- Port 22: SSH
- Port 53: DNS
- Port 80: HTTP
- Port 443: HTTPS

### What is TCP?

Transmission Control Protocol.

TCP provides reliable, ordered communication between applications.

### What is UDP?

User Datagram Protocol.

UDP sends datagrams without TCP's connection and delivery guarantees.

### What is a subnet?

A subnet is a logical division of an IP network.

Example:

192.168.1.0/24

This represents a subnet with 256 total IPv4 addresses, conventionally 254 usable host addresses.

---

# PART 3 — WHAT IS NMAP?

Nmap stands for Network Mapper.

It is a network discovery and security auditing tool.

Nmap can help identify:

- Devices on a network.
- Open ports.
- Running services.
- Service versions.
- Some operating-system characteristics.

### Important Nmap terms

**Host discovery:** Finding which devices appear to be online.

**Port scanning:** Checking whether network ports are open, closed or filtered.

**Service detection:** Identifying services running on ports.

**Version detection:** Attempting to identify service software and versions.

**OS detection:** Attempting to identify an operating system from network responses.

**NSE:** Nmap Scripting Engine. It provides scripts for network discovery and security auditing.

### Nmap is different from monitor mode

Nmap works primarily at the IP networking layer.

Monitor mode works at the Wi-Fi radio and 802.11 frame layer.

Nmap does not require monitor mode.

---

# PART 4 — WHAT IS WI-FI MONITOR MODE?

Normally, a Wi-Fi adapter operates in managed mode.

Managed mode:
- Connects to a Wi-Fi access point.
- Authenticates with a network.
- Sends and receives ordinary network traffic.

Monitor mode:
- Listens to wireless frames.
- Does not need to associate with an access point.
- Can observe compatible wireless traffic on its tuned channel.

Monitor mode is useful for wireless troubleshooting, protocol learning and authorized wireless analysis.

### Managed versus Monitor

MANAGED:
The adapter connects to a Wi-Fi network.

MONITOR:
The adapter listens to wireless frames without joining the network.

### What are 802.11 frames?

802.11 is the family of standards used by Wi-Fi.

Important frame categories:

1. Management frames
2. Control frames
3. Data frames

### Management frames

These help wireless devices discover and establish connections.

Examples:

**Beacon:** An access point periodically announces its presence.

**Probe request:** A client searches for wireless networks.

**Probe response:** An access point responds to a probe request.

**Authentication:** A stage in establishing a wireless connection.

**Association:** A client requests to join an access point.

### Control frames

These help manage wireless communication.

Examples include ACK and RTS/CTS frames.

### Data frames

These carry network data between wireless devices.

---

# PART 5 — WI-FI CHANNELS

Wi-Fi uses radio frequencies divided into channels.

### 2.4 GHz

Examples:

- Channel 1: 2412 MHz
- Channel 6: 2437 MHz
- Channel 11: 2462 MHz

### 5 GHz

This band contains additional channels, subject to local regulatory restrictions.

### What is channel hopping?

A wireless adapter normally listens to a particular channel at a time.

Channel hopping means moving between channels to observe activity on different frequencies.

A capture can miss frames transmitted on another channel while the adapter is listening elsewhere.

### What is dBm?

dBm measures signal power.

Examples:

- -40 dBm: Strong signal.
- -60 dBm: Good signal.
- -75 dBm: Relatively weak signal.
- -90 dBm: Very weak signal.

A value closer to zero generally means a stronger signal.

---

# PART 6 — TOOLS INSTALLED

We installed these tools on Ubuntu.

### 1. Nmap

Purpose: Network discovery and port scanning.

Check installation:

nmap --version

### 2. Aircrack-ng

Purpose: Wireless auditing utilities.

Includes:
- airmon-ng
- airodump-ng
- aireplay-ng
- aircrack-ng

For our learning, we used airmon-ng and airodump-ng for interface inspection and passive observation.

Check:

sudo airmon-ng

### 3. Wireshark

Purpose: Graphical packet analyzer.

Launch:

wireshark

Check:

wireshark --version

### 4. tcpdump

Purpose: Terminal-based packet capture.

Check:

tcpdump --version

### 5. iw

Purpose: Inspect and configure wireless interfaces.

Examples:

iw dev

iw list

iw dev wlx1869458fdb01 info

### 6. rfkill

Purpose: Inspect or control wireless radio blocking.

Check:

rfkill list

### 7. tshark

Purpose: Command-line packet analyzer.

Check:

tshark --version

---

# PART 7 — INSTALLATION COMMANDS

Update Ubuntu's package list:

sudo apt update

Install the tools:

sudo apt install nmap aircrack-ng wireshark tcpdump tshark iw rfkill ethtool usbutils

Wireshark may ask:

Should non-superusers be able to capture packets?

Choose YES if I want packet capture permissions for members of the wireshark group.

Add my current user to that group:

sudo usermod -aG wireshark "$USER"

Log out and log back in for the group membership to take effect.

---

# PART 8 — IMPORTANT COMMANDS TO INSPECT WI-FI

### Show wireless interfaces

iw dev

### Show wireless capabilities

iw list

### Show wireless interface details

iw dev wlx1869458fdb01 info

### Show interface configuration

iwconfig

### Show network device status

nmcli device status

### Show Wi-Fi block status

rfkill list

### Identify drivers

sudo airmon-ng

### Check potentially interfering processes

sudo airmon-ng check

### Check loaded driver modules

lsmod | grep rtw88

### Inspect driver information

modinfo rtw88_8821au

---

# PART 9 — HOW I ENTERED MONITOR MODE

This is the practical procedure that worked on my system.

IMPORTANT:
My internal Wi-Fi is wlp3s0.
My external TP-Link adapter is wlx1869458fdb01.

Only change the external adapter.

### STEP 1 — Check the interfaces

iw dev

nmcli device status

Confirm:

wlp3s0 = internal Wi-Fi

wlx1869458fdb01 = external TP-Link adapter

### STEP 2 — Check Aircrack-ng

sudo airmon-ng

My output showed:

phy1  wlp3s0             rtw89_8852be
phy0  wlx1869458fdb01    rtw88_8821au

### STEP 3 — Check interfering processes

sudo airmon-ng check

We found:

- avahi-daemon
- NetworkManager
- wpa_supplicant

IMPORTANT:

Do not blindly run:

sudo airmon-ng check kill

It can stop NetworkManager and wpa_supplicant system-wide and disconnect the internal Wi-Fi connection.

### STEP 4 — Tell NetworkManager to leave the external adapter alone

sudo nmcli device set wlx1869458fdb01 managed no

Verify:

nmcli device status

Expected:

wlp3s0              connected
wlx1869458fdb01     unmanaged

### STEP 5 — Bring the external interface down

sudo ip link set wlx1869458fdb01 down

### STEP 6 — Change the interface type

sudo iw dev wlx1869458fdb01 set type monitor

### STEP 7 — Bring the interface up

sudo ip link set wlx1869458fdb01 up

### STEP 8 — Verify monitor mode

iw dev

Expected output includes:

Interface wlx1869458fdb01
    type monitor

### STEP 9 — Inspect the current channel

iw dev wlx1869458fdb01 info

My output showed:

type monitor
channel 1 (2412 MHz)
width: 20 MHz

This confirmed that monitor mode was successfully activated.

---

# PART 10 — MY FIRST WI-FI CAPTURE

We used:

sudo airodump-ng --band bg wlx1869458fdb01

This passively observed Wi-Fi activity in the 2.4 GHz band.

Press Ctrl+C to stop.

### Understanding the airodump-ng output

BSSID:
MAC address of the wireless access point.

PWR:
Received signal strength.

Beacons:
Number of beacon frames received.

#Data:
Number of data frames observed.

CH:
Wi-Fi channel.

MB:
Advertised maximum connection rate.

ENC:
Security protocol.

CIPHER:
Encryption algorithm.

AUTH:
Authentication method.

ESSID:
Wi-Fi network name.

### Example security information

WPA2 CCMP PSK

WPA2:
Wireless security protocol.

CCMP:
AES-based encryption mechanism.

PSK:
Pre-shared key authentication.

### Understanding the station table

BSSID:
Access point address.

STATION:
Client device MAC address.

PWR:
Signal strength.

Rate:
Observed transmission rate.

Lost:
Frames reported as lost.

Frames:
Number of observed frames.

Probes:
Network names included in observed probe requests.

(not associated):
The client was not associated with an access point in the captured frames. It does not necessarily mean the device is disconnected from Wi-Fi.

IMPORTANT:
Nearby MAC addresses and probe names can reveal information about other people's devices. Keep captures private and analyze only networks and devices you are authorized to examine.

---

# PART 11 — HOW TO EXIT MONITOR MODE

When finished, restore the external adapter to managed mode.

Use these commands in order:

### STEP 1

sudo ip link set wlx1869458fdb01 down

### STEP 2

sudo iw dev wlx1869458fdb01 set type managed

### STEP 3

sudo ip link set wlx1869458fdb01 up

### STEP 4 — Return NetworkManager control:

sudo nmcli device set wlx1869458fdb01 managed yes

### STEP 5 — Check:

iw dev

nmcli device status

If I want to connect the external adapter to a saved network, I can ask NetworkManager to activate it:

sudo nmcli device connect wlx1869458fdb01

The connection will only succeed if a suitable saved or otherwise configured network is available.

The internal adapter wlp3s0 should remain untouched throughout this procedure.

---

# PART 12 — TROUBLESHOOTING

### Problem: No wireless interface detected

Check:

lsusb

iw dev

rfkill list

### Problem: Adapter is blocked

Check:

rfkill list

If the adapter is soft-blocked:

sudo rfkill unblock wifi

### Problem: Monitor mode fails

Check:

sudo airmon-ng

iw list

Look for:

* monitor

under Supported interface modes for the external adapter's PHY.

### Problem: NetworkManager changes the mode

Check:

nmcli device status

Make sure the external adapter is unmanaged during monitor-mode experiments.

### Problem: No Wi-Fi networks appear

Check:

iw dev wlx1869458fdb01 info

Check which channel the adapter is listening on.

Make sure you are using the appropriate band and a locally permitted channel.

### Problem: Internet disconnects

Check:

nmcli device status

Make sure wlp3s0 is still connected.

Do not use system-wide process-killing commands just to configure the external adapter.

---

# PART 13 — IMPORTANT DIFFERENCES BETWEEN THE TOOLS

NMAP:
Finds IP hosts, open ports and services.

IW:
Inspects and configures wireless interfaces.

AIRMON-NG:
Helps manage monitor-mode configuration.

AIRODUMP-NG:
Observes wireless frames and access-point information.

WIRESHARK:
Visually analyzes captured packets.

TCPDUMP:
Captures and inspects packets from the terminal.

RFKILL:
Checks radio blocking.

These tools have different purposes. Nmap and monitor mode are not the same thing.

---

# PART 14 — MY LEARNING ROADMAP

I want to learn networking theory first and then practice.

Recommended order:

1. Networking fundamentals: IP, MAC, subnet, gateway.
2. TCP and UDP.
3. Ports and services.
4. Nmap basics.
5. Host discovery on my own network.
6. Port scanning on authorized devices.
7. Service and version detection.
8. Wi-Fi managed mode versus monitor mode.
9. 802.11 frame types.
10. Wi-Fi channels and frequencies.
11. Beacon and probe frame analysis.
12. Wireshark packet analysis.
13. TCP/IP packet structure.
14. Network troubleshooting.
15. Wireless security fundamentals.

---

# FINAL NOTES

My current working configuration:

Internal Wi-Fi:
wlp3s0

External USB Wi-Fi:
wlx1869458fdb01

External driver:
rtw88_8821au

External chipset:
RTL8821AU

Monitor-mode activation:
SUCCESSFUL

First passive Wi-Fi capture:
SUCCESSFUL

Nmap:
INSTALLED

Wireshark:
INSTALLED

Aircrack-ng:
INSTALLED

My goal is to understand Linux networking, Nmap, Wi-Fi protocols, packet analysis and wireless security through controlled experiments on my own equipment and networks for which I have permission.

END OF NOTES
