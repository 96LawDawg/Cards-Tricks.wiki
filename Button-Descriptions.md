This page describes many of the key buttons (and other clickable widgets) available in the Cards-Tricks room. Not all buttons are included as the focus of this page is on how the button routines can be modified or enhanced to support additional pre-set games.  For purposes of this discussion, the buttons are divided into 2 categories: those used before and after play and those used during play. Within each category, the buttons are listed alphabetically by widget `id` with the text that appears on the button as a parenthetical.

# Before and After Play

### preSetsButton
_Game_
The Game button allows players to choose from a group of games with options already pre-set. The Game button reloads most settings in the room based on the properties contained in widgets maintained off-screen. Pressing the Game button does several things.

It dynamically builds a drop-down list for the player to choose from based on the id of the widgets with the property "gameID": true. In other words, it looks at all the blue and white widgets and lets the player choose one to load.
Once selected, the preSetRoutine is called to configure many of the settings for the game.
First, the routine loops through all of the default settings in the Default game widget to set a new empty baseline. This includes the [settingsArray](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets-Descriptions#settingsArray), [settingsDecksArray](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets-Descriptions#settingsDecksArray), and [displayArray](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets-Descriptions#displayArray) objects.
Then, the routine loops those same arrays on the selected game widget to set up the new properties.
The called routine then calls another routine used to refine a few specific settings that do not easily fall within other groupings. Each game widget can have a [preSetExceptionsRoutine](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets-Descriptions#preSetExceptionsRoutine) on it to make those small tweaks. But whenever that is added, the "Default" game widget needs code to reverse those changes in its preSetExceptionsRoutine routine.
Finally, the main button routine then does quite a few other things appropriate for switching between games but that are not particularly important for understanding how to add a new game.



# During Play