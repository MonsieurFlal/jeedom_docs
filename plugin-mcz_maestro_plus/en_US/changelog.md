---
title: Changelog — MCZ Maestro+
permalink: /plugin-mcz_maestro_plus/en_US/changelog
---

# Changelog — MCZ Maestro+

## 1.0.0

First stable release.

- Connection to the MCZ Maestro+ cloud, stove discovery, and synchronization
  of the equipment and commands advertised by each model.
- Automatic information updates every minute and a **Refresh** command for an
  immediate read.
- Conditional commands for on/off, setpoint, modes, Start/Stop, timer, power,
  T1/T2 temperatures, alarm acknowledgement, and clock synchronization.
- Start/Stop settings: delays from 0 to 30 minutes in 5-minute steps and
  hysteresis from 0 to 10 °C in 1 °C steps, within model limits.
- MCZ model export to diagnose a stove's capabilities and commands.
- MCZ credentials protected with Jeedom's native encryption and polling
  alerts limited to avoid repeated messages during temporary incidents.
