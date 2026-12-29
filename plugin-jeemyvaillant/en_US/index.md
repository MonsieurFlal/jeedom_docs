---
title: jeeMyVaillant for Jeedom
---

# jeeMyVaillant for Jeedom

<img src="https://raw.githubusercontent.com/MonsieurFlal/plugin-jeemyvaillant/beta/plugin_info/jeemyvaillant_icon.png" alt="jeeMyVaillant icon" width="80">

**Your Vaillant hot water and heating in Jeedom**, through your myVAILLANT account.
Available equipment and commands depend on your installation.
The interface currently uses French labels, shown below.

> **Beta version:** check changes in the myVAILLANT app, especially before
> using controls in your Jeedom scenarios.

## 1. Install and connect

**Requirements:** Jeedom 4.5+, Debian 12 or 13, Python 3.10+, a myVAILLANT
account with a compatible installation, and Internet access.

1. Install and enable **jeeMyVaillant**.
2. In its configuration, install the **dependencies** and wait for status OK.
3. Enter your email, password and account country in English
   (`france`, `belgium`…). Save.
4. Open the plugin page and click **Synchroniser**:
   detected equipment is created automatically.

Prefer the default **30-minute** refresh to limit requests.
Jeedom's five-minute cron checks whether a read is due; it does not query the
cloud every five minutes. **Désactivée** disables automatic refresh only.

## 2. Read and control

Open an equipment item and its **Commandes** tab. Information commands can
be used in Jeedom scenarios.

| Equipment | Functions available depending on the hardware |
|---|---|
| **DHW (ECS)** | Temperature, setpoint, mode; off, manual, scheduled, setpoint changes and boost. |
| **Heating zone** | Room temperature, mode; temporary setpoint and cancellation, mode changes. |
| **Installation, device, circuit, ventilation** | Information and states provided by the cloud. |

**Actualiser** refreshes all equipment on the account. Missing data retains
its last known value: check its collection date.

**Remember:** off mode is not an electrical shutdown. Cancel an active
*quick veto* before changing the heating mode. Temporary setpoints last
3 hours by default, with a 5–30 °C range in 0.5 °C steps.
A special function may prevent an action; a “standby” state alone does not
tell you whether the burner is running.

## 3. Edit schedules

The **Programmation** tab is available for compatible DHW equipment and zones.

1. Add or remove each day's slots, in order and without overlaps.
   Use **24:00** for the end of the day.
2. Click **Envoyer le programme** or **Sauvegarder** at the top of the page.
3. Wait for confirmation: Jeedom displays the schedule read back from the cloud.

> Saving replaces **the entire week**, without changing the mode.
> Heating slot setpoints may be blank if supported by the hardware,
> or set to 5–30 °C in 0.5 °C steps.

If reception is delayed, your edits are preserved. **Vérifier la réception**
reads only the schedule, without sending it again. If an app change causes a
conflict, check the current schedule before confirming its replacement.

After a plugin update, run **Synchroniser** once to initialize this verification.
Check the result in myVAILLANT too; schedule correspondence across daylight-saving
changes remains unverified.

## 4. Understand an error

| Situation | What to do |
|---|---|
| Connection fails | Check dependencies, credentials, country and Internet access. |
| HTTP 403 | Wait for the precautionary **30-minute** pause. It does not prove a quota overrun. |
| HTTP 429 | Wait **at least 3 hours**, or longer if requested by the cloud. |
| Action accepted but unconfirmed | Check myVAILLANT; for schedules, use **Vérifier la réception**. |

Pauses also block manual reads and actions.
**Actualiser le statut** checks Jeedom only, without a cloud request.
Remaining quota is unknown: avoid closely repeated attempts.

For details, consult the **`jeemyvaillant`** log, using debug level if needed.
Remove sensitive information before sharing it.

---

The plugin uses [myPyllant](https://github.com/signalkraft/myPyllant), a
community library not affiliated with Vaillant. It depends on an unofficial
cloud API; local access is not supported. The old `ecs_vaillant` plugin is
not migrated automatically.

[Beta changelog](changelog_beta) · [Stable changelog](changelog)
