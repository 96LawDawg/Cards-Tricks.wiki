This page describes many of the key buttons (and other clickable widgets) available in the Card Games room. Not all buttons are included as the focus of this page is on how the button routines can be modified or enhanced to support additional pre-set games.  For purposes of this discussion, the buttons are divided into 2 categories: those used before and after play and those used during play. Within each category, the buttons are listed alphabetically by widget `id` with the text that appears on the button in italics directly below the `id`.

# Before and After Play

### preSetsButton
_Game_

The Game button allows players to choose from a group of games with options already pre-set. The Game button reloads most settings in the room based on the properties contained in widgets maintained off-screen. Pressing this button does several things:

1. It dynamically builds a drop-down list for the player to choose from based on the `id` of the widgets with the property `"gameID": true`. In other words, it looks at all the off-screen blue and white widgets and lets the player choose one to load.
2. Once selected, the `preSetRoutine` is called to configure many of the settings for the game.
   * First, the routine loops through all of the default settings in the "Default" game widget to set a new empty baseline. This includes the [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray), [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray), and [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray) objects.
   * Then, the routine loops those same arrays on the selected game widget to set up the new properties.
   * Next, the cards are created from a clone template. Each time the preset is changed, all cards are deleted and new cards based on the settings in the preset are cloned.
   * The called routine then calls another routine used to refine a few specific settings that do not easily fall within other groupings. Each game widget can have a [_preSetExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#presetexceptionsroutine) on it to make those small tweaks. But whenever that is added, the "Default" game widget needs code to reverse those changes in its `preSetExceptionsRoutine` routine. Games can also have a [_postSetExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#postsetexceptionsroutine) that is called as the very last group of functions when setting up the pre-set game.
3. Finally, the main button routine then does quite a few other things appropriate for switching between games but that are not particularly important for understanding how to add a new game.

### resetScoresButton
_Reset Scores_

This button is intended to be used after a game is over if players want to start another round of the same game. It is also used during testing of new games. This button does the following:

1. Erases all existing score values on all seats and scoreboards.
2. Sets the trick count display (below [Recall & Shuffle](#recallbutton) button) to 0.
3. Resets all bid information, the [trump indicator](#trump), the declarer indicator, the variable team widgets, and the turn indicator.
4. Deletes all items taken from the [Items](#itemsbutton) tray.
5. If the game has a default pre-set [trump](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#trumps), that is set.

### settings
_Visuals & Other_

This button is used to change a variety of visual aspects of the game. When the button is clicked, it shows the player a drop-down menu of available actions. If any settings are changed, a `changeRoutine` for those settings are immediately activated when the player confirms their choices. The details of what each setting does are described in [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray). In addition to those `changeRoutine`s, clicking the button also displays the [Message](#messageButton) button, if appropriate.

### settingsDecks
_Decks & Players_

This button is used to change a variety of game elements and mechanics. When the button is clicked, it shows the player a drop-down menu of available actions. If any settings are changed, a `changeRoutine` for those settings are immediately activated when the player confirms their choices. The details of what each setting does are described in [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray).

### versionButton
_Version_

This button only appears on some pre-sets. It is used to make minor changes to certain game elements. This is used in place of a separate entry on the pre-sets list in order to avoid overcrowding that list with games that are substantially identical but with a minor variation. Works in connection with the [_versionX_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#versionx) and [_versionArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#versionarray) properties. When the button is clicked, it shows the player a drop-down menu of available versions. For example, in Crow, the players can choose from 180-point scoring or 200-point scoring. When players choose a new version, certain existing properties are overwritten on the game type widget using the properties associated with the version1, version2, or version3, etc. object.

# During Play

### actionsButton
_Actions_

This button alternately opens and closes a small menu with several additional buttons. Only the player clicking the button can see the menu. This area is intended to provide a space-friendly way to allow the addition of game-specific buttons. There are 3 buttons available: `Show Hand`, `Show Bid`, and `Show Arrow`. The use of these buttons is described in the metadata for the game. To add your own button, simply create it, make its parent `actionsBox`, and add an explanation of what the button does in the metadata.

 - `Show Hand` button. When pressed, it activates a small mini-holder that is displayed over the seat of the player pressing the button. The cards in that mini-holder are sorted (although perhaps not exactly in the same way as the player's actual hand). The cards in that mini-holder are clones of the actual cards and they cannot be moved or interacted with in any way. As cards are removed or added to the player's hand, cloned copies are added or removed to the mini-holder. The clones are deleted when the [Recall & Shuffle](#recallButton) button is pressed.
 - `Show Bid` button. Works in connection with the `showPublicBid` property of the [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray) object. When pressed, it reveals the bid widgets for the player that pressed the button.
 - `Show Arrow` button. When clicked, it alternately shows and hides a black and white arrow widget on the left side of the hand. This is used in some Jass games to indicate whether trumps are in ascending or descending order.

### bidButton
_Bid_

This button appears when a player presses one of the white square bid widgets. It is a child of the `chooseValue` widget which holds all of the bid menu buttons. Note that `chooseValue` and its entire system of buttons are actually cloned when a player presses a bid widget so that no players ever actually directly interact with `bidButton`. When pressed, this button erases the clones so that the bid menu system is closed. If public bidding is enabled (`showPublicBid` property of the [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray)), this shows the suit and the value of the bid on the Activity Log and otherwise just notes that the player bid in the Activity Log.

### contractButton
_Contract Type_

This button is used in games when a particular type of contract or scoring option can be set by the players. This was created after the Message button concept and should be used in new games in place of the Message button in many instances. It appears when [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) has "contractType" set to true. When clicked, the button displays a series of buttons below it. Those buttons are configured using a "contractArray" object on the game widget. The object should look like the following example from Color Whist:

```
 "contractArray": {
    "1": [
      "Together 8",
      "#e3f0d6",
      "Yes: 7 (+3)\\a All: 30\\a No: -10 (-3)"
    ],
    "2": [
      "Together 9",
      "#e3f0d6",
      "Yes: 10 (+3)\\a All: 30\\a No: -13 (-3)"
    ],
    "3": [
      "Solo 6",
      "#fcf2c7",
      "Yes: 12,15,18\\a No Dec: -15 (-3)\\a No Opp : 10 (+2)"
    ]
  }
```

The "1", "2", "3", field can be any alphanumeric value. It gets written onto the "contractType" widget as the property "auctionType" that can be used on the game widget to handle whatever is needed for that type of contract or bid. The array within each field first contains the text that will appear on the button (e.g., "Together 8"). The next value is the background color of the button. The last value is text that will appear to the right of the button when the player hovers over it.

When one of the contract buttons is pressed, it sets the text and background color on the "contractType" widget to what was selected. The border on the "contractType" widget changes to reflect the color of the player pressing the button.

### dealButton
_Deal_

This button `MOVE`s cards from `deckHolder` to each seat. For any players that have already pressed the [Sort](#sortButton) button and selected a preference, then the cards will also be sorted for those players. Various aspects of the button are highly customizable on the game type widgets. Options include:

1. Selecting the number of cards to be dealt to each player using the `cardCount` property of the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object.
2. Setting the [trump indicator](#trump) to a pre-defined suit using the [_trumps_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#trumps) property.
3. Dealing to a dummy hand using the `dummyHand` property in the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object.
4. Dealing cards in defined group sizes. When dealing randomly shuffled cards, dealing this way will not matter. This can be helpful in keeping groups of runs or suits together for some games when used in conjunction with customized shuffling. To set the group size, set the "dealCount" property on the game widget to either a scalar number like 5 or an array like [4,5,4]. For the scalar value, cards are dealt in the amount specified to each seat in turn. For the array value, cards will be dealt in groups of each size in turn. For example, each player gets 4 cards, then 5, then 4.
5. Adding other customized behavior with a [_dealRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#dealroutine).

### itemsButton
_Items_

This button alternately opens and closes a small "tray" with several icons. Only the player clicking the button can see the tray. This area is intended to provide a space-friendly way to allow the addition of game-specific icons. There are multiple icons and 2 buttons available. The use of the icons and buttons is described in the metadata for the game. To add your own icon, copy one of the existing holders (recursively) and move it to an available spot on the tray. Ensure the `dropTarget` property on the holder matches the number at the end of the `id` and also matches the `item` property on the widget. Change the widget as needed to make it the appropriate color (which will change when it is dragged out of its holder unless you copy one of the suit icon holders). Also make sure the widget has the `itemMarker` property set to true. These widgets are managed through a cloning system so the original widget remains in place and a clone that changes to the `playerColor` is dragged out by the player. When the pieces are returned to the tray, they are simply deleted.

### messageButton
_Message_

This button is only displayed if [_messageArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#messagearray) is set on the game widget. When pressed, it opens an input box with a drop-down menu. The player can select an item from the menu and have it appear in the activity log. The options that appear in the message log are set on each game widget in the [_messageArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#messagearray) object. Either the full message, or simply a comment that the player has entered a message, appears is the activity log as set by the `showBidHistory` setting under the [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray) object on the game widget.

### passCardsButton
_Pass Cards_

This button is used to when all players pass cards to other players. It is shown when the "passCardsButton" property of [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray) is set to 1. Below the button is a black and white widget "passCountButton". That is used to set the number of cards being passed. The pass direction is indicated by the symbol on the "passIndicator" button, which is optionally displayed by setting the "passIndicator" property of the displayArray to 1. It is a white and black widget above the "passCardsButton." By default, the passIndicator button makes cards pass clockwise. If the game mechanics do not require this to be changed during the game, it can be set by the designer to any of its possible values and not have the button appear. Possible values include: clockwise, counter-clockwise, across, or do not pass. If the "passIndicator" button is displayed, players can click on it to cycle through the options. If the no not pass option is selected, then the "passCardsButton" will not work. The pass across option only works in 4 player games.

Once the number of cards and direction of passing is set, each player should press the "passCardsButton." This opens an input/choose menu for that player. Players click on the cards to be passed and press the green "Pass these cards" button. The cards to be passed will be moved to the table in the holder by the player's seat that is behind the normal holder. The cards will remain there until the last player has chosen cards to pass. Then, all cards are automatically moved to the hand of the appropriate player.

### playerAidButton
_Show/Hide Player Aid_

When made visible by the `playerAidButton` property of the [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray) object, this makes a button visible in the upper-right corner of the room. Clicking the button toggles between showing the available player aids for that game and hiding them. The button only shows/hides the aids for the player clicking the button by using the `onlyVisibleForSeat` property. The player aid must have a name such as `playerAid9` where the number matches the `gameID` number. The player aid must also have the property `"playerAid": true`. This is how the button identifies which player aid to display. If multiple player aids are needed for the same game, they should be similarly named but add an "a", "b", etc. at the end, although the exact name for these additional widgets does not matter. What does matter is that the additional aids must be children of the main one and the additional aids must not have the property `"playerAid": true` and should not have the property `onlyVisibleForSeat` set. There are two types of player aids available.

The first type is a basic widget with child widgets that, when hovered over, display another html widget. While this is somewhat complicated to set up, copying from an existing game makes it easier. For example, in Schaflpf 4P, the "playerAid45" is a basic blue widget just off the right of the screen. The 4 black and white buttons at the right edge of the screen are all children of "playerAid46." You can configure the text and/or colors of those widgets which are each named something like "playerAid45a." Finally, each of the buttons has a child named something like "playerAid45cAsset." The asset can be either an image or an basic widget with html coding. Html is preferred since it can be edited directly in the Card Games room.

The second type is an image. For example, in Doppelkopf, three images with symbols and charts are displayed when the player clicks on the `Show/Hide Player Aid` button. These are just basic widgets with an `image` property displaying helpful information. Because this is a public library game, if you add this type of player aid, the metadata for the room must be updated with attribution information for the aid.

The third type is a scoreboard, but one that functions as an easy way to display static data in a table and not as an interactive scoring mechanism. For example, in Coiffeur Jass, the player aid is a scoreboard with 2 columns. The left column is the name of the contract and the right column is information about what the requirements for that contract are. The player aid itself is a scoreboard and it can be styled using any of the techniques available for scoreboard widgets. For more information about that, see the [Scoreboard tutorial](https://virtualtabletop.io/Tutorials#tutorials) in the VTT public library and the [scoreboard wiki](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widgets#scoreboard).

Using the scoreboard type of player aid requires entering data in two locations. First, the `rounds` property of the scoreboard should be an array of values that will display in the left column. Second, the [_playerAidDetail1_](https://github.com/96LawDawg/Cards-Tricks/wiki/Other-Widgets#playeraiddetail1) widget needs to have a property for the information that will appear in the right column. The name of that property should be something like "score6" and that name needs to be added to the `scoreProperty` property of the player aid scoreboard. The data to be displayed in each row needs to be added to the array in [_playerAidDetail1_](https://github.com/96LawDawg/Cards-Tricks/wiki/Other-Widgets#playeraiddetail1). If you want to add additional columns or use different header names in different scoreboards, use the additional off-screen seat widgets named `playerAidDetail2`, etc. Currently there are 4, but you can add more so long as the `id` of the widget increases by 1 each time and it has the property `"playerAidSeat": true,`. You will also need to change the `seats` property of the scoreboard player aid to reflect the additions. For example, `"seats": ["playerAidDetail1", "playerAidDetail2"]`. For a more complicated example of how to use CSS and hover to hide and reveal parts of a player aid, see `playerAid20` in Königrufen.

### recallButton
_Recall & Shuffle_

This button recalls and shuffles all cards that are part of the game being played. It also cleans up the room to prepare for the next round by taking a number of additional actions:

1. Sets the trick count display (below `Recall & Shuffle` button) to 0.
2. Resets all bid information, the [trump indicator](#trump), the declarer indicator, the variable team widgets, and the turn indicator.
3. Erases the activity log.
4. Sets the `currentRound` property on the main scoreboard to the next value (if appropriate for the game) and also resets the `currentRound` property of the temporary scoreboard to 0.
5. Erases any cloned cards being displayed as a result of pressing the `Show Hand` button.

There is an option to configure how the cards are shuffled in [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) by setting the "shuffleType" property. When set to 1, cards are shuffled normally (randomly). Setting it to a higher number will collect all the cards in the groups they are in: from the hand, various holders on the board, and from any place on the board not in a holder. This is done to keep runs or suits of cards played in tricks together as much as possible. Then the cards are handled based on the shuffle method setting. A value of 2 cuts the cards one time, 3 will make a few (randomized number) large cuts (of random size), and 4 will make several smaller cuts. 

### scoreButton
_Add Card Points_

This button calculates points on captured cards and enters them into the Card Points line of the temporary (small) scoreboard. Debugging this routine can be quite complicated because of the way it is structured. The button works using the following ideas:

1. The [_scoreSystem_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#scoresystem) object on the game widget and the `order` property on each `cardType` are the foundational elements to calculating the score. Although most score systems use 14 values (0 to start and 13 values for the 13 cards in each of the standard suits), the routine first looks at what the longest array in the `scoreSystem` object is and uses that to set up multiple `loopRoutine`s.
2. The button prompts the user to make sure cards are in the right place and, if appropriate, the [trump indicator](#trump) widget is properly set using the [_trumpIndicator_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#trumpindicator) property.
3. Using the values in `scoreSystem`, a `loopRoutine` for each of the 8 seats creates a collection of all cards currently in the `holder`, `backHolder`, and `capturedHolder` related to that seat (unless [_doNotCount_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#donotcount) is set to exclude one of the holders). The cards are sorted into one of 4 possible collections representing `allCards`, `trumpCards`, `noTrumpCards`, and `otherCards`.
4. For each of the 4 possible collections, a `loopRoutine` iterates over every value in the `scoreSystem` for that type of collection/card.
5. Then, for each card in the collection, it is compared to the `scoreSystem` value. If it matches, the `points` variable is increased by the `order` value specified on the `cardType`. In this way, the `points` variable is incremented by the value of one card at a time for every seat.
6. Once the seat's points value has been determined, the routine optionally calls the [_scoreExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#scoreexceptionsroutine) on the game widget for further processing.
7. The score is entered on the Card Points line of the temporary (small) scoreboard for each seat.
8. Finally, the routine determines whether any players are on ad hoc variable teams. The routine examines the `teamGroup` widget for each seat. Variable team scoring is off and the team widgets are hidden by default, but that can be changed by setting the `variableScore` property of [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) to true. For any seats that have matching letters on the variable team indicator widget, the scores are aggregated and then entered on the Card Points line of the temporary (small) scoreboard. If the game has fixed partnerships (North-South and East-West), then the scoreboard widgets handle the team score aggregation automatically.

### scoreSpecialButton
_Score_

This button calculates scores using whatever special formula is in place for the preset. It is an alternative to and replaces the [Add Points Button](#scorebutton) button.

### scoreMultiplier
_Score x 1_

This button is used to indicate when scores should be increased. It is shown when the "scoreMultiplier" property of [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray) is set to 1. Clicking the white part of the button doubles the indicated value for each click. Clicking the red minus or green plus values subtract or add one to the indicated value for each click. The button itself plays no role in scoring. The game widget score routine must use the value in the "multiple" property stored on the widget for any calculations. 

### sortButton
_Sort_

This button does the following:

1. If this is the first time for this pre-set the player has pressed the button, it prompts the player to choose to sort high-to-low from either right-to-left or left-to-right.
2. Sorts the cards in the hand of the player (owned by the player in `hand`) first using the [_sort1_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#sort1) key on the cards and then by the [_sort2_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#sort2) key.
3. Calls the [_sortPreExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#sortpreexceptionsroutine) before sorting and the [_sortExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#sortexceptionsroutine) after sorting.
4. Lowers all cards raised as staged for play using the `clickPlay` setting of [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray).

### suitDice

This is a VTT dice widget that is hidden by default. When displayed using the `suitDice` property of [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray), it appears in the top-right portion of the room. The dice is adaptive and can handle any number of faces (although anything more than 2 and less than 6 will display as a 4-sided dice; don't worry, they all have an equal chance of actually showing up). The images or text on the dice are set using the [_deckDiceFaces_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#deckdicefaces) property on each deck.

### takeButton
_Take_

This button does the following:

1. Moves all cards from the play area (either the common center holder or the holders by each seat, depending on the `centerShow` property of [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray)) to the `backHolder` for each seat. If the visible mini-holder for captured cards is enabled by `capturedHolder` of [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray), then it moves the designated cards to the captured holder. Depending on the setting, some cards may be displayed in the captured holder and some may be face down in the back holder.
2. Increases the trick count value by one in the `tricksCount` widget below the [_Recall & Shuffle_](#recallButton) button and in the tricks scoreboard (if enabled by `showTricks` in [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray)).
3. Sets the turn to the player that pressed the button to lead the next trick.
4. Allows for a call to [_takeRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#takeroutine) to take any special actions based on the game widget.

### takeSpecialButton
_Take (special)_

This button calculates moves cards and calculates tricks using whatever special formula is in place for the preset. It is an alternative to and replaces the [Take](#takebutton) button.

### teamButton1 [or 2 or 3]
_Declarers(s) [or Opponent(s) or Separate]_

This button adds or removes the player clicking it to the designated team. It appears when "variableScore" of [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) is set to a value other than 1. Pressing the button removes the player from any other list and adds them to the list controlled by the button. For button 1 (declarer), the most recent person to press the button becomes the Declarer. That is indicated on the Declarer widget, if visible, and on the list by adding dashes before and after the player's name.

This series of buttons has visually replaced the small square buttons with letters that was used to indicate variable partnerships. Those buttons still exist, but are hidden, as the they are used in scoring many variable partnership games. The teamButton 1/2/3 is simply an improved way to display which players are on which teams.

Whenever the recall and shuffle button is pressed, all players are added to the Opponent(s) list. In most games with variable partnerships, there will only be two teams and players should divide themselves between the Declarer(s) list and the Opponent(s) list. However, as an option for some games (such as 3-player Slovenian Tarok), a teamButton3 (Separate) is available when each player is scoring individually. In that case, usually one player should still be in the Declarer list, but other players should move from the Opponent list to the Separate list.

### transferScoreButton
_Transfer Score_

When displayed using the `transferScoreButton` property of [_displayArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#displayarray), this button does the following:

1. Optionally calls [_transferExceptionsRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#transferexceptionsroutine). If [_transferButtonReturn_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#transferbuttonreturn) is false, then the exceptions routine will run first and then the regular button routine described in paragraph 2 below will run. If true, then only the exception routine on the game widget will run and the regular button routine described in paragraph 2 will not run.
2. Calculates the difference between the displayed total on the temporary (small) scoreboard and the Card Points line. Enters that calculated value for each player onto the main scoreboard into `currentRound`.

### trump
_not marked by default_

This button cycles through the various trump options which are set on the widget using the [_deckSuitsImage_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitsimage), [_deckSuitsText_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitstext), and [_deckSuitsColor_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitscolor) properties of the active deck.

### turnButton
_Turn_

This button moves the turn (glowing seat) indicator to the next seat. By default the turn moves clockwise, but this can be changed using the `turnDirection` setting of [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray). Optionally, this also calls [_turnRoutine_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#turnroutine) on the game widget to implement any special events for that game. Most pre-sets include automation to move the turn indicator after certain game events, but that automation sometimes fails and this button will manually advance the turn indicator.