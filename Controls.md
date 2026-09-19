# Controls

To get started, aim at a sculk sensor, calibrated sculk sensor, or sculk shrieker and press **K**. Sculk Sight will track that detector and draw its detection area. You can track up to 32 detectors at once.

| Key | Action |
| --- | --- |
| **K** | Track the detector you are aiming at. |
| **G** | Toggle rendering for all tracked detectors. |
| **H** | Toggle travel-delay labels for the first enabled tracked detector. |
| **J** | Toggle the detection indicator, which reports changes to your detected/not-detected state in chat. |
| **B** | Open the settings screen. |

All five keys are rebindable under **Options → Controls → Miscellaneous**.

## Detector colours

- **Amber:** sculk sensor.
- **Light blue:** calibrated sculk sensor.
- **Dark red:** sculk shrieker.

Persistent settings and tracked detectors are saved in `config/sculksight.json`. The **G**, **H**, and **J** toggle states reset when the game restarts.

## Find nearby detectors

Use `/sculksight find <type> <radius> <mode>` to select nearby detectors without aiming at each one. Choose `all`, `sensor`, `calibrated`, or `shrieker`; a radius from 1 to 512; and either `static` or `live`. Static results are saved as tracked detectors. Live results follow the player for the session and can be pinned from the settings screen.

Find previews are event-aware: they distinguish geometry blocking, source validity, event notification reach, and calibrated-frequency matching. An unavailable calibrated state is reported as unknown. Minecraft 26.2's `BOUNCE` event and event-specific notification radii are included.
