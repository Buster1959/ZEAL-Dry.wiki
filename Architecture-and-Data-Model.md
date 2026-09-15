# Architecture and Data Model

## One controller per zone

ZEAL-Dry keeps moisture decisions separate from equipment commands. A zone owns its selected inputs, settings, decision, state and actuator.

| Component | Responsibility |
| --- | --- |
| Environmental model | Validate temperature/RH and calculate dew point/spread |
| Decision engine | Classify moisture risk and drying demand |
| State machine | Apply runtime, rest, recovery and inhibition rules |
| Setpoint strategy | Calculate room-offset or fixed Dry targets |
| Climate adapter | Check capabilities and translate requests into climate services |
| Controller | Coordinate readings, protection, storage and requests |
| Entity layer | Expose status and validated user settings in Home Assistant |

The controller evaluates on room-sensor changes and at one-minute intervals. An update lock prevents overlapping equipment requests. The dummy actuator is internal; it does not call real climate services.

## Stored state

Each zone stores its user settings, controller timestamps and responsibility for stopping an owned AC using Home Assistant storage. Runtime intent is saved before starting equipment. Restoration applies a fresh rest period instead of blindly resuming an interrupted run.

The high-RH persistence observation starts afresh after startup. Do not treat the settings store as a file to edit manually.

## Current boundaries

The generic decision engine contains no GREE-specific rules. The AC adapter sends supported Dry/Off requests and converts target limits into the device's temperature units. A request accepted by Home Assistant is not physical confirmation.

ZEAL-Dry works independently. Shared arbitration with ZEAL-Heat and advanced multi-zone coordination are not implemented in this build.

## Maintainer references

The following repository files own technical detail; some also describe planned work, so consult the code and release status for delivered behavior:

- [Architecture contract](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/ARCHITECTURE.md)
- [Control model](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/CONTROL_MODEL.md)
- [Entity model](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/ENTITY_MODEL.md)
- [Implementation](https://github.com/Buster1959/ZEAL-Dry/tree/main/custom_components/zeal_dry)
- [Coding standard](https://github.com/Buster1959/ZEAL-Dry/blob/main/AGENTS.md)

[Documentation Ownership](https://github.com/Buster1959/ZEAL-Dry/wiki/Documentation-Ownership) · [Back to Home](https://github.com/Buster1959/ZEAL-Dry/wiki/Home)
