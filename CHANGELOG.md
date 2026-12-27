## [0.6.2] - 2026-12-27

### Fixed
- Holding Shift on a bar paged with Shift now presses that bar's buttons with Shift+1 to 6, instead of Blizzard's Action Page keys switching Action Bar 1 to another page until you switched it back. (Thanks for the report user_f81pekp2jzipatxr19614)
- Undo and Reverse for a bar import that stopped partway now put back only the slots that had moved. They used to swap the rest of the page as well, which left spells on the wrong bar.
- Unhiding all micro buttons no longer fails when a button you had hidden was removed by a game patch.
- Importing bars and the skyriding bar now work with the game's fallbacks for outdated addons switched off.

## [0.6.1] - 2026-12-02

### Improved
- **Patch 12.1.7** Updated for the new game patch, so the addon loads without being flagged out of date.

### Fixed
- Action Bar 2 is available as a paging destination for other bars.

## [0.6.0] - 2026-11-14

### Added
- **Uneven rows** With Uneven rows turned on in the settings, every horizontal action bar has a First Row Icons setting in Edit Mode, so a bar can be split into rows of different lengths, such as 6 icons over 4. A Row Alignment setting sets whether shorter rows sit left, center or right.

## [0.5.5] - 2026-11-08

### Improved
- **Edit Mode marker** Lucky's Actionbars settings in Edit Mode are marked with a clearer icon, taken from the addon's minimap icon, that stays readable at text size.

### Fixed
- On WoW Forever, Backpack only no longer leaves the dividers between the hidden bag slots showing on the Bags bar.

## [0.5.4] - 2026-11-05

### Added
- **Controller layout** On WoW Forever, the controller bars' Edit Mode settings can move the side groups and shoulder icons apart or closer, and raise or lower every group and the shoulder icons.

## [0.5.3] - 2026-11-01

### Improved
- **Mouseover fade** Faded bars at rest check the mouse about 20 times a second instead of every frame, so they cost far less while you play.

## [0.5.2] - 2026-10-26

### Added
- **Wago Addons** Lucky's Actionbars is now published on Wago Addons too, so you can install and update it with the Wago app.

## [0.5.1] - 2026-10-23

### Fixed
- Keybinds on the action bars show the short form the default bars use, such as "a-D" for Alt-D, so they stay readable on smaller buttons instead of being cut off. (Thanks for the report Halliday)
- Default action bars hidden behind Lucky's Actionbars no longer throw "Secret values are only allowed during untainted execution" errors from their cooldowns.

## [0.5.0] - 2026-10-14

### Added
- **Masque on every bar** Action Bars 1 to 8 can be skinned with Masque too, each bar in its own group, the same as Action Bars 9 to 12.

### Improved
- **Proc glow** Spell procs on Action Bars 9 to 12 show Blizzard's own proc animation instead of the older marching ants.

### Fixed
- Paged bars no longer throw "Secret values are only allowed during untainted execution" errors in combat, or show stale icons and cooldowns after you release the modifier.
