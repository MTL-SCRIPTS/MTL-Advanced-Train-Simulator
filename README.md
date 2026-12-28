# MTL-Advanced-Train-Simulator

## Overview

MTL Advanced Train Simulator is a rail operator job for QBCore, Qbox and ESX. Players drive metro and surface trains along routes you create in-game, pick up passengers, earn XP and can eventually buy and manage the rail company.

Everything talks through **MTL-Bridge** (framework, target, inventory and society accounts). Routes, depots and fare passes are set up in the Transit app on **MTL-Advanced-Tablet**.

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`

## Key Features

| Area | What it does |
| --- | --- |
| Metro and surface lines | Separate metro (REM) and surface (EXO) job menus, depots and train consists. |
| In-game route creation | Build routes, stations, props and depot points from the tablet. |
| Driving | Door controls, seatbelt checks, speed limits and derailment. |
| Passengers | NPCs board and leave at stations, and other players can ride along. |
| Fares | Ticket machines and daily, evening, weekly and monthly passes. |
| Career | Levels, route unlocks, pay bonuses, uniforms and an operator profile. |
| Company management | Buy the company, manage the treasury, hire operators and run AI routes. |
| Maintenance shuttles | Sends bus replacement routes to MTL-Advanced-Bus-Simulator when a line is down. |
| Ambient trains | AI metro, passenger and freight trains run on your routes. |
| HUD | Stop information and station announcements. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure overhauledtrains
ensure MTL-Advanced-Bus-Simulator
ensure MTL-Advanced-Tablet
ensure MTL-Advanced-Train-Simulator
```

`overhauledtrains` is the default custom train pack and `MTL-Advanced-Bus-Simulator` is only needed for replacement shuttles.

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).
