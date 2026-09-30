# Configuration reference

Sculk Sight stores persistent settings in `config/sculksight.json`, under the active loader's config directory. The settings screen writes the file when a persistent value changes.

## Stored keys

| Key | Type | Meaning |
| --- | --- | --- |
| `shellOpacityPercent` | integer, 0–100 | Shell opacity. The default is 25. |
| `renderPolicy` | `"union"` or `"per_sensor"` | Whether selected shells are merged or rendered separately. The default is `"union"`. |
| `seeThroughInsideMode` | `"full"`, `"weak"`, or `"off"` | How strongly the see-through pass draws while you are standing inside a shell. The default is `"full"`. |
| `trackedSensors` | array of objects | Persistent tracked rows. Each object contains integer `x`, `y`, `z`, string `name`, boolean `enabled`, and boolean `delayOverlayEnabled` (whether this sensor's travel-delay labels appear when the delay overlay is on). |
| `radiusAuditCap` | integer, 1–256 | Maximum number of detectors selected by a find; the default is 32. |

Example shape:

```json
{
  "shellOpacityPercent": 25,
  "renderPolicy": "union",
  "seeThroughInsideMode": "full",
  "radiusAuditCap": 32,
  "trackedSensors": [
    {
      "x": 12,
      "y": 64,
      "z": -8,
      "name": "Entrance sensor",
      "enabled": true,
      "delayOverlayEnabled": false
    }
  ]
}
```

The active live-find query, its **Shown** choices, and the **G**, **H**, and **J** toggle states are session state and are not stored here. Hand-editing is possible, but keep values within the documented types and ranges. Invalid or missing values are repaired or replaced with defaults and reported in the log; a value with the wrong type can make the file malformed for that key.
