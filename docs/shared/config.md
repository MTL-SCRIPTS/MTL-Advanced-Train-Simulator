# config.lua

`shared/config.lua` holds the general train settings.

## General

| Option | Default | Description |
| --- | --- | --- |
| `Config.Language` | `"EN"` | Language used for text. |
| `Config.AllowedJobs` | `rem`, `stm`, `stl`, `rtl`, `exo`, `jakes`, `mta` | Starting list of jobs with access. Rebuilt from route jobs once routes are set up. |
| `Config.JobsToSendRemShuttleTo` | `stm`, `stl`, `rtl`, `exo`, `jakes`, `mta` | Bus jobs that can receive replacement shuttle routes. |
| `Config.currency` | `"$"` | Currency symbol. |
| `Config.JobSociety` | `"rem"` | Society account that receives a share of payouts. |
| `Config.JobMoney` | `10` | Percent of each stop payout sent to the society account. |
| `Config.Webhook` | `YOUR_DISCORD_WEBHOOK` | Turns on payout logging through `qb-log`. Set to `false` to disable. |
| `Config.UI.duration` | `5000` | Notification duration in ms. |

## Creation commands

| Option | Default | Description |
| --- | --- | --- |
| `Config.AdminCommand` | `'trainadmin'` | Command that opens surface route creation. |
| `Config.AdminTitle` | `'Train Admin'` | Title of the surface creation panel. |
| `Config.AdminSubtitle` | text | Subtitle of the surface creation panel. |
| `Config.MetroAdminCommand` | `'metroadmin'` | Command that opens metro route creation. |
| `Config.MetroAdminTitle` | `'Train Admin'` | Title of the metro creation panel. |
| `Config.MetroAdminSubtitle` | text | Subtitle of the metro creation panel. |

## Depots

| Option | Default | Description |
| --- | --- | --- |
| `Config.MetroZone` | `vector4(-1037.6, -2711.21, 13.69, 239.17)` | Default metro menu location. |
| `Config.FreightZone` | `vector4(-1037.6, -2711.21, 13.69, 239.17)` | Default surface menu location. |
| `Config.DepotBlips.metro` | `REM Depot`, sprite `36`, colour `3` | Blip for the metro depot. |
| `Config.DepotBlips.freight` | `EXO Depot`, sprite `36`, colour `5` | Blip for the surface depot. |

Locations and blips saved in-game override these defaults.

### Config.StationInteract

| Option | Default | Description |
| --- | --- | --- |
| `menuEnabled` | `true` | Enables the job menu. |
| `spawnMenuPeds` | `false` | Spawns a ped at the menu point. |
| `stationMenuZones` | `false` | Opens the menu at every station. |
| `pedModel` | `"s_m_m_lsmetro_01"` | Ped model when `spawnMenuPeds` is on. |
| `shuttleBusModel` | `"bus"` | Bus model used for shuttle pads. |
| `menuDistance` | `3.0` | Menu interaction distance. |
| `endShiftRadius` | `28.0` | Radius for ending a shift. |
| `boxSize` | `2.2 x 2.2 x 4.0` | Size of the interaction zone. |
| `debugZones` | `false` | Shows the zones. |
| `target` | table | Target icon, labels and distance. |

## Blips and markers

| Option | Description |
| --- | --- |
| `Config.Blips.stations` | Station blip sprite, scale, colour and name. |
| `Config.Blips.route` | Route line colour and category. |
| `Config.Markers.boarding` | Boarding marker. |
| `Config.Markers.station` | Station marker. |
| `Config.Markers.endShift` | End of shift marker. |

Players can also change these in the menu settings.

## Config.Doors

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables door controls. |
| `doorKey` | `"G"` | Default door key. |
| `openRatio` / `closedRatio` | `1.0` / `0.0` | Open and closed door positions. |
| `requireClosedDoors` | `true` | Doors must be closed before driving. |
| `requireSeatbelt` | `true` | Seatbelt must be on before driving. |
| `notifyOnBlock` | `true` | Notifies the driver when driving is blocked. |
| `metroDoorSound` | `'/html/sounds/doors.ogg'` | Metro door sound. |
| `metroDoorSoundVolume` | `0.55` | Volume of the door sound. |
| `metroMinOpenMs` | `2500` | Minimum time metro doors stay open. |

## Config.TrainSpeed

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables speed handling. |
| `maxSpeedKmh` | `900` | Maximum speed. |
| `safeSpeedKmh` | `800` | Recommended speed shown on the HUD. |
| `derailSpeedKmh` | `800` | Speed above which the train can derail. |
| `derailGraceMs` | `2500` | Time over the limit before derailing. |
| `warnSpeedKmh` | `90` | Speed for the first warning. |
| `warnCooldownMs` | `8000` | Time between warnings. |
| `acceleration` | `0.02` | Speed increase per tick. |
| `deceleration` | `0.05` | Speed decrease per tick. |
| `derailShake` | `true` | Shakes the camera on derailment. |
| `endShiftOnDerail` | `true` | Ends the shift on derailment. |

## Config.HUD

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Shows the train HUD. |
| `announceWelcome` | `true` | Plays the welcome announcement. |
| `announceGoodbye` | `true` | Plays the goodbye announcement. |
| `announceNextStop` | `true` | Announces the next stop. |
| `announceApproaching` | `true` | Announces when approaching a stop. |
| `announceArriving` | `true` | Announces arrival. |
| `slidingMessages` | list | Messages that scroll on the HUD. |

## Config.AmbientTrains

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables AI trains. |
| `enableRoxwoodTracks` | `true` | Keeps Roxwood tracks active. |
| `vanillaRandomMetro` | `true` | Keeps the stock random metro. |
| `metroSpawnSeconds` | `20` | Stock metro spawn frequency. |
| `maxAmbientFreight` | `4` | Total number of AI trains. |
| `maxPerRoute` | `1` | AI trains per route. |
| `maxPerStation` | `1` | AI trains per station. |
| `followDistance` | `55.0` | Distance kept behind another train. |
| `followSlowDistance` | `90.0` | Distance at which a train slows down. |
| `segmentSeconds` | `90` | Travel time between stations. |
| `streamDistance` / `despawnDistance` | `350.0` / `450.0` | Distances for spawning and removing surface trains. |
| `metroStreamDistance` | `900.0` | Spawn distance for metro trains. |
| `metroKeepAlive` | `true` | Keeps metro trains spawned. |
| `metroRelocateToPlayers` | `false` | Moves metro spawns toward players. |
| `spawnFreight`, `spawnPassenger`, `spawnMetro` | `true` | Which train types spawn. |
| `freightVariation`, `passengerVariation` | `nil` | Fixed variations. `nil` picks one automatically. |
| `metroVariation` | `30` | Fixed metro variation. |
| `metroDriverPed` | `'s_m_m_lsmetro_01'` | Metro AI driver. |
| `freightDriverPed` | `'s_m_y_construct_01'` | Surface AI driver. |
| `cruiseSpeed` | `15.0` | AI speed. |
| `showTrainBlips` | `true` | Shows AI trains on the map. |
| `stopFreightAtStations` | `true` | Stops surface trains at stations. |
| `freightStopRadius` | `18.0` | Stopping radius. |
| `freightStopSeconds` | `40` | Time spent at a station. |
| `freightLeaveSpeed` | `15.0` | Speed when leaving a station. |
| `openDoorsAtStops` | `true` | Opens doors at stations. |

## Config.Tickets

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables ticket machines. |
| `price` | `100` | Ticket price. |
| `chargeBank` | `true` | Charges the bank. `false` charges cash. |
| `itemName` | `nil` | Optional inventory item given with a ticket. |
| `propModel` | `'prop_train_ticket_02'` | Ticket machine model. |
| `autoPlaceAtStations` | `false` | Places a machine at every station. |
| `autoOffset` | `x = 1.5` | Offset for auto-placed machines. |
| `requireTicketToRide` | `false` | Requires a ticket to ride. |
| `label` | `'Buy train ticket'` | Target label. |
| `targetDistance` | `2.0` | Target distance. |

## Config.PlayerRide

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Lets players ride trains as passengers. |
| `enterDistance` | `4.5` | Boarding distance. |
| `requirePassForMetro` | `true` | Requires a pass or ticket to ride the metro. |

## Train packs

| Option | Default | Description |
| --- | --- | --- |
| `Config.SurfacePack` | `'overhauled'` | `'overhauled'` for the custom pack or `'metro'` for vanilla metro trains. |
| `Config.OverhauledResource` | `'overhauledtrains'` | Folder name of the custom train pack. |
| `Config.OverhauledVariation` | `52` | Preferred surface variation. |
| `Config.InvertTrainSpawnDirection` | `false` | Flips the spawn direction if trains face the wrong way. |

### Config.Metro

| Option | Default | Description |
| --- | --- | --- |
| `trainVariation` | `30` | Default metro variation. |
| `elrtVariations` | REM metro (ELRT) | Variations shown in the picker. |
| `models` | ELRT models and `metrotrain` | Models to load. |
| `engineModels` | `elrtcab`, `metrotrain` | Valid lead engines. |

### Config.Surface

| Option | Default | Description |
| --- | --- | --- |
| `passengerVariations` | `31` to `35` | Passenger consists. |
| `freightVariations` | `36` to `43` | Freight consists. |
| `trainVariationsMetro` | `15`, `24` to `28` | Vanilla metro consists. |
| `passengerEngineModels` | Streak models | Passenger engines. |
| `freightEngineModels` | SD70, GEVO and freight models | Freight engines. |
| `models` | list | Models to load. |
| `engineModels` | list | Valid lead engines. |

Each variation entry has `variation`, `name` and `engine`. Variation indexes depend on the train packs your server loads, so confirm them with `/testoverhaultrain probe`.

## Config.Menu

Default labels for the job menus, such as `metroBrandTitle` (`"Montreal REM"`), `freightBrandTitle` (`"Réseau EXO"`), badges and job labels. Names saved in-game override these.

## Config.StationProps

Shelter and ticket machine props available when building a route. Each entry has a `name` and a `label`.

## Config.Management

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables company management. |
| `businessId` | `"rem"` | Company ID. |
| `businessName` | `"Montreal REM Operations"` | Company name. |
| `purchaseCost` | `1200000` | Price to buy the company. |
| `minPurchaseLevel` | `1` | Level needed to buy. |
| `purchaseAccount` | `"bank"` | `"bank"` or `"cash"`. |
| `revenueSharePercent` | `100` | Percent of revenue added to the company. |
| `description`, `benefits` | text | Text shown on the purchase screen. |

## Config.RemShuttle

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables replacement bus shuttles. |
| `transitResource` | `'MTL-Advanced-Bus-Simulator'` | Bus resource. |
| `defaultOutageMinutes` | `30` | Default outage length. |
| `pedOffsetDistance` | `14.0` | Fallback offset when a station has no shuttle stop. |
| `offerLabelPrefix` | `'Navette'` | Prefix for shuttle route names. |
| `jobLockToCompany` | `true` | Limits the shuttle to the chosen company's jobs. |
| `networkOutageRandomStops` | `true` | Picks random stops for network outages. |
| `networkOutageRandomStopCount` | `true` | Randomizes the number of stops. |
| `minNavetteStops` | `2` | Minimum stops on a shuttle route. |
| `adminCommand` | `'remshuttle'` | Shuttle command name. |
| `notifyOperators` | `true` | Notifies operators. |

## Config.Profile

| Option | Default | Description |
| --- | --- | --- |
| `currencySymbol` | `"$"` | Currency symbol on the profile. |
| `thousandsSeparator` | `","` | Thousands separator. Use `""` to disable. |
| `requireUniformBeforeShift` | `false` | Requires a uniform before starting a route. |

## Config.Uniforms

| Uniform | Level | XP bonus | Money bonus |
| --- | --- | --- | --- |
| REM Operator | 1 | 5% | 3% |
| Maintenance | 3 | 8% | 5% |
| Supervisor | 8 | 12% | 8% |

Each uniform has male and female clothing components. Adjust the drawable and texture IDs for your clothing pack.
