# Finding detectors

`/sculksight find` selects nearby sculk detectors without requiring you to aim at each one. It is a client-side command: it is entered in chat, but it does not send the command to the server.

## Command syntax

```text
/sculksight find <type> <radius> <mode>
```

All three arguments are required.

| Argument | Values | Meaning |
| --- | --- | --- |
| `type` | `all`, `sensor`, `calibrated`, `shrieker` | Which detector blocks to select. |
| `radius` | `1`–`512` | Search radius in blocks. |
| `mode` | `static`, `live` | Whether to save the selection or follow the player. |

Examples:

```text
/sculksight find all 32 static
/sculksight find sensor 64 live
/sculksight find calibrated 16 static
/sculksight find shrieker 128 live
```

## Static finds

`static` selects detectors where you are standing and adds them to the **Tracked sensors** list. The entries are saved in `config/sculksight.json`, can be renamed or disabled in [Settings](Settings), and stay at their selected positions when you move away.

A find can select at most 32 detectors by default. If more detectors match, the command reports that it truncated the selection. The tracked list has the same 32-detector bound, so a complete default-cap find can be pinned as tracked sensors.

## Live finds

`live` reselects detectors as you move. Its shells appear and disappear with the current player position, and the selection is shown in the settings screen under **Live find**. Each selected row has a **Shown** toggle for hiding that shell during the current query.

Live-find state is temporary. Running another find replaces the current live query. Leaving the world clears it. **Pin all** converts the current selection into tracked sensors, saves those entries, and ends the live query; this is equivalent in outcome to choosing `static` after inspecting the selection.

If the active query finds nothing, the settings screen keeps the live-find heading and reports that no detectors are in range from the current position. For preview categories, see [Event-aware previews](Event-aware-previews).
