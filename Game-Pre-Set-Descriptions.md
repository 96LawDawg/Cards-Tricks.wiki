The `Game` button allows players to choose from a group of games with options already pre-set. The `Game` button reloads most settings in the room based on the properties contained in widgets maintained off-screen. If you press ctrl-J to enter edit mode and then the magnifying glass, you can zoom out and see the game widgets. They are blue with white text with the name of the game. Pressing the `Game button does several things.

1. It dynamically builds a drop-down list for the player to choose from based on the `id` of the widgets with the property `"gameID": true`. In other words, it looks at all the blue and white widgets and lets the player choose one to load.
2. Once selected, the `preSetRoutine` is called to configure many of the settings for the game.
   * First, the routine loops through all of the default settings in the `Default` game widget to set a new empty baseline. This includes the `settingsArray`, `settingsDeckArray`, and `displayArray` properties.
   * Then, the routine loops those same arrays on the selected game widget to set up the new properties.
   * 
3. Finally, the routine does quite a few other things appropriate for switching between games but that are not particularly important for understanding how to add a new game.
