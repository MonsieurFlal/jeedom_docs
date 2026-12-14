---
title: MCZ Maestro+ for Jeedom
---

# MCZ Maestro+ for Jeedom

This guide walks you through installing and using the plugin. It is also
intended for people who are new to Jeedom.

[View the changelog](changelog)

## What does this plugin do?

The plugin connects Jeedom to the account used by the **MCZ Maestro+** app. It
discovers the stoves associated with the account, retrieves their information,
and offers the commands supported by each stove model.

The connection runs directly between Jeedom and the MCZ cloud. Home Assistant,
MQTT, jMQTT, and Docker are not required. The stove must, however, be reachable
through the MCZ cloud service; this plugin does not control it over the local
network.

Available commands depend on the model reported by MCZ, so two stoves may not
show exactly the same commands.

## Before you begin

You need:

- Jeedom 4.4 or later;
- an MCZ stove compatible with Maestro+ and already linked to the MCZ app;
- the email address and password for your MCZ account;
- Internet access from Jeedom and the PHP cURL extension.

No daemon or additional package needs to be installed.

## Install the plugin from GitHub

In Jeedom, open **Plugins → Plugin Management → Install from GitHub**, then
enter the following information:

| Field | Value |
|---|---|
| Plugin logical ID | `mczmaestro` |
| User or organization | `MonsieurFlal` |
| Repository name | `plugin-mcz_maestro_plus` |
| Branch | `Stable` |
| Token | Leave blank if the repository is public |

Start the installation, then enable the plugin if Jeedom does not do so
automatically. `mczmaestro` is the Jeedom plugin ID, not the GitHub repository
name.

The `Stable` branch provides stable version 1.0.0. The `beta` branch is for
testing and may change before updates reach Stable.

## Initial setup

### 1. Save your MCZ account

Open **Plugins → Plugin Management → MCZ Maestro+ → Configuration**. Enter the
email address and password used in the MCZ app, then use Jeedom's standard
save button.

These are not your Jeedom credentials. Jeedom's native encryption protects
them, and the plugin does not write them to its logs.

### 2. Discover your stoves

Open **Plugins → Energy → MCZ Maestro+**, then click **Synchronize**.

The plugin connects to your MCZ account, finds the stoves, and creates a Jeedom
equipment for each one. The result reports how many were created and how many
were already present. If synchronization fails, check the `mczmaestro` log
under **Analysis → Logs** and verify your credentials.

You can run **Synchronize** again after an update or when commands are missing.
Synchronization adds available commands without deleting your equipment or
custom commands.

### 3. Open a stove's page

On the MCZ Maestro+ page, click the tile for your stove. General equipment
settings are in the **Equipment** tab; measurements and actions are listed in
**Commands**.

Some commands are hidden from the dashboard by default. They remain in the
**Commands** list; enable **Display** to show them on the Jeedom dashboard.

## Understanding and using commands

### Measurements and stove status

Information commands display values returned by the MCZ cloud, such as:

- room temperature and setpoint;
- detailed status and current mode;
- on/off and Start/Stop status;
- timer status;
- fan speed, power, and alarm;
- flue-gas temperature;
- Start/Stop delays and hysteresis.

Not every value is available for every model or in every cloud response. A
missing value is not replaced with zero; Jeedom keeps the last known value.

### Automatic updates and the “Refresh” button

For each enabled piece of equipment, Jeedom queries the MCZ cloud
automatically **once per minute**. **Refresh** in the command list requests an
immediate read instead of waiting for the next scheduled poll.

The read does not guarantee that the stove will return every possible field.
It updates commands only for information actually present in the MCZ response.

### Control commands

When the model reports the corresponding capability, synchronization may
create these actions:

| Jeedom action | Purpose |
|---|---|
| **Turn on / Turn off** | Request that the stove start or stop |
| **Change setpoint** | Set the target room temperature |
| **Manual, auto, comfort, overnight, or turbo mode** | Select a mode offered by the model |
| **Enable / Disable StartStop** | Enable or stop Start/Stop regulation |
| **Enable / Disable timer** | Enable or disable the schedule already configured in the MCZ app |
| **Change T1 / T2 temperature** | Set the timer's reduced and comfort temperatures |
| **Change manual power** | Choose a power level if supported by the stove |
| **Acknowledge alarm** | Send the alarm acknowledgement command to the stove |
| **Synchronize date and time** | Send Jeedom's time to the stove |

The turn-on and turn-off buttons are separate commands. Choose the action you
want explicitly; do not treat them as a toggle button.

The setpoint, T1, and T2 sliders are normally limited to 5–40 °C in 0.5 °C
steps. Manual power uses levels 1 to 5. The model may impose narrower limits.

The schedule's days and times are configured in the MCZ app and cannot be
edited from Jeedom. The plugin can only enable or disable the existing schedule
and, when available, change T1 and T2.

Fan speed may appear as an information measurement. Fan-speed control is
available in the `beta` branch, but not in stable version 1.0.0.

### Start/Stop delays and hysteresis

If the model reports these settings, Jeedom creates an information command
and a setting slider for each:

- **Start delay** and **stop delay**: 0 to 30 minutes in 5-minute steps.
  Jeedom converts the value to seconds when sending it to MCZ.
- **Negative and positive hysteresis**: 0 to 10 °C in 1 °C steps.

The model's limits are checked before sending a value. After a successful MCZ
cloud response, the Jeedom information command immediately displays the value
that was sent. If MCZ later includes it in the status response, the next poll
updates the command with the reported value.

### Send an action from Jeedom

If the command is visible on the dashboard, use its button or slider. Otherwise:

1. open the stove's equipment tile;
2. click **Commands**;
3. find the action and use **Test** to run it;
4. to keep the action handy, enable **Display** in the command options.

Actions are sent to the MCZ cloud and may take a short time to take effect.
They do not change other Jeedom command settings such as history, name, or
display.

## What does “Export model” do?

**Export model**, at the top of the plugin page next to **Synchronize**, is a
diagnostic tool. It retrieves the technical model descriptions associated
with your equipment, including setting groups, sensors, permitted values, and
mappings. This information can help explain why a command is missing or help
add support for a model.

To use it:

1. make sure your MCZ credentials are saved and your equipment has been
   synchronized;
2. return to the main **MCZ Maestro+** page;
3. click **Export model** and wait for the read to finish;
4. the JSON appears selected in a large text box;
5. copy it (`Ctrl+C` on Windows/Linux or `⌘C` on Mac) and paste it into your
   support request.

The export covers the models used by your equipment; it is not a backup of
your stove, history, or MCZ credentials. The plugin masks values that exactly
match the serial number and DeviceId in the model response. The JSON still
contains technical model and sensor identifiers. **Review it before sharing**
and never attach a screenshot that reveals your email address, password, or
serial number.

Export requires a connection to the MCZ cloud. If it fails, check the
`mczmaestro` log. The button is available only to a Jeedom administrator and
is not available in demonstration mode.

## Connection messages and troubleshooting

### MCZ log messages

Polling retries some network errors or temporary responses once. To avoid
false alarms:

- an ordinary read failure is reported only after ten consecutive cron
  failures (about ten minutes);
- rejected credentials are reported on the first failure;
- polling errors are limited to one message per piece of equipment every
  24 hours;
- recovery does not generate a message.

**Refresh** is intentionally immediate: an error caused by this button is
displayed and written to the log directly.

### Common problems

| Symptom | Checks |
|---|---|
| Synchronization rejected | Check the MCZ email and password in the configuration, then confirm they work in the MCZ app. |
| HTTP 500, network, or timeout errors | The cloud or Internet connection may be temporarily unavailable. Check the `mczmaestro` log; do not change credentials if the MCZ app works. |
| Missing equipment or command | Check that the stove is linked to the MCZ account, then run **Synchronize**. Some commands depend on the model. |
| Measurements appear old | Use **Refresh**, check the last communication, and review the log. The cloud must return the measurement field in question. |
| “Export model” fails | Check cloud access and credentials, then review the log. The feature requires equipment associated with an MCZ model. |

When contacting support, include the error text and, if requested, attach the
model JSON after reviewing it. Never share your account credentials.

## Privacy and limitations

The MCZ email address and password are stored using Jeedom's encryption
mechanism. The plugin does not store the login token in the database or write
credentials or complete stove responses to the log.

The connection depends on the MCZ cloud and interfaces, which are not an
official API documented for this plugin and may change. Available features
vary by model. The plugin cannot act as a local gateway when the MCZ cloud is
unavailable.

See the [changelog](changelog) for updates.
