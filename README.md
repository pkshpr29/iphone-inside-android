# iPhone Inside Android

### Don't switch to iPhone just because your kids did. A $20 self-hosted solution using hardware you may already own.

> Your Android stays in your pocket.
> Your iPhone stays at home.

<h2 align="center">iPhone in Action — on Android</h2>

<p align="center">
  <img src="demo1.jpeg" width="240" alt="Remote iPhone home screen"/>
  <img src="demo2.jpeg" width="240" alt="Remote navigation controls"/>
  <img src="demo4.jpeg" width="240" alt="Remote keyboard controls"/>
</p>

<p align="center">
  <em>Actual screenshots captured on a Google Pixel 9 Pro XL
  remotely controlling an iPhone 13.</em>
</p>

## Overview

iPhone Inside Android is a self-hosted remote control
solution that bridges the Android and Apple ecosystems
using an existing iPhone and Linux infrastructure.

The primary motivation is to help Android parents
manage native Apple Screen Time restrictions without
switching to an iPhone, purchasing a Mac, or subscribing
to third-party parental control services.

## Built for Just $20

The initial working prototype required approximately
$20 in additional hardware purchases:

- Apple Lightning Digital AV Adapter
- HDMI-to-USB capture adapter

The existing iPhone, Linux host, power supply and
other available accessories were reused.

No Mac Mini, paid remote desktop software, commercial
KVM appliance or parental control subscription was required.

## Features

- Live iPhone screen mirroring
- Remote Bluetooth mouse and keyboard control
- Remote unlocking using the owner's passcode
- Touch gestures and two-finger scrolling
- Installable Android Progressive Web App
- Native Apple Screen Time management
- Automatic Bluetooth reconnection
- On-demand video capture
- Secure HTTPS and VPN-based access
- No jailbreak required

## Architecture

The solution separates video capture from device control.

HDMI provides the display feed, while Bluetooth HID
provides keyboard and mouse interaction.

```mermaid
flowchart LR
    A["Android / Laptop"] <-->|HTTPS / VPN| B["Linux Host"]
    B -->|Bluetooth HID| C["iPhone"]
    C -->|HDMI| D["USB Capture Adapter"]
    D -->|USB Video| B
```

## Hardware Requirements

| Component | Tested Hardware |
| --- | --- |
| Apple device | iPhone 13 |
| Display adapter | Apple Lightning Digital AV Adapter |
| Video capture | MACROSILICON 345f:2109 HDMI-to-USB |
| Linux host | HP Elite Mini 600 G9 |
| Bluetooth | Intel Wi-Fi 6E AX211 Bluetooth |
| Hypervisor | Proxmox VE |
| Guest OS | Ubuntu 24.04 LTS |
| VM resources | 2 vCPU, 2 GB RAM, 20 GB disk |
| Android client | Google Pixel 9 Pro XL |

The solution reuses existing infrastructure and does
not require purchasing a Mac Mini or Raspberry Pi.

Proxmox is the tested deployment platform, but the
architecture is not inherently dependent on Proxmox.

## Deployment Options

A dedicated homelab or Proxmox server is not mandatory.

| Platform | Status |
| --- | --- |
| Proxmox with Ubuntu VM | Tested |
| Raspberry Pi 5 | Planned compatibility testing |
| Raspberry Pi 4 | Potentially compatible |
| Bare-metal Ubuntu or Debian | Potentially compatible |
| Existing Linux Mini PC | Potentially compatible |

A Raspberry Pi provides an alternative for users
who do not already operate a dedicated Linux server.

The host requires compatible Bluetooth Classic (BR/EDR)
support, USB video capture support and Linux.

Additional hardware costs apply if a Raspberry Pi
or another Linux host needs to be purchased.

The initial prototype was validated on Proxmox.
Other deployment platforms require further testing.

## Technology Stack

- Python and Flask
- Gunicorn and Nginx
- HTML, CSS and JavaScript
- Progressive Web App (PWA)
- Linux BlueZ and Bluetooth HID
- V4L2 and uStreamer
- systemd socket activation
- Let's Encrypt TLS
- WireGuard VPN

## Performance Optimization

| Metric | Original | Optimized |
| --- | --- | --- |
| Video resolution | 1080p | 720p |
| Frame rate | 30 FPS | 10 FPS |
| Measured bandwidth | 31.5 Mbps | 4.9 Mbps |
| Video capture | Continuous | On demand |

The optimized configuration reduces measured
streaming bandwidth by approximately 84%.

Video capture starts automatically when the remote
application is accessed and stops during idle periods.

Bluetooth remains available continuously, with
automatic reconnection when required.

## Use Cases

- Remote Apple Screen Time management from Android
- Remote access to a personally owned iPhone
- Repurposing an unused iPhone
- Mixed Apple and Android households
- Potential reuse of iPhones with damaged displays
- Remote accessibility and assistive interaction
- Homelab and self-hosting enthusiasts

## Compatibility and Limitations

The initial prototype has been tested with an iPhone 13.

Additional iPhone models, USB-C devices and devices
with damaged displays require further validation.

The device must be capable of booting, completing
initial configuration, providing external video output
and establishing Bluetooth connectivity.

The owner's known device passcode is required.

This project does not bypass Activation Lock,
unknown passcodes or other Apple security mechanisms.

## Security

- Private, self-hosted deployment
- Authenticated HTTPS access
- Remote connectivity through WireGuard VPN
- No public port forwarding required
- No jailbreak or modification of iOS
- No storage of iPhone passcodes in project configuration

## Project Status

### Working Prototype

- [x] HDMI screen capture
- [x] Bluetooth HID emulation
- [x] Remote unlocking and navigation
- [x] Android PWA installation
- [x] Touch and scroll gestures
- [x] Automatic Bluetooth reconnection
- [x] Secure remote connectivity
- [x] On-demand video capture
- [ ] Final end-to-end Screen Time approval validation
- [ ] Reproducible installation scripts
- [ ] Full source code release
- [ ] Installation documentation
- [ ] Demonstration video
- [ ] Additional device compatibility testing

## Acknowledgments

The Bluetooth HID implementation builds upon
[Ghosthand](https://github.com/orange0730/Ghosthand).

Thanks to the developers and communities behind
Proxmox, Ubuntu, BlueZ, uStreamer, Flask, Nginx,
systemd and WireGuard.

## Author

**Prakash Ramamurthy**

Solution Architect | Cloud & DevOps Engineer

[GitHub Profile](https://github.com/pkshpr29)

---

**Build. Experiment. Innovate.**
