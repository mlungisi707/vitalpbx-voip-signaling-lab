<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:F97316,100:BE185D&height=200&section=header&text=VitalPBX%20VoIP%20Lab&fontSize=44&fontColor=ffffff&desc=Debian%2012%20PBX%20%7C%20Two%20SIP%20Extensions%20%7C%20Wireshark%20Proof&descSize=18&descAlignY=65)

![VitalPBX](https://img.shields.io/badge/VITALPBX-4.5.4-F97316?style=for-the-badge)
![Asterisk](https://img.shields.io/badge/ASTERISK-20.21.0-BE185D?style=for-the-badge)
![Debian](https://img.shields.io/badge/DEBIAN-12%20BOOKWORM-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VIRTUALBOX-BRIDGED-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![SIP](https://img.shields.io/badge/SIP-PJSIP%20UDP%205060-F97316?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/EVIDENCE-SIP%20%2B%20RTP%20CAPTURE-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

**A two-extension PBX built from nothing and proven with a real call and a packet capture.** Each result points to a screenshot, and the problems that came up are written down with their fixes.

</div>

---

## 01 · 🎯 Lab objective
![bar](https://img.shields.io/badge/LAB%20OBJECTIVE-F97316?style=for-the-badge)

A PBX (Private Branch Exchange) is a phone system that connects extensions inside an organization and routes calls between them. VitalPBX is a PBX built on Asterisk, with a web interface for managing extensions, trunks, and call routing. Engineers use software PBXs like this because they replace expensive proprietary phone hardware and let you design, test, and troubleshoot call flows on ordinary servers.

The goal of this lab was to deploy VitalPBX on a Linux server, register two extensions on different physical devices, make calls between them, and troubleshoot the problems that came up along the way.

---

## 02 · 🧭 Network design
![bar](https://img.shields.io/badge/NETWORK%20DESIGN-BE185D?style=for-the-badge)

The server is a Debian 12 (Bookworm) 64-bit virtual machine running in Oracle VirtualBox on a Windows laptop. VitalPBX 4.5 runs on top of it, using Asterisk 20.21.0 as its telephony engine. The VM's network adapter is set to Bridged mode, which attaches the VM directly to the laptop's physical network adapter. The home router's DHCP server then gives the VM its own address on the same network as the laptop and phone.

```
            [ Home router / DHCP ]
                      |
        +-------------+--------------+
        |                            |
 Laptop (Windows)              Smartphone
 192.168.18.106                192.168.18.25
 MicroSIP (ext 101)            Sipnetic (ext 102)
 Wireshark
        |
   (bridged adapter)
        |
 VitalPBX VM (Debian 12)
 192.168.18.142
```

| Device | Role | Address | Software |
|---|---|---|---|
| VitalPBX VM | PBX server (interface `enp0s3`) | 192.168.18.142/24 | Debian 12, VitalPBX 4.5, Asterisk 20.21.0 |
| Laptop | Extension 101 "Laptop" and packet capture | 192.168.18.106 | MicroSIP, Wireshark |
| Smartphone | Extension 102 "Phone" | 192.168.18.25 | Sipnetic |

---

## 03 · 🛠️ Installation
![bar](https://img.shields.io/badge/DEBIAN%20THEN%20VITALPBX-F97316?style=for-the-badge)

The server was built in two stages: first a minimal Debian 12 system, then VitalPBX on top of it.

For the Debian stage, a Debian 12 netinst ISO was booted in the VM using the Graphical Install option. The hostname was set to `vitalpbx` and the domain to `lab.local`, giving the fully qualified name `vitalpbx.lab.local`. A non-administrative user was created (`labadmin`). For storage, the guided partitioning option was used on the whole virtual disk (`/dev/sda`, about 87 GB) with all files in one ext4 partition plus a 1 GB swap partition. The package mirror was `deb.debian.org` with no HTTP proxy, and the popularity-contest survey was declined. In software selection, the Debian desktop environment and GNOME were unticked, and SSH server and standard system utilities were ticked, so the result is a headless server. The GRUB boot loader was installed to `/dev/sda`.

Once the system booted, the OS version was confirmed from the console:

```
cat /etc/os-release
```

This showed Debian GNU/Linux with `VERSION_ID="12"`, which is the version VitalPBX 4.5 requires. The VitalPBX installer was then downloaded from the official VitalPBX repository, made executable, and run as root:

```
wget https://repo.vitalpbx.com/vitalpbx/v4.5/pbx_installer.sh
chmod +x pbx_installer.sh
./pbx_installer.sh
```

The script installs and configures VitalPBX and its dependencies, then reboots the machine. After the reboot the VM showed the VitalPBX console, and the web interface loaded in a browser at `http://192.168.18.142`.

---

## 04 · ☎️ Extensions
![bar](https://img.shields.io/badge/PJSIP%20EXTENSIONS-BE185D?style=for-the-badge)

An extension is the internal number a phone or softphone registers as, so that other extensions can call it. Two extensions were created in the VitalPBX web interface, both using the PJSIP channel driver, which is Asterisk's current SIP stack and handles each registration as a separate "contact" on the extension.

| Extension | Name | Device | App | Network |
|---|---|---|---|---|
| 101 | Laptop | Windows laptop | MicroSIP | Same laptop that hosts the VM |
| 102 | Phone | Android phone | Sipnetic | Home Wi-Fi |

Both softphones use the PBX address `192.168.18.142` as the server, the extension number as the username, the extension's secret as the password, and UDP on port 5060 as the transport. The extension passwords are deliberately not listed in this repository.

---

## 05 · 📸 Evidence
![bar](https://img.shields.io/badge/SCREENSHOTS%20IN%20ORDER-F97316?style=for-the-badge)

The screenshots follow the lab in order: the server, the two registered extensions, the call test, and the packet capture. All image files are in the `images/` folder.

### Server and environment

<p align="center">
<img src="images/01-virtualbox-vm-hardware-specs.png" width="85%" alt="VirtualBox VM hardware"><br>
<em>Figure 1: VirtualBox settings for the VitalPBX VM. It has 2048 MB of RAM, 2 CPU cores and a Bridged Adapter (Intel PRO/1000). Bridged mode lets the VM get its own address from the home router instead of sitting behind the host's NAT.</em>
</p>

<p align="center">
<img src="images/02-linux-cli-system-banner.png" width="85%" alt="Linux console banner"><br>
<em>Figure 2: Server console after login. The banner shows Debian GNU/Linux 12 (bookworm), VitalPBX 4.5.4-2, Asterisk 20.21.0 and the server address 192.168.18.142.</em>
</p>

<p align="center">
<img src="images/03-vitalpbx-gui-dashboard.png" width="85%" alt="VitalPBX dashboard"><br>
<em>Figure 3: VitalPBX web dashboard at http://192.168.18.142. It shows system usage and service status. The PJSIP card reads "2 Registered / 8 Unregistered": the 8 are old contacts left by the apps tried earlier (see section 07).</em>
</p>

<p align="center">
<img src="images/04-vitalpbx-extensions-table.png" width="85%" alt="Extensions list"><br>
<em>Figure 4: Extensions list with the two extensions created for the lab, 101 - Laptop and 102 - Phone.</em>
</p>

### Registered endpoints

<p align="center">
<img src="images/05-microsip-endpoint-registration.png" width="85%" alt="MicroSIP registered"><br>
<em>Figure 5: MicroSIP on the laptop. The green "Online" status at the bottom shows extension 101 is registered. The VitalPBX Extensions Status page is behind it.</em>
</p>

<p align="center">
<img src="images/06-sipnetic-mobile-registration.jpg" width="40%" alt="Sipnetic registered"><br>
<em>Figure 6: Sipnetic on the phone. The green check next to 102@192.168.18.142 shows extension 102 is registered. This is the app where the transport was set to UDP, which fixed the "unavailable" problem in section 07.</em>
</p>

### Call test

<p align="center">
<img src="images/07-phone-receving-call-ringing.jpg" width="40%" alt="Phone ringing"><br>
<em>Figure 7: Extension 101 (Laptop) calls extension 102. The phone shows the incoming call, "Ringing...".</em>
</p>

<p align="center">
<img src="images/08-phone-call-connected-state.jpg" width="40%" alt="Call connected on the phone"><br>
<em>Figure 8: Call connected. The phone shows an active call with a running timer (0:50).</em>
</p>

<p align="center">
<img src="images/09-microsip-incoming-call-toast.png" width="85%" alt="Incoming call on the laptop"><br>
<em>Figure 9: Call in the opposite direction. MicroSIP on the laptop shows an incoming call from 102 to 101, so calling works both ways.</em>
</p>

<p align="center">
<img src="images/10-vitalpbx-active-call-telemetry.png" width="85%" alt="Active call on the dashboard"><br>
<em>Figure 10: Active call on the PBX. While MicroSIP is connected to 102 (0:23), the dashboard shows 1 active call.</em>
</p>

### Packet capture (Wireshark)

Wireshark ran on the Windows laptop, capturing on the Wi-Fi adapter with the display filter `sip || rtp`. Because the VM is bridged, the PBX traffic goes out through this adapter, so the capture sees the PBX and the phone talking.

<p align="center">
<img src="images/11-wireshark-pre-call-registration.png" width="85%" alt="Registration handshake"><br>
<em>Figure 11: The phone (192.168.18.25) registering with the PBX. REGISTER, then 401 Unauthorized, then REGISTER again, then 200 OK. The 401 is normal: the server challenges the client, and the client repeats the request with its credentials. The OPTIONS requests every 30 seconds are the PBX checking that the phone is still reachable.</em>
</p>

<p align="center">
<img src="images/12-wireshark-active-rtp-streams.png" width="85%" alt="RTP media stream"><br>
<em>Figure 12: Voice traffic during the call. RTP packets (G.711 PCMU codec) flow both ways between the PBX and the phone, about 20 ms apart. RTP carries the voice, separate from the SIP signaling that sets up the call.</em>
</p>

<p align="center">
<img src="images/13-wireshark-post-call-termination.png" width="85%" alt="Call teardown"><br>
<em>Figure 13: Call teardown. The PBX sends BYE to the phone and the call ends. The phone's last voice packets then arrive at a closed port, so the PBX replies with ICMP "port unreachable". This is normal after a call.</em>
</p>

<p align="center">
<img src="images/14-wireshark-voip-call-session-log.png" width="85%" alt="Wireshark VoIP calls"><br>
<em>Figure 14: Wireshark's VoIP Calls view. One call from "Laptop" (sip:101) to the phone's registered contact for 102, duration 00:00:51, 8 SIP packets, state COMPLETED, result INVITE 200.</em>
</p>

### Demo video

A recording of the full call flow, from the idle registered state, through a call from 101 to 102 and the RTP traffic during it, to the call ending cleanly:

[Watch the live call demo on YouTube (unlisted video)](https://youtu.be/wjGlunrJwM8)

---

## 06 · 🛡️ Security: the VitalPBX firewall
![bar](https://img.shields.io/badge/WHITELIST%20AND%20BLACKLIST-BE185D?style=for-the-badge)

VitalPBX includes its own firewall with whitelist and blacklist handling for source IP addresses. This matters on a PBX because SIP servers are constantly probed and attacked from the internet, so the system blocks addresses that look abusive.

In this lab, the phone's address (`192.168.18.25`) had ended up in the firewall's blacklist, most likely after repeated failed registration attempts. While it was blocked, the phone could not register at all, no matter which app or settings were used. Adding the phone's IP to the whitelist fixed registration, and also stops the same block from returning.

---

## 07 · 🔧 Troubleshooting matrix
![bar](https://img.shields.io/badge/PROBLEMS%20AND%20FIXES-F97316?style=for-the-badge)

| Symptom | Cause | Fix |
|---|---|---|
| Installer failed with "unable to resolve host address" | Wrong URL (`githubusercontent.com`) and an old script name (`vps.sh`). DNS was working. | Use the official `pbx_installer.sh` from `repo.vitalpbx.com` |
| Phone could not register | The phone's IP was in the VitalPBX firewall blacklist | Add `192.168.18.25` to the whitelist |
| Call from 101 to 102 failed with "unavailable" | Zoiper chose TCP and could not be changed, but the PBX used UDP | Use Sipnetic and set the transport to UDP |
| More registered contacts than devices | Each app registers from its own port, and old contacts stay until they expire | Check the Asterisk CLI instead of the dashboard counter |

**Installer command.** The first command failed because `githubusercontent.com` is not a real download host; GitHub serves raw files from `raw.githubusercontent.com`. Changing the nameserver with `echo "nameserver 8.8.8.8" > /etc/resolv.conf` did not help, because DNS was not the problem. To prove DNS worked, `ping -c 2 raw.githubusercontent.com` and `nslookup raw.githubusercontent.com` both succeeded and resolved to `185.199.110.133`. The script name in that command (`vps.sh`) also belongs to an older VitalPBX install method, so the current official installer was used instead (section 03).

**Phone could not register.** To separate network problems from SIP problems, the phone's browser opened `http://192.168.18.142` and the VitalPBX login page loaded. That proved the phone had network access to the PBX, which pointed at the firewall. The phone's address was found in the blacklist and whitelisted, and registration then succeeded (section 06).

**"Unavailable" on calls.** The softphone on the phone showed "Account is ready" but the PBX disagreed. The Asterisk CLI showed the problem:

```
asterisk -rvvvvv
pjsip show contacts
```

Extension 102's contact was `Unavail` and its address ended with `transport=TCP`. The Asterisk log showed `PJSIP_ETPNOTSUITABLE` ("Unsuitable transport selected") when the PBX tried to check that contact. The first softphone (Zoiper) chose TCP automatically through its setup wizard and did not let the transport be changed, while the PBX was set for UDP. Sipnetic lets the transport be set by hand, and choosing UDP fixed it. After that, calls worked in both directions.

**Stale registrations.** After trying several apps (Zoiper, Linphone, then Sipnetic), the dashboard showed more contacts than there were devices (Figure 3). A PJSIP contact stays in the PBX until its registration expires, even if the app is closed. The Asterisk CLI is the reliable view, and the stored contacts can be listed with:

```
database show registrar/contact
```

A stale entry can be removed with `database del registrar/contact <key>`, using the key from that list. In this lab the old entries simply expired on their own, and the dashboard counter lagged behind the CLI.

---

## 08 · 🧾 Scope and files
![bar](https://img.shields.io/badge/HONEST%20LIMITS-BE185D?style=for-the-badge)

This is a VoIP fundamentals lab on a home network. It covers a PBX install, PJSIP extensions, calls in both directions, firewall handling, and SIP and RTP analysis in Wireshark.

It does **not** cover:

| Not covered | Note |
|---|---|
| QoS / DSCP marking | Planned, but not completed. The setting was not found in the VitalPBX web interface during this lab. |
| Voice VLAN | The lab runs on a flat home network. |
| Outside SIP trunk | Only the two internal extensions were tested. |
| Encrypted calls (TLS / SRTP) | Signaling used UDP and voice used plain RTP. |

Files in this repository:

```
vitalpbx-voip-signaling-lab/
├── README.md
├── configs/
│   └── commands.txt      every command used in this lab (no passwords)
└── images/               14 numbered evidence screenshots
```

<div align="center">

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:F57C00,100:AD1457&height=180&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=28&fontColor=ffffff&fontAlignY=58&desc=Network%20Engineer%20%7C%20Johannesburg%2C%20South%20Africa%20%7C%20VitalPBX%20VoIP%20Signaling%20Lab&descSize=14&descAlignY=78)

</div>

</div>
