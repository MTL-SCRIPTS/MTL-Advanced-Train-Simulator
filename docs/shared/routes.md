# routes.lua

`shared/routes.lua` decides which job menu a route belongs to. Routes themselves are created in-game and stored in the database.

## Config.MenuThemes

| Theme | Line types | Train kinds |
| --- | --- | --- |
| `metro` | `metro`, `rem` | `elrt`, `metro`, `metrotrain` |
| `freight` | `surface`, `mainline`, `freight`, `exo` | `passenger`, `freight` |

## Config.ProgressionRoutes

Empty by default. Routes created in-game are merged into this list at runtime.
