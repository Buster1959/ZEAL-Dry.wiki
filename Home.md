<p align="center">
  <img src="https://raw.githubusercontent.com/Buster1959/ZEAL-Dry/main/docs/brand/ZEAL-Dry-logo-approved.png" width="240" alt="ZEAL-Dry approved logo">
</p>

# ZEAL-Dry Wiki

**Intelligent moisture protection for the spaces you leave behind.**

ZEAL-Dry is a standalone Home Assistant integration that monitors room temperature and humidity, calculates dew point and can request Dry mode from a compatible air conditioner.

> **Current status: 0.3.9 controlled prototype.** Monitoring, the built-in
> dummy ACU, live climate control, configurable Drying responses and a unified
> multi-zone panel are available. Live equipment still needs a supervised check
> before unattended use.

![ZEAL-Dry unified three-zone Overview](images/zeal-dry-three-zone-overview-desktop.png)

## User guides

- [Getting Started](Getting-Started) — installation, requirements and your first zones.
- [Instructions for Use](Instructions-for-Use) — the panel, everyday controls, profiles and temperature settings.
- [Moisture Demand and Protection](Moisture-Demand-and-Protection) — why drying starts, waits or stops.
- [Troubleshooting](Troubleshooting) — clear checks for common problems.
- [Release and Testing](Release-and-Testing) — current status and the first-run checklist.

The wiki is the maintained source for user instructions and troubleshooting. The
repository retains the concise installation/safety README, brand assets, technical
contracts and design documents. See
[Documentation Ownership](Documentation-Ownership) before adding or moving a
document.

## Current technical reference

- [Architecture and Data Model](Architecture-and-Data-Model) — component responsibilities and saved state.
- [Documentation Ownership](Documentation-Ownership) — where to find and maintain each subject.

## Project record and roadmap

- [Development plan](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/DEVELOPMENT_PLAN.md) — coding blocks, acceptance gates and delivered/planned work.
- [Project definition](https://github.com/Buster1959/ZEAL-Dry/blob/main/docs/PROJECT_DEFINITION.md) — purpose and boundaries.

## Before you start

Use **Test / Dummy ACU** to learn the controls without operating real equipment. For a live zone, dedicate its climate entity to ZEAL-Dry: another integration or automation must not command the same AC.

ZEAL-Dry manages airborne moisture. It does not diagnose or repair leaks, rising damp or other sources of water entering a building. The condensation indicator uses room air measurements, not measured wall or window temperatures.

[Open ZEAL-Dry in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL-Dry&category=integration) · [Repository](https://github.com/Buster1959/ZEAL-Dry) · [Report an issue](https://github.com/Buster1959/ZEAL-Dry/issues)

## Repository and Wiki

The wiki owns current user guidance and readable project history. The main
repository owns code-adjacent technical truth, packaging and design documents.
The two are separate Git repositories:

```bash
git clone https://github.com/Buster1959/ZEAL-Dry.git
git clone https://github.com/Buster1959/ZEAL-Dry.wiki.git
```
