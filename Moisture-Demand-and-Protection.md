# Moisture Demand and Protection

## Reading the risk map

![ZEAL-Dry moisture risk map: room temperature against relative humidity, showing the Preferred/Maximum/Critical RH bands, the fixed 12/15/17°C dew-point thresholds, and the condensation-risk band](https://raw.githubusercontent.com/Buster1959/ZEAL-Dry/main/docs/images/zeal-dry-moisture-risk-map.svg)

This chart plots room temperature against relative humidity for the same two
readings ZEAL-Dry actually uses, and shows where every risk boundary sits at
once:

- **Coloured bands and dashed horizontal lines** are the RH thresholds —
  Preferred, Maximum and Critical. These are your settings: open
  **Settings → Devices & services → ZEAL-Dry → Configure** to change them
  (allowed ranges: Preferred 40–75%, Maximum 45–85%, Critical 55–95%, each
  required to stay below the next). The chart shows the 0.2.0 defaults —
  60% / 65% / 75%.
- **Dashed diagonal lines** are the dew-point demand thresholds (12°C /
  15°C / 17°C). A warm room reaches these at a *lower* RH% than a cool room
  does — that's why they slope: the same 65% RH means a much wetter air mass
  at 24°C than at 16°C. These are code defaults in ZEAL-Dry 0.2.0 and are
  **not currently adjustable** from Setup.
- **The dotted purple band** is the condensation-risk indicator: room
  temperature minus dew point at or below the **dew-point safety margin**
  (Setup → Configure, default 3°C, adjustable 0.5–10°C). It flags air close
  to saturation regardless of the RH/dew-point demand thresholds above — see
  [Condensation indicator](#condensation-indicator) below.
- **The dot** marks the built-in Test-mode starting point (18°C / 55% RH) as
  a concrete example of a "normal" reading.

### Risk scale and Drying response

ZEAL-Dry 0.3.5 separates the condition it measures from the owner's preferred
cost/protection trade-off. Dew-point spread is room temperature minus dew
point:

| Risk | Dew-point spread | Meaning |
| --- | ---: | --- |
| Normal | Above 6 °C | Air is comparatively far from saturation. |
| Elevated | Above 4 °C to 6 °C | Moisture deserves attention. |
| High | Above 2 °C to 4 °C | Air is close enough to saturation for Balanced control. |
| Critical | 2 °C or less | Air is very close to saturation. |

The displayed risk is the highest level indicated by RH, absolute dew point or
dew-point spread. Choose **Setup → Drying response** to decide when ordinary
risk can create demand:

- **Early protection** acts from Elevated risk. It offers the largest margin
  and may use the most energy.
- **Balanced** acts from High risk and is the default.
- **Economy** normally waits for Critical risk. It reduces normal runtime but
  accepts a narrower margin before intervention.

Critical RH and critical absolute dew point remain immediate protection
conditions in every response. The selector does not disable sensor validation,
minimum run/rest periods, maximum runtime or equipment-fault protection.

## Why humidity alone is not enough

Relative humidity changes with room temperature. ZEAL-Dry also calculates dew point to assess airborne moisture. A warm room can therefore request drying even when RH is below the maximum setting.

## When demand starts

The controller classifies RH, absolute dew point and dew-point spread, then uses
the highest resulting risk. The selected Drying response decides whether that
risk permits normal demand. Critical RH and critical absolute dew point bypass
the response preference and act immediately. The current absolute dew-point
levels are 12 °C preferred, 15 °C high and 17 °C critical.

## When an existing run stops

Normal recovery requires both RH and dew point to return to their preferred levels and the minimum runtime to have elapsed. This gap between starting and stopping prevents rapid cycling around the start threshold.

A maximum-runtime stop, profile **off**, invalid inputs or an equipment fault can stop a run before normal recovery. The rest period prevents a quick restart; a recovery observation period also follows a normal stop.

## Understand controller states

| State | Meaning |
| --- | --- |
| idle | No active drying intervention is needed |
| monitoring | Observing conditions, awaiting persistence/rest, or unable to act in monitoring-only mode |
| drying | Dry operation has been requested |
| recovery | Observing the room after a normal drying stop |
| protection | A protection condition has been recorded, such as reaching maximum runtime or restoring state |
| inhibited | The operating profile is off |
| fault | Required inputs or equipment cannot be trusted for control |

Read **Decision reason** alongside the state: a waiting zone can show monitoring while its reason identifies the minimum rest timer.

## Restart and failure protection

Every live startup/reload applies a fresh minimum rest period, even when no usable saved timer history exists. Previously owned runs and Dry mode observed at startup are stopped first. Settings, timer history and stop responsibility are stored before equipment starts.

Required readings reported more than 30 minutes ago are rejected. Sensor faults can clear when valid readings return; equipment/service faults remain latched until you correct the cause and reload the integration. Pending stop requests retry each minute while the controller remains loaded.

A climate mode mismatch after a one-minute feedback allowance also produces a fault. Home Assistant accepting a service call does not prove the physical AC obeyed it.

## Condensation indicator

**Condensation risk** is on when:

`room temperature − dew point ≤ dew-point safety margin`

The default margin is 3 °C. This indicates air close to saturation. ZEAL-Dry does not measure the temperature of walls, windows or other surfaces, so the indicator cannot establish whether a particular surface is wet.

**Next:** [Troubleshooting](https://github.com/Buster1959/ZEAL-Dry/wiki/Troubleshooting) · [Release and Testing](https://github.com/Buster1959/ZEAL-Dry/wiki/Release-and-Testing)
