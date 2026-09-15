# Troubleshooting

Start with **Controller state**, **Decision reason** and **Fault** on the zone device. Open the reason's attributes for the moisture explanation and timing values.

## ZEAL-Dry is missing from Add Integration

Confirm the integration was downloaded, then restart Home Assistant. For manual installs, check that `manifest.json` is inside `config/custom_components/zeal_dry`, not an extra nested folder. Search for **ZEAL-Dry** under Integrations, not Helpers.

## Drying is required but the AC does not start

Check these in order:

1. Is the zone **Live climate control**, rather than monitoring or dummy mode?
2. Is the operating profile active rather than **off**?
3. Is a minimum-rest or recovery timer active? Live startup/reload always waits at least ten minutes.
4. Does **Fault** show a problem? Correct it before retrying.
5. Does the selected AC support both Dry and Off in Home Assistant?

Repeatedly reloading a live zone restarts its startup rest period.

## It starts below maximum RH

Read the moisture explanation. Dew point at or above 15 °C creates demand independently of the normal RH persistence timer; 17 °C is critical. See [Moisture Demand and Protection](https://github.com/Buster1959/ZEAL-Dry/wiki/Moisture-Demand-and-Protection).

## It keeps running after RH falls

Normal stopping also requires dew point to return to its preferred level and minimum runtime to elapse. Select profile **off** if you need to stop automatic control immediately, then verify the physical AC has stopped.

## A setting is rejected

Check its allowed range and threshold ordering: preferred RH < maximum RH < critical RH. Minimum runtime and minimum target must not exceed their maximum values. Invalid settings leave the previous values in place.

## The Dry target differs from my setting

The requested value is limited by configured bounds and the AC's own limits/resolution. The default configured maximum is 20 °C. Dry-only devices without adjustable temperature receive a mode command only; their target can appear unknown.

## Fault reasons

| Reason or symptom | Check/action |
| --- | --- |
| Sensor missing, unknown, unavailable or stale | Check the selected entity, units and that it reports fresh readings; the stale limit is 30 minutes |
| `equipment_unavailable` | Restore the AC's Home Assistant connection, then reload ZEAL-Dry |
| `dry_mode_unsupported` / `off_mode_unsupported` | Choose a climate entity that exposes both modes |
| `invalid_device_temperature_limits` | Check device min/max/step and that they overlap configured target limits |
| `climate_mode_changed` | Check the AC's response and remove competing control, then reload |
| Command/service failure | Check the AC integration and Home Assistant logs; correct the cause and reload |
| `storage_write_failed` | Check Home Assistant storage space and write access before reloading |
| `invalid_saved_settings` | Report the fault with diagnostics; avoid manually changing storage files |

If the AC remains running during a communication failure, use its own controls to stop it. ZEAL-Dry retains a pending stop where possible, but cannot guarantee a physical stop without working communication.

## What to include in an issue

Give the ZEAL-Dry and Home Assistant versions, control mode, AC integration/model, observed behavior, expected behavior and the state/reason at the time. Include relevant log entries and a diagnostics download if available through the integration menu. Review diagnostics before sharing: zone names and entity IDs can identify your installation.

[Report an issue](https://github.com/Buster1959/ZEAL-Dry/issues) · [Back to Home](https://github.com/Buster1959/ZEAL-Dry/wiki/Home)
