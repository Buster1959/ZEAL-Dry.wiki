# Release and Testing

## Current status

The current repository build is **0.2.0**, the controlled HVAC prototype covering Blocks 6–7. It includes restart protection, a climate adapter, saved settings and standard Home Assistant entities. It is not a completed 1.0 production release.

The code/readability revision passed **68 automated tests** using Python 3.14 and Home Assistant 2026.9.2. Tests cover calculations, state transitions, request de-duplication, faults, restart protection, settings restoration and Home Assistant number/select services. This is software validation, not proof of operation on your AC.

## First-run checklist

### 1. Use the dummy zone

- Start with 18 °C and 55% RH.
- Raise test RH to 90% and observe demand, state and reason.
- Confirm the dummy starts when its protection timers permit.
- Select profile **off** and confirm it stops immediately.

### 2. Check saved controls

- Change preferred RH and Dry offset, then reload the integration.
- Confirm the settings and profile are retained.
- Confirm invalid threshold ordering is rejected.
- Select fixed strategy at 18 °C and check the requested dummy target.

### 3. Supervise a live zone

- Use valid room sensors and an AC supporting Dry and Off.
- Ensure no other controller commands that climate entity.
- Confirm no automatic start during the initial minimum rest period.
- When genuine moisture demand occurs, verify Dry mode and any supported target on the physical AC.
- Watch a complete cycle. Select profile **off** and verify the AC stops.
- Reload and confirm it does not immediately restart.

### 4. Check fault recovery

In a controlled test, make a required input unavailable and confirm a fault and stop request. Restore it and observe recovery. Equipment/service faults require correction and an integration reload. If communication is lost, check the equipment directly.

Record your AC model/integration, versions, readings and observed results. Keep the prototype supervised until these checks succeed on your installation.

## What is not included yet

Cycle performance/energy recording, learning, weather/tariff optimization, a dedicated panel and coordinated ZEAL-Heat control remain future work. See [Roadmap](https://github.com/Buster1959/ZEAL-Dry/wiki/Roadmap).

The repository retains the [technical acceptance record](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/BLOCKS_6_7_TESTING.md) and [automated tests](https://github.com/Buster1959/ZEAL-Dry/tree/main/tests).

[Getting Started](https://github.com/Buster1959/ZEAL-Dry/wiki/Getting-Started) · [Troubleshooting](https://github.com/Buster1959/ZEAL-Dry/wiki/Troubleshooting)
