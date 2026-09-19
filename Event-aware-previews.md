# Event-aware previews

The `/sculksight find` result includes an event-aware preview for the current player position. It is a client-side estimate of several independent conditions; it is not a confirmation that vanilla activated a sensor.

## Separate result categories

The preview keeps these checks separate:

| Category | Meaning |
| --- | --- |
| Geometry blocking | The loaded-world geometry model blocks the path to the detector. |
| Source validity | The modeled source would be rejected by source-side rules such as dampening, spectator state, or invalid sneaking context. |
| Event notification reach | The source is outside the notification sweep for the selected event. This is separate from the detector's listener radius. |
| Calibrated-frequency matching | A calibrated sensor's known tuning is compared with the selected event frequency. Tuning zero bypasses the equality check. |
| Unknown | The client cannot safely use the calibrated tuning state, or another required input is unavailable. Unknown is not a mismatch and is not tuning zero. |

The current player-facing preview is for a `BOUNCE` event and labels itself “event layer only.” It assumes the loaded client state is synchronized and says explicitly that it is not confirmation of vanilla activation.

## Minecraft 26.2 event metadata

The event layer preserves event-specific notification metadata rather than treating every event as one radius:

| Event metadata | Notification radius | Frequency in the current model |
| --- | ---: | --- |
| Default events | 16 blocks | Event-specific frequency when supplied by Minecraft |
| Jukebox play and stop | 10 blocks | Event-specific frequency when supplied by Minecraft |
| Shrieks | 32 blocks | Event-specific frequency when supplied by Minecraft |
| `BOUNCE` | 16 blocks | 2 |

These notification distances describe the event dispatcher’s candidate sweep. They do not replace the detector’s own listener-radius or geometry checks, and they do not mean every event uses the same distance.

## Reading unknown calibrated state

The client derives a calibrated sensor’s tuning from the opposite-facing neighbor’s signal when that state is loaded and synchronized. If the required state is unavailable or stale, the preview reports **unknown**. Wait for the relevant client world data to be available and rerun the command; do not read unknown as a failed frequency match.

For the broader shell model, see [How it works](How-it-works). For limitations and the difference between a preview and vanilla activation, see [Accuracy and limitations](Accuracy-and-limitations).
