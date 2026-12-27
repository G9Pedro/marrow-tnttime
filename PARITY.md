# Parity with TNT Time

Compared with https://github.com/shateq/tnttime, branch `latest`, commit
`899639429821c09070084c7dd05ee225c9237fc0` (for Minecraft 1.21.4). The newest published jar
(1.3.0, Minecraft 1.20.1) is older than the branch.

## Features

| Upstream | Here |
| --- | --- |
| Name tag above primed TNT with the seconds left, `0.00` | Same place, size and text |
| Time is the fuse between ticks, one tick ahead | Same |
| Seven colours by time left, white at zero | Same |
| White when "Chat colors" is off | Same |
| Seen through walls, within 64 blocks of the camera | Same |
| No settings | No settings |

## Differences

| Upstream | Here |
| --- | --- |
| The dark box is also drawn behind walls | The box is drawn only where the TNT is in sight; through walls only the faint text |
| The decimal mark follows the computer language (`3,15`) | Always a point |
| The box follows the "Text background opacity" option | Always the default, 0.25 |
| At most as many labels as TNT | At most 1024 labels |
| A new TNT has a label in its first frame | Within two ticks |
| An unused resource pack in the repository (not loaded by the mod) | Not included: its textures and the mod icon are edited Minecraft textures |

## Better than the original

| What | Proof |
| --- | --- |
| Hidden with the HUD (F1) | Test `no labels while the HUD is hidden and none after leaving the world`. Upstream's `TntEntityRendererMixin` calls `renderLabelIfPresent` directly, past the check other name tags pass |
| A named TNT shows its name and the time one above the other | Test `a named TNT keeps its name readable below the time`. Upstream draws its label just before `super.render`, at the same `nameLabelPos` |
