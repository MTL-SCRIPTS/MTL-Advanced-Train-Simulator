# passengers.lua

`shared/passengers.lua` controls NPC passengers.

## Config.PassengerModels

A long list of ped models used for passengers. Add or remove models to change who rides your trains.

## Config.Passengers

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | not set (`true`) | Add `enabled = false` to turn passengers off. |
| `boardingDuration` | `4000` | Base boarding time in ms. |
| `boardingMsPerPassenger` | `450` | Extra time per passenger in ms. |
| `boardDistance` | `25.0` | Boarding distance. |
| `spawnSpacing` | `0.85` | Spacing between waiting passengers. |
| `dropOffOnNextStop` | `true` | Passengers leave at the next stop. |
| `blockDoorsWhileBoarding` | `true` | Doors cannot close while passengers board or leave. |
