# EUI-PetXP

[![Release](https://img.shields.io/github/v/release/Langmans/EUI-PetXP?include_prereleases)](https://github.com/Langmans/EUI-PetXP/releases)
![WoW: Forever](https://img.shields.io/badge/WoW-Forever%20%2816001%29-c79c6e)
![EllesmereUI](https://img.shields.io/badge/needs-EllesmereUI-blue)

A hunter pet experience bar for EllesmereUI, built like the Action Bars XP bar
(dark background, 1px border, centred text in the Action Bars font, tooltip on
hover). Fill colour is the hunter class colour.

![The Pet XP bar in the hunter colour with the pet's name, loyalty in its rank's colour, level and percentage; its tooltip with level, XP and what is left; the Pet XP Bar block beside the XP block in EllesmereUI's DataBars; the six loyalty colours.](media/petxp.svg)

- Shows only while the pet can gain experience (`GetPetExperience()` max above
  0, pet level below the hunter's), so it stays hidden without a pet, with a
  warlock demon, and while the pet is at the hunter's level, the way
  EllesmereUI's XP block collapses at the level cap. It returns when the hunter
  levels.
- Text: `<pet name>, <loyalty>, <level> - <pct>%`. The tooltip adds the raw
  numbers and what is left.
- Loyalty: the name comes from `C_PetInfo.GetPetLoyalty()` (WoW Forever returns
  the rank name, e.g. "Faithful"), falling back to the classic global
  `GetPetLoyalty()` ("Loyalty Level 3 (Faithful)"). The rank 1-6 is worked out
  from the training points, which total `pet level * (rank - 1)`, so it needs
  no localized names; it colours the name on a gradient from the Friendly to
  the Exalted colour of EllesmereUI's reputation bar. `UNIT_PET_TRAINING_POINTS`
  updates the text on a rank change.
- Every value read from the client is checked for type and `issecretvalue`
  before it is compared or concatenated; a hidden value drops that part of the
  text (or hides the bar, for the XP numbers) instead of raising an error.
- Position, width and height belong to EllesmereUI unlock mode: the element is
  "Pet XP Bar" in the Action Bars group. Its Anchor To and Width Match tools can
  attach it to the pet unit frame.
- `/petxp bar [on|off]` switches the standalone bar (toggles without an
  argument). Switched off, it also has no mover in unlock mode. The DataBars
  block below is not affected.
- Saved in `EUIPetXPDB` (account-wide): `enabled`, `pos`, `width`, `height`.

## DataBars block

With EllesmereUI DataBars loaded, the addon also adds a **Pet XP Bar** block
type to the DataBars "Add Block" picker, next to XP / Reputation Bar. It looks
like that block (label `<pet name>, <loyalty>, <level> - <pct>%`, coloured the
same way as the bar text, over a thin bar in the hunter
colour, tooltip with the numbers) and collapses out of the bar when there is no
pet XP to show.

DataBars has no public API for this. `DataBarBlock.lua` reaches its namespace
through `EllesmereUI._ModuleNS.EllesmereUIDataBars` and adds entries to
`BLOCK_TYPES`, `BLOCK_DEFAULTS` and `BlockFactories`. Every table and helper is
checked first, so a DataBars update that changes them makes the block disappear
from the picker rather than raise errors. The block has no settings of its own
yet (no type-specific rows in the DataBars options page).

## Files

- `Core.lua`: settings (`ns.Get`, `ns.Cfg`), the pet's experience (`ns.PetXP`)
  and the shared title with the loyalty colour (`ns.PetTitle`).
- `Click.lua`: the secure left-click overlay that opens the pet page of the
  character window; shared by the bar and the block.
- `Bar.lua`: the standalone bar and its unlock-mode element.
- `Commands.lua`: `/petxp`.
- `DataBarBlock.lua`: the DataBars block.

## Install

Junction this folder into the client's `Interface\AddOns`:

```
New-Item -ItemType Junction -Path "<WoW>\_classic_beta_\Interface\AddOns\EUI-PetXP" -Target "<this folder>"
```
