This page lists all the new lua functions Shadow Engine has to offer that aren't present in Psych Engine.

[Click here to see all of Psych Engine's lua functions.](https://shadowmario.github.io/psychengine.lua/)

### flipHud()
Swaps the notes and icon's positions.
- flipHud(true) - flips the hud (set to true by default if left empty).
- flipHud(false) - reverses the hud back to normal.

**NOTE:** the strums do not swap back if called false, only the icons and healthbar do as of now.

**NOTE 2:** the strums won't swap if there's dialogue in the song as of now.

### showOnlyStrums()
Hides the current hud elements except for the strums.
- showOnlyStrum(true) - hides mostly everything (set to true by default if left empty).
- showOnlyStrum(false) - sets everything back to visible, if not affected by any settings (ex: hideHud).
