# SC300 Remote Manager

A private-network management dashboard for Android TV devices using ADB,
Tailscale, and controlled remote-view tooling.

[Launch the interactive product demo](https://ayoubodf-dev.github.io/sc300-remote-manager-showcase/)

![SC300 Remote Manager dashboard](docs/images/demo.png)

## Highlights

- Saved and discovered Android TV devices
- ADB connection and device-status controls
- Controlled remote-view sessions
- APK installation, reboot, and screenshot actions
- Private-network deployment model

## Architecture

```mermaid
flowchart LR
    Dashboard["Management dashboard"] --> Service["Private Node.js service"]
    Service --> VPN["Tailscale network"]
    VPN --> ADB["ADB control"]
    VPN --> View["Controlled remote view"]
    ADB --> Device["Android TV device"]
    View --> Device
```

## Source availability

The implementation is private and proprietary. This public repository contains
documentation and sanitized product media only.

Copyright © 2026 Ayoub Odf. All rights reserved.
