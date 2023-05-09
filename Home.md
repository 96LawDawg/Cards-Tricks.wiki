The purpose of this wiki entry to assist game developers with adding an additional game pre-set into the Cards-Tricks room. This discussion assumes you have a basic familiarity with how to edit games using the advanced editor features of virtualtabletop.io. If not, you should familiarize yourself with the editor features and the basics of widget properties and routines using the [VTT wiki and tutorials](https://github.com/ArnoldSmith86/virtualtabletop/wiki).

Adding a new game pre-set consists of the following basic steps:

1. In the Cards-Tricks room in the Public Library, view the room in the JSON Editor using ctrl-J.
2. Find a game pre-set (a blue and white widget off-screen to the left with an `id` `gameIDx` where "x" is a number from 0 to n. Try to find an existing widget that is as close as possible in rules and mechanics as an existing game.
3. Copy the widget and give it a new `text` property that is the name of the game.
4. Edit the properties and routines on the widget using the guidelines in [Game Pre-Sets](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets).
5. If necessary, make modifications to [Buttons](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons) or add new buttons. However, be careful changing anything on the buttons themselves as multiple games may already rely on the routine. It is best to off-load any special requirements to the new game widget you are creating. There are already multiple off-ramps on the buttons to call special routines. The safest way to implement new changes is to add a new button or create a specialized routine on the new game widget that is called by an existing button.
6. If specialized player aids are appropriate, see the information in ....
7. If you need to modify the properties of an existing deck or create a new deck, see the information in ...
8. Make any necessary changes to the metadata of the room to reflect your new game.

When you have made the changes, either start a pull request in GitHub (if you know how to do that), or post in the VTT Discord in the public-library channel with a link to a room with your changes and a summary of what you did.