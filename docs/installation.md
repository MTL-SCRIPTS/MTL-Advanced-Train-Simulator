# Installation

## 1. Add the resource

Place the `MTL-Advanced-Train-Simulator` folder in your server's `resources` folder. Keep the folder name unchanged.

## 2. Import the database

Run the `main.sql` file for your framework:

| Framework | File |
| --- | --- |
| QBCore | `sql/QBCore/main.sql` |
| Qbox | `sql/Qbox/main.sql` |
| ESX | `sql/ESX/main.sql` |

This creates the level, business, maintenance, route and fare tables.

- `sql/alter_missing_columns.sql` is for existing databases that are missing newer columns. Run it one statement at a time and skip any statement that reports a duplicate column.
- `refresh.sql` in each framework folder deletes the route, maintenance, business and level tables. Only use it when you want to start over.

## 3. Jobs and items

Make sure the jobs in `Config.AllowedJobs` exist in your framework. By default these are `rem`, `stm`, `stl`, `rtl`, `exo`, `jakes` and `mta`.

No inventory items are needed. If you want tickets to be physical items, add your own item and set `Config.Tickets.itemName`.

## 4. Start the resources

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

## 5. Configure

1. Open `shared/config.lua` and set `Config.Language`, `Config.AllowedJobs` and `Config.JobSociety`.
2. Check the train variation indexes in `Config.Metro` and `Config.Surface` against your train pack. Use `/testmetrotrain probe` and `/testoverhaultrain probe` to find them.
3. Review `Config.TrainSpeed`. The default speed limits are very high.
4. Set `Config.Webhook` to `false` unless you use `qb-log`.
5. Adjust the clothing IDs in `Config.Uniforms` for your clothing pack.

## 6. Set up in-game

There are no built-in routes. While on an allowed job:

1. Use `/metroadmin` for metro lines or `/trainadmin` for surface lines.
2. Set the depot point and create a route.
3. Add stations with `INSERT` or `/addstation`.
4. Create fare passes in the Transit app under Train.
