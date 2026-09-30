# Accuracy and limitations

Sculk Sight is a client-side model and visualiser. It is useful for inspecting loaded detector layouts, but it is not a server-side authority and cannot guarantee that every preview matches a future or unseen vanilla event.

## Current boundaries

- **Client-side only.** The mod does not run on the server and does not change vanilla detection mechanics.
- **Loaded-world data.** Shells, the J indicator, detector searches, and calibrated previews depend on information available to the client. Unloaded or stale state can produce missing results or an explicit unknown calibrated result.
- **32 tracked detectors.** The tracked list is capped at 32 entries. A find also uses a 32-detector selection cap by default.
- **Command radius.** `/sculksight find` accepts a radius from 1 through 512 blocks.
- **Delay labels are per-sensor.** The **H** overlay shows labels only for tracked detectors, each controlled by its own delay-overlay toggle in that sensor's Options screen; a detector found through `/sculksight find` and never pinned to the tracked list has no such toggle and shows no labels.
- **Calibrated state can be unknown.** The preview does not guess a tuning value when the required client state is unavailable or may be stale.
- **Version-sensitive mechanics.** This release targets Minecraft 26.2. Minecraft's event list, listener rules, and notification metadata can change in another game version.
- **Model versus guarantee.** Geometry, source validity, event reach, and frequency matching are modeled separately. A preview agrees with the inputs known to the client; it is not a claim that vanilla has observed or accepted an event.
- **Development verification commands are not normal features.** The `/sculksight-verify`, `/sculksight-verify-detection`, and `/sculksight-verify-index` commands are registered only in development environments and are not included in normal release use.

For the shell's calculation and presentation, see [How it works](How-it-works). For the categories shown by `/sculksight find`, see [Event-aware previews](Event-aware-previews).
