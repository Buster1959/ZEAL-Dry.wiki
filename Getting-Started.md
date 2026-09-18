# Getting Started

## What ZEAL-Dry needs

| Mode | What you need | Operates real equipment? |
| --- | --- | --- |
| Monitoring only | Indoor temperature and humidity sensor entities | No |
| Test / Dummy ACU | No external sensors or equipment | No |
| Live climate control | Indoor temperature/humidity sensors and a climate entity supporting Dry and Off | Yes |

Home Assistant must already receive valid readings from any real sensors you select. Automated tests for this build used Home Assistant 2026.9.2; compatibility with other versions has not been established by those tests.

For live control, choose equipment dedicated to this zone. Disable competing AC automations before selecting it.

## Install with HACS

[Open ZEAL-Dry in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL-Dry&category=integration)

If it is not already listed in HACS:

1. Open HACS and its **Custom repositories** option.
2. Enter `https://github.com/Buster1959/ZEAL-Dry`.
3. Choose **Integration**, add the repository and download ZEAL-Dry.
4. Restart Home Assistant.

For manual installation, copy `custom_components/zeal_dry` from the repository into `config/custom_components/zeal_dry`, then restart Home Assistant.

## Add the integration

1. Open **Settings → Devices & services → Add Integration**.
2. Search for **ZEAL-Dry**.
3. Give the zone a unique name, such as **ZEAL-Dry Test**.
4. Choose a control mode.
5. For monitoring/live mode, select the indoor temperature and humidity sensors. For live mode, also select the AC. For dummy mode, confirm creation of the test bench.
6. Open **ZEAL-Dry** from the Home Assistant sidebar.

The first integration entry creates the panel. After that, administrators can
use **Setup → Add zone** to create additional zones without leaving ZEAL-Dry.
Each ACU can belong to only one zone.

![ZEAL-Dry multi-zone Setup](images/zeal-dry-multi-zone-setup-desktop.png)

## First setup

Start with **Test / Dummy ACU**. It creates adjustable **Test temperature** and **Test humidity** controls, initially 18 °C and 55% RH, plus an internal **Dummy ACU** switch.

Raise test humidity to 90% and watch **Drying required**, **Controller state** and **Decision reason**. An active profile permits the dummy to start, subject to protection timers. Select operating profile **off** to stop it immediately.

Use **Overview** to see every zone together, **Overrides** to change each zone's
profile independently, and **Setup** to add, edit or remove zones. Home Assistant
entities remain available for dashboards and automations.

A restored dummy zone may first observe a rest period. A live zone always waits a fresh minimum rest period after startup/reload. An AC already in Dry mode at live-zone startup is stopped first.

Before changing the Preferred/Maximum/Critical RH or the dew-point safety
margin in **Configure**, see the
[risk map and how to choose your risk tolerance](Moisture-Demand-and-Protection#reading-the-risk-map)
in Moisture Demand and Protection.

## Updating an existing installation

Back up the current integration before updating. Replace its files through HACS or manual installation and restart Home Assistant. Existing monitoring and dummy zones retain their mode. Use a separate new zone to opt into live climate control; the profile selector does not convert a dummy zone into a live one.

**Next:** [Instructions for Use](https://github.com/Buster1959/ZEAL-Dry/wiki/Instructions-for-Use) · [Release and Testing](https://github.com/Buster1959/ZEAL-Dry/wiki/Release-and-Testing)
