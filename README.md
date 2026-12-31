# iPhone Inside Android

### Don't switch to iPhone just because your kids did.

> Your Android stays in your pocket.
> Your iPhone stays at home.

## Overview

iPhone Inside Android is a self-hosted remote control
solution that bridges the Android and Apple ecosystems
using an existing iPhone and Linux infrastructure.

The primary motivation is to help Android parents
manage native Apple Screen Time restrictions without
switching to an iPhone, purchasing a Mac, or subscribing
to third-party parental control services.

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
    A[Android / Laptop] <-->|HTTPS / VPN| B[Linux Host]
    B -->|Bluetooth HID| C[iPhone]
    C -->|HDMI| D[USB Capture Adapter]
    D --> B
