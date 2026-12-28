# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the job to your framework and other scripts |
| MTL-Advanced-Tablet | Route, depot and fare pass creation in the Transit app |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

## Trains

The default setup uses the `overhauledtrains` pack for surface trains and the ELRT metro models (`elrtcab`, `elrtpassenger`, `elrtmiddle`). Start your train pack before the train simulator and check the variation indexes in [config.lua](shared/config.md).

## Optional

- MTL-Advanced-Bus-Simulator for replacement bus shuttles during line outages.
- `amb-roxwood-trains` for Roxwood County lines.
- `qb-log` for payout logging.

Do not run another ambient train script such as jim-trains while `Config.AmbientTrains` is enabled.
