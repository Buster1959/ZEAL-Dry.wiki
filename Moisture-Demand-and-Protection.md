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

### Choosing your risk tolerance

Everything left of/below a line is where ZEAL-Dry currently sits quiet.
To **accept more risk** (fewer drying cycles, more energy saved, less
margin before intervention):

- Raise **Maximum RH** and/or **Critical RH** — moves the orange/red bands
  further up the chart.
- Lower the **dew-point safety margin** — shrinks the purple condensation
  band, so ZEAL-Dry only warns when air is closer to actual saturation.

To **take less risk** (protect harder, react sooner), move both the other
way. The fixed dew-point lines (12/15/17°C) stay put either way — they're a
backstop that still triggers demand on genuinely wet air even if you've
opened up the RH thresholds a long way. If you want those made adjustable
too, ask — it isn't wired into Setup yet, unlike the RH thresholds and the
safety margin.

## Why humidity alone is not enough

Relative humidity changes with room temperature. ZEAL-Dry also calculates dew point to assess airborne moisture. A warm room can therefore request drying even when RH is below the maximum setting.

## When demand starts

The current controller checks these conditions in order:

1. Dew point at or above **17 °C**: critical demand.
2. RH at or above the configured critical RH: critical demand.
3. Dew point at or above **15 °C**: high demand.
4. RH at or above maximum RH for the configured persistence period: high demand.

Critical RH and high/critical dew point do not wait for the normal high-RH persistence timer. The current preferred dew point is **12 °C**. These dew-point demand thresholds are code defaults in 0.2.0, not the adjustable condensation safety margin.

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
