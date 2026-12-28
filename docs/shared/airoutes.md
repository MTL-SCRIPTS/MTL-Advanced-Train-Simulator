# airoutes.lua

`shared/airoutes.lua` defines the AI routes the company owner can buy from the treasury. Active routes pay passive income into the company balance.

## Config.AIRoutes.settings

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables AI routes. |
| `maxOwnedRoutes` | `5` | Maximum owned routes. |
| `maxActiveRoutes` | `3` | Maximum active routes. |
| `incomeEnabled` | `true` | Pays income from active routes. |
| `tickSeconds` | `60` | How often payouts are checked. |

## Config.AIRoutes.routes

| Route | Level | Cost | Income | Cycle |
| --- | --- | --- | --- | --- |
| AI Airport Shuttle | 1 | 75,000 | 900 | 25 min |
| AI Marie-Curie Local | 2 | 125,000 | 1,400 | 30 min |
| AI West Island Line | 4 | 220,000 | 2,200 | 35 min |
| AI REM Core | 6 | 350,000 | 3,200 | 40 min |
| AI Full REM Line | 10 | 550,000 | 4,800 | 45 min |

| Field | Description |
| --- | --- |
| `id` | Unique route ID. |
| `label`, `description`, `icon` | Display details. |
| `linkedRoute` | Related route ID. |
| `purchaseCost` | Purchase price. |
| `sellRefundPercent` | Percent refunded when sold. |
| `incomePerCycle` | Income per cycle. |
| `cycleMinutes` | Length of a cycle. |
| `requiredLevel` | Level needed to buy. |
