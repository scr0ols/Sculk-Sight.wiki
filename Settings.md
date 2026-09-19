# Settings

Open the Sculk Sight settings screen with **B** during gameplay. The key is rebindable under **Options → Controls → Miscellaneous**. On Fabric, the screen is also available through Mod Menu when Mod Menu is installed. On NeoForge, it is available from the Sculk Sight entry in the Mods screen.

## Appearance and toggles

| Control | What it does | Persistent? |
| --- | --- | --- |
| Shell opacity | Changes how solid the shell looks. The see-through pass follows the same slider. | Yes |
| Mode: Union | Combines selected shells into one merged shape. | Yes |
| Mode: Split | Draws one coloured shell per selected detector. | Yes |
| Global render | Turns all shell rendering on or off without changing tracked rows. Same as **G**. | No; session-only |
| Delay overlay | Shows or hides travel-delay labels. Same as **H**. | No; session-only |
| Detection indicator | Reports detected/not-detected transitions in chat. Same as **J**. | No; session-only |

## Tracked sensor rows

Each tracked row identifies a detector by name and coordinates. **Rename** changes its display name, **Enabled** controls whether its shell is rendered, and **Remove** deletes it from the tracked list. Changes apply immediately.

Tracked detectors are persistent and are saved with the other configuration values. A detector tracked with **K** and a detector added by a `static` find use the same list.

## Live-find rows

When a `live` find is active, the screen lists the current selection below the tracked rows. **Shown** hides or reveals one selected shell for the current query. **Pin all** moves the current selection into the persistent tracked list and ends the live find.

Live-find selection and its **Shown** choices are session-only. They are not written to the configuration file. Running another find or leaving the world clears the live query.

## Persisted and temporary state

The persistent file is `config/sculksight.json` inside the loader's config directory. The distinction is intentional:

| State | Saved between sessions? |
| --- | --- |
| Shell opacity | Yes |
| Union/Split mode | Yes |
| Tracked detector names, positions, and enabled flags | Yes |
| Global render toggle | No |
| Delay overlay toggle | No |
| Detection indicator toggle | No |
| Active live-find query and Shown choices | No |

See [Configuration reference](Configuration-reference) for the file's stored keys.
