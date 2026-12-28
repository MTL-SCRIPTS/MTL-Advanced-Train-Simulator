# Integrations

## MTL-Bridge

All framework and third-party connections go through MTL-Bridge. Set these in `MTL-Bridge/shared/config.lua`:

| Bridge option | Used by the train job for |
| --- | --- |
| `Config.Framework` | Players, jobs and money |
| `Config.Database` | Saving routes, levels and fares |
| `Config.Target` | Depot menus and ticket machines |
| `Config.Inventory` | Optional ticket item |
| `Config.ManagementScript`, `Config.BankingScript` | Society account deposits |
| `Config.VehicleKeySystem` | Keys for job trains |
| `Config.SeatbeltHUD` | Seatbelt check before driving |
| `Config.WeatherSystem` | Weather pay bonuses |
| `Config.Notifications`, `Config.DrawText`, `Config.ProgressBar` | Interface feedback |

## MTL-Advanced-Tablet

The Transit app holds the Metro and Train creation tools, fare pass setup, the passenger wallet and live train positions.

## MTL-Advanced-Bus-Simulator

When a line is down, `Config.RemShuttle` publishes a replacement bus route to the bus simulator. `Config.JobsToSendRemShuttleTo` decides which bus companies can receive it.

## Train packs

- `overhauledtrains` provides the default surface consists. Change `Config.OverhauledResource` if your pack has another folder name.
- `amb-roxwood-trains` is supported for Roxwood lines. Place stations on the Roxwood rails.

## Logging

When `Config.Webhook` is set and `qb-log` is running, completed runs are sent to the `Train` log channel of `qb-log`.

## Useful exports

### Server

```lua
exports['MTL-Advanced-Train-Simulator']:getPlayerLevel(source)
exports['MTL-Advanced-Train-Simulator']:addXP(source, amount)
exports['MTL-Advanced-Train-Simulator']:HasAnyActiveTrainPass(source)
exports['MTL-Advanced-Train-Simulator']:GetActiveTrainPositions()
exports['MTL-Advanced-Train-Simulator']:ActivateRemShuttle(routeId, minutes)
exports['MTL-Advanced-Train-Simulator']:ClearRemShuttle(routeId)
```

### Client

```lua
exports['MTL-Advanced-Train-Simulator']:OpenTrainJobMenu('metro')
exports['MTL-Advanced-Train-Simulator']:getPlayerLevel()
exports['MTL-Advanced-Train-Simulator']:HasLocalTrainTicket()
exports['MTL-Advanced-Train-Simulator']:GetTrainPassengerCount()
```
