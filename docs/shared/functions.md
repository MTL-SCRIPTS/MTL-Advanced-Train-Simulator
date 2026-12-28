# functions.lua

`shared/functions.lua` contains helper functions used by the client and server. Most servers only need to change the other config files.

| Area | Examples |
| --- | --- |
| Train variations | `Config.GetTrainVariationCatalog`, `Config.FindTrainVariationName` |
| Leveling and pay | `Config.Leveling.CalculateCombinedStopRewards`, `Config.Leveling.CalculateShiftCompletionRewards` |
| Routes and access | `Config.GetRouteDefinition`, `Config.IsRouteUnlocked`, `Config.PlayerMayAccessRoute` |
| Shuttles | `Config.BuildRemShuttlePayload`, `Config.ResolveShuttleStop` |
| Stop name import | `MTL_ParseStopNameList`, `MTL_ExtractStopNamesFromHtml` |
