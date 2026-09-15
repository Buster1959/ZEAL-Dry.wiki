# ZEAL-Dry Wiki

**Intelligent moisture protection for the spaces you leave behind.**

ZEAL-Dry is a standalone Home Assistant integration that monitors room temperature and humidity, calculates dew point and can request Dry mode from a compatible air conditioner.

> **Current status: 0.2.0 controlled prototype.** Monitoring and the built-in dummy ACU are available for testing. Live climate control needs a supervised check on your own equipment before unattended use.

## User guides

- [Getting Started](https://github.com/Buster1959/ZEAL-Dry/wiki/Getting-Started) — installation, requirements and your first zone.
- [Instructions for Use](https://github.com/Buster1959/ZEAL-Dry/wiki/Instructions-for-Use) — everyday controls, profiles and temperature settings.
- [Moisture Demand and Protection](https://github.com/Buster1959/ZEAL-Dry/wiki/Moisture-Demand-and-Protection) — why drying starts, waits or stops.
- [Troubleshooting](https://github.com/Buster1959/ZEAL-Dry/wiki/Troubleshooting) — clear checks for common problems.
- [Release and Testing](https://github.com/Buster1959/ZEAL-Dry/wiki/Release-and-Testing) — current status and the first-run checklist.

## Current technical reference

- [Architecture and Data Model](https://github.com/Buster1959/ZEAL-Dry/wiki/Architecture-and-Data-Model) — component responsibilities and saved state.
- [Documentation Ownership](https://github.com/Buster1959/ZEAL-Dry/wiki/Documentation-Ownership) — where to find and maintain each subject.

## Project record and roadmap

- [Roadmap](https://github.com/Buster1959/ZEAL-Dry/wiki/Roadmap) — delivered blocks and planned work.
- [Project definition](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/PROJECT_DEFINITION.md) — purpose and boundaries.

## Before you start

Use **Test / Dummy ACU** to learn the controls without operating real equipment. For a live zone, dedicate its climate entity to ZEAL-Dry: another integration or automation must not command the same AC.

ZEAL-Dry manages airborne moisture. It does not diagnose or repair leaks, rising damp or other sources of water entering a building. The condensation indicator uses room air measurements, not measured wall or window temperatures.

[Open ZEAL-Dry in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL-Dry&category=integration) · [Repository](https://github.com/Buster1959/ZEAL-Dry) · [Report an issue](https://github.com/Buster1959/ZEAL-Dry/issues)
