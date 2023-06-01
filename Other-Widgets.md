There are a few other important widgets maintained off-screen that you should be aware of. A couple of these relate to [Cards and Decks](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks) which you can read about there. The other widgets are described below:

### playerAidDetail1

This seat widget is located off-screen to the right. For [player aids](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#playeraidbutton) that use a scoreboard type widget to create tabular information, one or more seats are needed to interact with scoreboards. The `playerAidDetail1` widget is not intended to be used by players. Other routines in the room that relay on seats specifically list seats 1 - 8 and do not list `playerAidDetail1`. Otherwise, `playerAidDetail1` would be included in turns, dealing cards, and scoreboard operations. Instead, this seat, is controlled through routines and not by a player sitting there.

The `playerAidDetail1` widget only holds information used in preparing the player aid tables. Each table that needs to be created should have an array similar to what you see there currently. The array needs to be named "score99" where the number part is the same as the number in the `gameID`. Letters can be used after the number when there are multiple player aids for that game, such as "score99a". For more information about how to add this type of player aid to a game, see [_playerAidButton_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#playeraidbutton) and the [_playerAidHeader1_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#playeraidheader1) property.

There is also a `playerAidDetail2` widget that does the same thing and others can be added if needed.

### routines

This basic widget is located off-screen to the right. This sort of widget is very common in VTT rooms as a centralized location to place routines that are `CALL`ed from multiple places. If you need a place to put a routine like that, this is it. Otherwise, routines should be located on the buttons that use them or in a routine on the specialized game type widgets.

### suitDice

This is a VTT dice widget that is hidden by default. When displayed using the `suitDice` property of [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#deckdicefaces), it appears in the top-right portion of the room. The dice is adaptive and can handle any number of faces (although anything more than 2 and less than 6 will display as a 4-sided dice; don't worry, they all have an equal chance of actually showing up). The images or text on the dice are set using the [_deckDiceFaces_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#deckdicefaces) property on each deck.