# How it works

Sculk Sight is a client-side visualiser. It estimates where a vibration can reach a selected sculk detector and draws that result as a shell around the detector. It does not change vanilla mechanics, create events, or make a server accept events that Minecraft would reject.

## The detection shell

When you track a sculk sensor, calibrated sculk sensor, or sculk shrieker, the mod evaluates block positions around it. A position is inside the geometric range when its distance from the detector is within that detector's listener radius. The outer boundary is included in the calculation; the result is not a cube-shaped range.

The shell also accounts for vibration-dampening and occlusion rules in the loaded client world. Positions blocked by the model are omitted from the visible detection set. This is a model of the loaded world, not a server-side observation.

## Boundary faces

The solver first builds the set of positions that remain reachable. The renderer then emits faces only where a reachable position touches a position outside the set. Drawing those boundary faces produces a compact surface instead of drawing every interior block position, and makes carved edges caused by occluding blocks visible.

## Colours and modes

Detector colours identify the detector whose shell is being shown:

| Detector | Shell colour |
| --- | --- |
| Sculk sensor | Amber |
| Calibrated sculk sensor | Light blue |
| Sculk shrieker | Dark red |

With **Union** mode, selected sensors are combined into one merged shape. With **Split** mode, each selected detector keeps its own coloured shell. The mode affects presentation; it does not change the underlying detector search or vanilla mechanics.

## Travel-delay labels

Press **H** to show travel-delay labels over the active shell. The labels describe the modeled travel time between a source block and the detector, in ticks; they are not redstone signal strength and do not prove that an event occurred. The overlay is shown for every tracked detector whose own delay-overlay toggle (in its Options screen) is on.

## Shell rendering and the J indicator

The shell answers “where could a vibration reach this detector under the model?” It draws geometry and can be toggled globally with **G** or per tracked row in [Settings](Settings).

The shell is drawn with two passes: a depth-tested pass for the parts of the shell you have line of sight to, and a see-through pass for the rest, so the shape reads through terrain. From inside a shell, the see-through pass's far wall would otherwise paint over nearly everything visible and wash out the room, so it fades out as the camera gets close to a block and ramps back to full within a few blocks. That fade is unconditional and has no setting of its own; [Settings](Settings) covers **Inside view**, the separate control for how strongly the see-through pass draws overall while you are inside a shell.

The **J** detection indicator answers a different question: whether the player’s current position changes between detected and not detected for any indexed, loaded sensor. It does not draw a shell and does not identify one particular sensor. Both features are client-side and depend on the world data available to the client.

For the extra event filters used by `/sculksight find`, see [Event-aware previews](Event-aware-previews). For known limits, see [Accuracy and limitations](Accuracy-and-limitations).
