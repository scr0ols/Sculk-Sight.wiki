# Configuration reference

Sculk Sight stores persistent settings in `config/sculksight.json`, under the active loader's config directory. The settings screen writes the file when a persistent value changes.

## Stored keys

| Key | Type | Meaning |
| --- | --- | --- |
| `shellOpacityPercent` | integer, 0–100 | Shell opacity. The default is 25. |
| `renderPolicy` | `"union"` or `"per_sensor"` | Whether selected shells are merged or rendered separately. The default is `"union"`. |
| `trackedSensors` | array of objects | Persistent tracked rows. Each object contains integer `x`, `y`, `z`, string `name`, and boolean `enabled`. |
| `radiusAuditCap` | integer, 1–256 | Maximum number of detectors selected by a find; the default is 32. |

Example shape:

```json
{
  "shellOpacityPercent": 25,
  "renderPolicy": "union",
  "radiusAuditCap": 32,
  "trackedSensors": [
    {
      "x": 12,
      "y": 64,
      "z": -8,
      "name": "Entrance sensor",
      "enabled": true
    }
  ]
}
```

The active live-find query, its **Shown** choices, and the **G**, **H**, and **J** toggle states are session state and are not stored here. Hand-editing is possible, but keep values within the documented types and ranges. Invalid or missing values are repaired or replaced with defaults and reported in the log; a value with the wrong type can make the file malformed for that key.
