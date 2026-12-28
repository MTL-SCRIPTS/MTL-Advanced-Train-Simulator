# shared

Routes, depots and fare passes are managed in-game from the tablet and saved to the database. The `shared` folder holds the remaining editable options.

| File | What it controls |
| --- | --- |
| [config.lua](config.md) | Jobs, depots, driving, trains, tickets, company and uniforms |
| [routes.lua](routes.md) | Metro and surface menu themes |
| [airoutes.lua](airoutes.md) | Buyable AI routes for the company |
| [leveling.lua](leveling.md) | XP, pay and bonuses |
| [passengers.lua](passengers.md) | Passenger models and boarding |
| [functions.lua](functions.md) | Shared helper functions |

Translations are in `locales/*.lua`. Choose one with `Config.Language`: `EN`, `DE`, `ES`, `FR`, `IT`, `NL`, `PL`, `PT`, `RU` or `ZH`.

The route creation scripts `client/utils/cl-creation.lua` and `server/utils/sv-creation.lua` are also editable.
