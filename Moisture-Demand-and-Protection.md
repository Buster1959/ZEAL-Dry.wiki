# Moisture Demand and Protection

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
