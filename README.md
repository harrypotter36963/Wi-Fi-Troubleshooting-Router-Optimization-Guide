# Wi-Fi-Troubleshooting-Router-Optimization-Guide
A comprehensive, step-by-step repository for diagnosing slow Wi-Fi, clearing device bottlenecks, removing unauthorized users, and optimizing router channels on macOS and Windows.


Repository Structure

File

Description

mac-guide.md

macOS diagnostics, networkQuality tests, Wireless Diagnostics, and finding your router IP.

windows-guide.md

Windows 11 network resets, power-saving fixes, metered connection checks, and finding your router IP.

router-optimization.md

Logging into your router, kicking unknown devices properly, setting up Guest Wi-Fi, and tuning 2.4 GHz / 5 GHz channels.

Quick Diagnosis: Device vs. Network

Before diving into the guides, run a speed test on a phone standing right next to the router, then run the same test on your computer.

Phone is fast, computer is slow: The bottleneck is on your computer. Start with mac-guide.md or windows-guide.md.

Both are slow: The bottleneck is your router or ISP line. Start with the quick fixes below, then move to router-optimization.md.

Quick Fixes (No Router Access Required)

Switch to 5 GHz: Connect to the 5G / 5 GHz network if you are in the same room or one wall away. Use 2.4 GHz only for longer range through thick walls.

Pause background traffic: Temporarily disable VPNs/proxies and pause cloud syncs or large game/software downloads.

Power-cycle the modem/ONT and router:

Unplug the router first, then the modem/ONT.

Wait 60 seconds.

Plug the modem/ONT back in and wait until its status lights are solid.

Plug the router back in and wait for it to reconnect.

