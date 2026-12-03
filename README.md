<h1 align="center">Lantern Pro - Cross-Platform Web Proxy Client for Windows 10/11</h1>

<p align="center"><i>Lantern Pro is a proxy client that routes your Windows traffic through servers you configure, with per-app split tunneling and live connection diagnostics. It is used by people who need to reach blocked sites, keep browsing private on untrusted networks, or run separate routes for separate programs.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Lantern Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://abena883.github.io/lantern-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Lantern Pro

Lantern Pro is a web proxy client for Windows from the Lantern project. It connects your machine to proxy servers you set up yourself, supporting several protocols in one place rather than locking you to a single one. Unlike a browser extension, it works at the system level, so every program on the machine can use the tunnel, not just one tab.

It was built for networks where access is restricted or monitored, and for people who want a private route out without changing how they browse. On Windows it sits in the system tray, hands traffic to your chosen proxy, and lets you carve out exceptions for apps that should connect directly. It runs alongside your antivirus, firewall, and normal browser without needing to replace any of them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.0 GHz or faster |
| RAM | 2 GB | 4 GB or more |
| Network | Any active internet connection | Wired or stable Wi-Fi with low latency |
| Storage | 150 MB free space | 500 MB free space |
| Protocol support | One configured proxy server | Two or more servers across different protocols |

## What It Does

* Routes system-wide traffic through the proxy servers you configure, covering browsers and desktop apps alike.
* Connects to servers over multiple protocols, so you can use the one your provider or network supports.
* Splits traffic per application, letting chosen programs bypass the tunnel and connect directly.
* Tests each server on demand and reports latency, so you can pick the fastest working route.
* Shows live connection status and error messages in a diagnostics panel while the tunnel is active.
* Remembers server profiles and switch between them without re-entering settings each time.
* Restores your normal network settings when you disconnect or close the program.

## Why It's Useful

When a site is blocked at the network level, a browser extension often is not enough, because the block applies to the whole machine and to apps that never touch a browser. Lantern Pro moves that traffic at the system level, so a desktop chat client or a game launcher reaches the same server a browser does. That matters when the thing you need is not a web page.

On public Wi-Fi, the traffic leaving your laptop is visible to anyone on the same network. Running your connection through a proxy you control keeps that traffic off the local wire, and per-app rules mean you can exclude things like local file sync that do not need to leave the network. It is a way to be selective instead of turning everything on or off.

Diagnosing a failed connection is usually the slow part. Lantern Pro surfaces the error and the server response in its status panel instead of failing silently, so you can tell whether the server is down, the protocol is wrong, or the network is blocking the port. That saves the guesswork of testing settings one at a time.

## Getting Started

1. Download the installer from the releases page and run it, then launch Lantern Pro from the Start menu.
2. Open the server list and click Add Server to enter the address, port, and protocol for a proxy you have access to.
3. In Settings > Routing, choose system-wide mode, or pick per-app mode and select which applications should bypass the tunnel.
4. Click Connect on your server profile and watch the status panel until it reports the tunnel is active.
5. Open a browser and load a site you know is normally blocked, or check the diagnostics panel to confirm traffic is flowing through the proxy.

## Common Tasks

**Add a second proxy server.** Open the server list, click Add Server, and fill in the details for the new endpoint. It appears alongside your existing profiles, and you can switch between them with a single click.

**Exclude an app from the tunnel.** Switch to per-app routing in Settings > Routing and move the application into the direct list. That app then uses your normal connection while everything else stays on the proxy.

**Check why a connection failed.** Open the diagnostics panel while the tunnel is active and read the last error entry. It names the failing stage, such as handshake or authentication, which tells you whether to check the server, the password, or the network.

**Test server speed before committing.** Select a server in the list and click Test to measure its latency. The result updates in the panel, so you can compare candidates and connect to the fastest one.

## FAQ

### Can Lantern Pro route only some apps through the proxy?

Yes. Per-app routing lets you choose which applications use the tunnel and which connect directly, and the choice is saved with the profile.

### Does Lantern Pro work with proxies I already pay for?

It does. You configure the server address, port, and protocol yourself, so any proxy endpoint you have credentials for can be added as a profile.

### What happens to my network settings when I close the program?

Lantern Pro restores the normal system network configuration on disconnect or exit, so the machine returns to its direct connection.

### Can I keep several server profiles for different networks?

Yes. Profiles are stored locally and listed together, letting you switch between, for example, a home server and a travel server without retyping settings.

## Notes

Lantern Pro is a product of the Lantern project. Windows is a trademark of Microsoft Corporation. Protocol names and third-party service marks belong to their respective owners.