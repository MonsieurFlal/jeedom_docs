---
title: GRDF Home for Jeedom
---

# GRDF Home for Jeedom

GRDF Home imports the daily gas consumption published in your GRDF customer
account into Jeedom and estimates its cost using the rates you enter. This
plugin is independent and is not affiliated with GRDF.

> **Important:** this integration uses the GRDF customer-account website
> interfaces, which are not publicly documented. A website change, CAPTCHA, or
> stronger authentication may interrupt the connection. The plugin does not
> bypass these steps and cannot guarantee service availability.

## At a glance

- Imports available daily consumption data, up to three years of history.
- Automatically refreshes every day at **11:30**, according to Jeedom's local
  time.
- Tracks estimated consumption and costs by day, month, and year.
- Supports rates configured by effective date, with a price per kWh and a
  monthly subscription.

Data is not available in real time; updates depend on when GRDF publishes it.

## Requirements

- Jeedom 4.4 or later.
- An active GRDF customer account with access to the meter's consumption data.
- The meter's PCE number: 14 digits, or `GI` followed by 6 digits.
- Internet access from Jeedom to GRDF and the PHP cURL extension.

No additional Jeedom dependency is required.

## Install from GitHub

In Jeedom, open **Plugins → Plugin Management → Install from GitHub**, then
enter:

| Field | Value |
|---|---|
| Plugin logical ID | `grdfhome` |
| User or organization | `MonsieurFlal` |
| Repository name | `plugin-grdf` |
| Stable branch | `Stable` |
| Token | Leave blank if the repository is public |

Install and enable the plugin. Its ID, `grdfhome`, differs from the official
`grdf` plugin; both can coexist.

## Configuration

### 1. Enter your GRDF credentials

Open **Plugins → Plugin Management → GRDF Home → Configuration**. Enter the
email address and password you use on the GRDF customer website, then save.
These credentials are configured once for the plugin, not separately for each
meter.

They are stored in Jeedom's configuration. Do not share them in screenshots,
logs, or forum posts.

### 2. Add a meter

On the GRDF Home page, click **Add**:

1. Give the equipment a name.
2. Choose its Jeedom parent object.
3. Enter the meter's PCE number.
4. Add at least one rate period.
5. Save the equipment.

Create one equipment item per meter. The PCE and rates belong to that
equipment.

### 3. Enter rates

For each rate, enter its **effective date**, **monthly subscription in euros
including tax**, and **price per kWh in euros including tax**. Add a new row
whenever a price changes. Each rate applies from its effective date until the
next rate's effective date.

To calculate costs for all imported history, make sure the first rate's
effective date covers the consumption period.

### 4. Run an import

In the equipment's **Commands** tab, use **Refresh** (the command's test
button). The plugin retrieves available data for about three years. Jeedom's
cron then runs the import every day at **11:30**.

## Commands

| Command | Unit | Description |
|---|---:|---|
| Daily consumption | kWh | Consumption for a gas day |
| Estimated daily cost | € | Estimated daily cost |
| Monthly consumption | kWh | Monthly total |
| Estimated monthly cost | € | Estimated monthly cost |
| Annual consumption | kWh | Annual total |
| Estimated annual cost | € | Estimated annual cost |
| Refresh | — | Starts an on-demand import |

Configure command display and history in the equipment's **Commands** tab.

## Cost calculation

For each day covered by a rate:

```text
daily consumption × price per kWh
+ monthly subscription ÷ number of days in the month
```

Monthly and annual costs are recorded only when every imported consumption
day in the period is covered by a rate. If no rate applies, consumption is
still imported but its cost is not calculated; the Jeedom log reports
unpriced days.

Amounts are **estimates**, not a GRDF or supplier bill.

## Troubleshooting

- **Connection rejected:** check the credentials in the configuration and
  confirm they work on the GRDF customer website.
- **CAPTCHA or additional verification:** the plugin does not support this
  step. Imports will fail while GRDF requires it.
- **No consumption imported:** check that the meter's data is visible in your
  GRDF account and that the PCE is correct.
- **Costs are missing:** make sure the rates cover the relevant dates and that
  amounts were entered in euros including tax.
- **Recent data is missing:** wait for GRDF to publish it in the customer
  account, then run the import again.

## Privacy and limitations

The connection uses undocumented GRDF web interfaces directly and does not use
the Jeedom Cloud relay. Communications with GRDF services use HTTPS.
Availability depends on GRDF and may be affected by changes to its website or
authentication process.

See the [changelog](changelog) for plugin updates.
