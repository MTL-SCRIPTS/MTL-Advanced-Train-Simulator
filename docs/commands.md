# commands

## Player commands

| Command | Key | Description |
| --- | --- | --- |
| `/traindoors` | `G` | Opens or closes the train doors. The default key is `Config.Doors.doorKey`. |

Players board a train as a passenger with `E`. Drivers reverse with `S`. The seatbelt key comes from MTL-Bridge or your HUD.

## Route creation commands

| Command | Key | Description |
| --- | --- | --- |
| `/trainadmin` | | Opens the Train tab of the Transit app on the tablet. Rename it with `Config.AdminCommand`. |
| `/metroadmin` | | Opens the Metro tab of the Transit app. Rename it with `Config.MetroAdminCommand`. |
| `/remadmin` | | Same as `/metroadmin`. |
| `/trainaddstop` | `INSERT` | Adds a station at your position while creating a route, or confirms a station position update. |
| `/addstation` | | Same as `/trainaddstop`. |

Route creation is available to players whose job is in `Config.AllowedJobs`. Once routes have their own jobs, that list is rebuilt from those routes.

Fare pass editing is available to players with an allowed job or with the `command.trainadmin` or `command.metroadmin` ace permission.

## Shuttle command

| Command | Description |
| --- | --- |
| `/remshuttle [routeId] [minutes]` | Starts a replacement bus shuttle for a route. |
| `/remshuttle clear [routeId]` | Ends the shuttle and restores the route. `restore` also works. |

This command can be used by the server console, the company manager, framework admins detected by MTL-Bridge, and anyone with the `command.remshuttle` ace permission.

```cfg
add_ace group.admin command.remshuttle allow
```

## Test commands

| Command | Description |
| --- | --- |
| `/testmetrotrain [variation]` | Spawns a test metro train. `/testmetrotrain probe` lists metro variations. |
| `/deltestmetrotrain` | Removes the test train. |
| `/testoverhaultrain [variation]` | Spawns a test surface train. `/testoverhaultrain probe` lists surface variations. |
| `/testroxwoodtrain [variation]` | Spawns a test train on Roxwood rails. |

These test commands have no permission check.
