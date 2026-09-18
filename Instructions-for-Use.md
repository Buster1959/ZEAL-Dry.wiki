# Instructions for Use

## Open ZEAL-Dry

Open **ZEAL-Dry** from the Home Assistant sidebar. If the link is hidden, open
**Settings → Devices & services → ZEAL-Dry → Configure** and enable **Show
ZEAL-Dry in the Home Assistant sidebar**. The panel remains available directly
at `/zeal-dry`.

## Overview

Overview presents every zone in one combined status page. The summary reports
the number of zones that are drying, monitoring or in fault. Each zone card
shows its risk, demand, readings and controller state; expand **Zone details**
for equipment and timing information.

![ZEAL-Dry three-zone Overview](images/zeal-dry-three-zone-overview-desktop.png)

## Read the status first

| Entity | What it tells you |
| --- | --- |
| Temperature / Humidity | Current room readings used by the controller |
| Dew point | Calculated temperature at which this air would reach saturation |
| Dew point spread | Room temperature minus dew point |
| Moisture risk | Normal, elevated, high, critical or unknown |
| Drying required | Confirmed demand, even when a protection timer prevents starting |
| Controller state | What the controller is doing now |
| Decision reason | Why it is in that state; attributes include the moisture explanation and timers |
| Proposed Dry target | Dummy/monitor calculated target; in live mode, the last requested device temperature |
| Condensation risk | Whether room-air spread is within the configured safety margin |
| Fault | An input/equipment problem needing attention |

In live mode the target may be unknown when no temperature was requested or the AC does not support a temperature command. It is a request, not a measurement of the AC's physical response.

## Choose an operating profile

Open **Overrides** to see every zone together. Choose a profile on the zone you
want to change; the other zones are not affected.

![ZEAL-Dry three-zone Overrides](images/zeal-dry-three-zone-overrides-desktop.png)

- **property_protection** — enables the deterministic moisture policy, within the selected control mode.
- **occupied** — currently uses the same thresholds and protections as property protection.
- **off** — stops an owned drying run and inhibits new starts. Monitoring continues.

An active profile in monitoring-only mode still cannot command equipment. Use **off**, rather than the test switch, when you want automatic control to remain stopped.

## Add or edit zones

Administrators can manage zones from **Setup**:

1. Select an existing zone or choose **Add zone**.
2. Choose its indoor temperature and humidity sensors.
3. Optionally choose a weather entity for outdoor comparison.
4. Select one or more Dry-capable ACUs. An ACU already owned by another zone is
   unavailable.
5. Choose the Drying response and review the moisture and temperature settings.
6. Select **Save setup**.

Removing a zone requires confirmation and safely stops equipment it owns. The
final configuration entry can still be removed from Home Assistant's Devices &
services page as a recovery route.

![ZEAL-Dry multi-zone Setup](images/zeal-dry-multi-zone-setup-desktop.png)

## Adjust moisture settings

| Control | Default | Range |
| --- | --- | --- |
| Preferred RH | 60% | 40–75% |
| Maximum RH | 65% | 45–85% |
| Critical RH | 75% | 55–95% |
| Dew-point safety margin | 3 °C | 0.5–10 °C |

Preferred RH must stay below maximum RH, and maximum below critical RH. Invalid changes are rejected. Changing the maximum RH or persistence period starts a fresh persistence check.

The safety margin adjusts the **Condensation risk** indicator. It does not independently start drying. Separate dew-point demand thresholds are explained in [Moisture Demand and Protection](https://github.com/Buster1959/ZEAL-Dry/wiki/Moisture-Demand-and-Protection).

## Choose a Dry temperature strategy

- **room_offset** — room temperature plus **Dry temperature offset**, initially +0.5 °C. Offset range: −2 to +3 °C.
- **fixed** — uses **Fixed Dry temperature**, initially 18 °C. Control range: 16–30 °C.

Both strategies respect the configured target bounds (initially 16–20 °C) and, for live equipment, its supported limits and step size. A fixed value of 25 °C is still limited to 20 °C while the configured maximum remains 20 °C.

If the AC supports Dry and Off but no adjustable target temperature, ZEAL-Dry requests Dry mode without a temperature command.

## Configure timing and limits

Open **Setup** and select the zone for less frequently changed options.

| Option | Default | Allowed range |
| --- | --- | --- |
| High RH persistence | 15 minutes | 0–120 minutes |
| Minimum Dry runtime | 20 minutes | 1–120 minutes |
| Minimum rest | 10 minutes | 10–120 minutes |
| Recovery observation | 10 minutes | 1–120 minutes |
| Maximum continuous runtime | 180 minutes | 20–360 minutes |
| Minimum Dry target | 16 °C | 10–30 °C |
| Maximum Dry target | 20 °C | 10–35 °C |

Minimum runtime/temperature must not exceed its corresponding maximum. Settings are saved across reloads and restarts. Keep the defaults for the initial equipment test.

**Next:** [Moisture Demand and Protection](https://github.com/Buster1959/ZEAL-Dry/wiki/Moisture-Demand-and-Protection) · [Troubleshooting](https://github.com/Buster1959/ZEAL-Dry/wiki/Troubleshooting)
