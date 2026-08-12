---
layout: page
title: Support
permalink: /support/
---

# Meshstrava Support

Meshstrava records GPS positions received from Meshtastic radios, provides offline waypoint navigation, and exports activities as GPX files.

## Quick connection checklist

1. Pair the radio in the phone's Bluetooth settings or the official Meshtastic app first.
2. Keep the Meshtastic app disconnected while Meshstrava connects; only one app can usually hold the Bluetooth connection at a time.
3. In Meshstrava, tap **Connect** and select the paired radio.
4. Take the radio outside with a clear view of the sky for its first satellite fix.
5. Leave **Track a different mesh device** off when recording the connected radio itself.

## No GPS fixes

- Confirm the connected radio actually has GPS hardware and that GPS is enabled.
- Allow several minutes for a cold GPS start outdoors.
- Check the connected radio under **Settings & help → Connected radio check**.
- Use **Radio setup wizard** for recommended private-channel and GPS settings. Event-managed firmware may intentionally protect some settings.

## Report a problem

Open a [Meshstrava support issue](https://github.com/altarr/meshstrava-releases/issues/new) and include:

- phone model and operating-system version;
- radio model and Meshtastic firmware version;
- what you tapped and what happened;
- the exact error message, if one appeared.

Do not post channel keys, passwords, precise private locations, or other secrets in a public issue.

## Hardware note

Meshtastic-compatible radios from many manufacturers can work. Meshstrava was primarily tested with LowMesh hardware. [LowMesh devices](https://shop.lowmesh.com/?ref=meshstrava) are optional; using this referral link may help support development.
