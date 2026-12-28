# leveling.lua

`shared/leveling.lua` controls operator progression and pay.

## Config.Leveling

| Option | Default | Description |
| --- | --- | --- |
| `maxLevel` | `50` | Maximum level. |
| `baseXP` | `100` | Base XP per stop. |
| `baseMoney` | `500` | Base pay per stop. |
| `basePassengersPerStop` | `2` | Passengers per stop at level 1. |
| `passengerPerLevel` | `1` | Extra passengers per level. |
| `baseStopsPerShift` | `2` | Stops per shift at level 1. |
| `stopsPerLevel` | `1` | Extra stops per level. |
| `returnDepotRadius` | `28.0` | Radius for ending a shift. |

### shiftCompletion

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Pays a bonus for finishing a shift. |
| `baseXP` | `200` | Base bonus XP. |
| `baseMoney` | `1000` | Base bonus money. |
| `xpPerStopCompleted` | `40` | Extra XP per stop. |
| `moneyPerStopCompleted` | `150` | Extra money per stop. |
| `applyRouteTypeBonus` | `true` | Applies the route type bonus. |
| `applyUniformBonus` | `true` | Applies the uniform bonus. |

### TrainLevelingXp

Percentage bonuses for `money` and `xp` by level. Levels above the last listed value scale up from that value.

| Key | Description |
| --- | --- |
| `distance` | Distance route type. |
| `NightRoute` | Night route type. |
| `fast` | Fast route type. |
| `EveningRoutes` | Evening route type. |
| `passengers` | Passenger bonus. |
| `satisfaction` | Satisfaction bonus. |
| `weather` | One bonus per weather type. |

Add a new key with the same shape to create a custom route type. `StackBonusKeys` lists the bonuses that stack on every stop (`passengers` and `satisfaction` by default).

### levelRequirements

Total XP needed for each level, from `0` at level 1 to `1274000` at level 50. Above level 10 only levels 15, 20, 25, 30, 40 and 50 are listed. Add an entry for every level if you want players to progress one level at a time.
