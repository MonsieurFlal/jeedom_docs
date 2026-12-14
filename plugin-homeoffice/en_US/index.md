---
title: Homeoffice for Jeedom
---

# Home Office for Jeedom

This plugin brings together household members' work statuses for today and
tomorrow. Its commands can be used in Jeedom scenarios, for example to adjust
heating or prepare shutters.

> **Important:** the household summary indicates working from home, not
> physical presence. It cannot establish that the home is empty or that an
> alarm can safely be armed. The plugin does not directly control devices or
> create scenarios.

The stable version has not yet been released. Integration on an actual Jeedom
installation remains to be validated before production use. The plugin
interface is currently available only in French; the command and field names
below are the actual French labels.

## Requirements

- Jeedom 4.4 or later, with scheduled tasks enabled.
- No daemon or external dependency to install.
- The PHP cURL extension for iCal synchronization.
- A network connection from Jeedom only when using a remote iCal calendar.

## Getting started

1. Enable the plugin and open its page from **Plugins → Organisation**.
2. Create one equipment item per household member, select the **Personne**
   type, enable it, and configure its schedule for each day of the week.
   The default status is **Bureau** (office).
3. **Synthèse Foyer** is created and enabled automatically when a person is
   first saved. Only one household summary is allowed.
4. Use the equipment commands in your scenarios. For a single person, the
   **En Télétravail** command can be used directly.

Available statuses are **Bureau** (office), **Télétravail** (working from
home), **Congés** (leave), **Déplacement** (travel), and **Repos** (rest).
Only enabled people are included in the summary.

The equipment page includes a search field to find a person or the summary.
Badges distinguish **Personne** equipment from **Synthèse Foyer** equipment.

## Commands

### Personne

| Command | Type | Purpose |
|---|---|---|
| Statut Aujourd'hui | Info / text | Today's status. |
| Statut Demain | Info / text | Planned status for tomorrow. |
| En Télétravail | Info / binary | `1` if today's status is Télétravail, otherwise `0`. |
| Définir Aujourd'hui | Action / list | Manually sets today's status. |
| Définir Demain | Action / list | Manually sets tomorrow's status. |

A manual override takes precedence over the schedule and calendar for its
date. An override for tomorrow remains valid when that date becomes today.
To change it, use the command for the relevant day again.

### Synthèse Foyer

| Command | Type | Purpose |
|---|---|---|
| Télétravail en cours | Info / binary | `1` if at least one enabled person works from home today. |
| Nombre en télétravail | Info / numeric | Number of enabled people working from home today. |
| Télétravail demain | Info / binary | `1` if at least one enabled person is scheduled to work from home tomorrow. |

The summary is recalculated after status, configuration or activation changes
and equipment deletion. An existing disabled summary is not automatically
re-enabled.

## Schedule and iCal calendar

The weekly schedule is the baseline. During the daily Jeedom task, tomorrow's
status moves to today and the following day is prepared from the schedule.
If the calendar is enabled and its URL is set, it is also checked. The hourly
task synchronizes these calendars and uses the weekly schedule when no event matches.

### What do the keyword rows mean?

The **Congés**, **Déplacement**, **Télétravail**, **Bureau** and **Repos** rows
in the iCal configuration form a **configurable detection dictionary**: they
specify which terms to look for in the calendar to recognize each status. They
are neither commands to execute nor time slots. The **iCal URL is optional**:
without a URL, or when **Activer l'agenda iCal** is unchecked, these fields have
no effect and the plugin uses the weekly schedule unless a manual override is set.

To associate a calendar with a person:

1. Check **Activer l'agenda iCal** (enable the iCal calendar).
2. Enter an HTTP or HTTPS iCal URL in **URL iCal**.
3. For each status, enter comma-separated keywords, for example
   `#TT,Télétravail` for working from home.
4. Save the enabled equipment. Its schedule and calendar are synchronized
   immediately and subsequently by the scheduled tasks.

To stop synchronization, uncheck **Activer l'agenda iCal** and save. The URL
and keywords are retained for later reactivation; you do not need to erase
them. Existing calendars that already have a URL remain automatically enabled
when updating the plugin.

Comma-separated terms are alternatives: finding any one term in the event title,
description or location is enough to recognize the status. Matching is
case-insensitive, but **accents are not normalized**: `Télétravail` and
`Teletravail` are not equivalent. Enter both spellings if you want to recognize
both.

Leaving a status keyword field empty **disables iCal detection for that
status**. It does not remove that status from the weekly schedule or manual
overrides.

These are example values to adapt to your own calendar, not mandatory values.
The row labels remain in French, as in the plugin interface:

| iCal row | Keywords entered | Example event title | Detected status |
|---|---|---|---|
| Congés | `#CP,Holiday` | `Family holiday` | Congés (leave) |
| Déplacement | `#DEP,Business trip` | `Business trip to Lyon` | Déplacement (travel) |
| Télétravail | `#TT,Télétravail` | `Journée #TT` | Télétravail (working from home) |
| Bureau | `#BUR,On site` | `Working on site` | Bureau (office) |
| Repos | `#REST` | `Day #REST` | Repos (rest) |

For example, entering `#TT,Télétravail` in the **Télétravail** row makes the
non-recurring event `Journée #TT` set **Télétravail** for every day it overlaps.
A multiple-day event can therefore change several days; it does not create a
work-from-home time slot within a day.

A **manual override always takes precedence**. Otherwise, when several statuses
match the same date, even in different events, precedence is **Congés**,
**Déplacement**, **Télétravail**, **Bureau**, then **Repos**. For example, with
the keywords above, `Family holiday` and `Journée #TT` on the same day result in
**Congés**. If no iCal event matches, the weekly schedule applies.

Recurring events and their exceptions are ignored; only non-recurring events
are supported. The file must use UTF-8 and be no larger than 2 MB. Up to three
HTTP or HTTPS redirects are followed.

Download failures and invalid feeds are recorded in the `homeoffice` log.
During a scheduled task, existing statuses are preserved; when saving, schedule
and manual overrides remain applied. An unknown time zone falls back to the
local Jeedom time zone and produces a log warning.

A private iCal URL may contain a token granting access to your calendar: do not
share it. The field is masked in the interface, but this does not guarantee
encryption in the Jeedom configuration.

## Examples and limitations

- When **Télétravail en cours** changes to `1`, apply your chosen heating
  setting for a work-from-home day.
- When **Télétravail demain** is `1`, prepare the heating for the next morning.
- Display **Nombre en télétravail** on a dashboard or use it in a scenario
  condition.

For alarms or other safety automations, combine this information with
appropriate sensors and rules: no one working from home does not mean the
home is unoccupied. The plugin does not write events to the calendar, handle
recurrences or infer physical presence.

See the [beta changelog](changelog_beta) and
[stable changelog](changelog).
