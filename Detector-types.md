# Detector types

Sculk Sight supports three detector blocks: sculk sensors, calibrated sculk sensors, and sculk shriekers. All three can be tracked with **K** or selected by `/sculksight find`.

| Type name | Block | Shell colour | Find value |
| --- | --- | --- | --- |
| Sculk sensor | Sculk Sensor | Amber | `sensor` |
| Calibrated sculk sensor | Calibrated Sculk Sensor | Light blue | `calibrated` |
| Sculk shrieker | Sculk Shrieker | Dark red | `shrieker` |

Use `all` to select all three supported types. A sculk catalyst is not a supported detector type.

Calibrated sensors add frequency filtering to the event-aware preview. When their client-visible tuning state is unavailable or stale, the preview shows unknown rather than guessing. See [Event-aware previews](Event-aware-previews).
