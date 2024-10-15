Various widgets (blue and white, maintained off-screen) are used to configure pre-set details for specific games. In theory, an unlimited number of pre-sets may be placed into the room. This entry describes each property (as listed in the order displayed using the VTT JSON Editor) that can be adjusted on a game type widget. The [_Default Properties_](#Default-Properties) are required on all games. [_Custom Properties_](#Custom-Properties) (except for [_gameID_](#gameID)) and [_Custom Routines_](#Custom-Routines) are optional and only need to be added to modify default behavior. Some of these modifications only appear on a few game widgets and some appear with different variations on many games. And a few of the custom routines are not currently used but exist for possible future expansion.

The properties are easy to configure and do not require much knowledge of VTT automation. Setting the properties will allow you to create the basic framework for a game that is loaded the same way every time a player selects that option from the pre-sets menu. If you want to add or modify existing automation, you will need to use one or more of the custom routines and the [VTT functions used in routines](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions).

There are a few unimportant properties on some game pre-sets that are used only in that game. Those are not discussed in this wiki.

# Default Properties

### css
**Mandatory**. This just gives the widgets their color and text size so they are visible in the editor.

### text
**Mandatory**. This is the text that is displayed on the widget itself, but more importantly, this is how the name of the game will appear to the players in the drop-down menu when the [Game](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button is pressed.

# Custom Properties

### capturedArray
**Optional**. For games that require certain cards to be displayed face-up after they are taken in tricks, this object can be used to automatically move those cards to the small display at each seat showing captured cards. This happens as soon as the [Take](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takebutton) button is pressed. Works in connection with the `capturedHolder` property of the [_settingsArray_](#settingsArray) object. The object consists of 3 arrays. The first array should either be blank or have a single entry `"all"`. If set to `"all"`, the second and third arrays are ignored. If the first array is not `"all"`, then the cards and suits specified in the second and third arrays will be moved to the captured cards display. The second array is used to list individual cards by their `cardType`. For example, "C 01" is the ace of clubs and "H 3Q" is the queen of hearts. Finally, entire suits can be specified in the third array using the values in the table below. The second and third arrays can be used at the same time and all cards meeting either condition would be displayed.

| Value  | Default | Crow           | German | Spanish | Swiss   | Tarot    |
| -----  | ------- | ----           | ------ | ------- | -----   | -----    |
| 1      |clubs    | red/hearts     | acorns | clubs   | acorns  | clubs    |
| 2      |diamonds | orange/circles | bells  | coins   | bells   | diamonds |
| 3      |spades   | green/squares  | leaves | cups    | roses   | spades   |
| 4      |hearts   | yellow/hexagons| hearts | swords  | shields | hearts   |
| 5      |         | black/triangles|        |         |         | trumps   |

### chooseValue
**Optional**. Works with the [Bid](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#bidbutton) button. For example, in Cross Purposes, this is used to create a different bid menu.

### contractArray
**Optional**. Works with the [contractButton](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#contractbutton). The object should look like the following example from Color Whist:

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

### customFaceCount
**Optional**. For games that use the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump) widget, this sets the limit on the number of `faces` (but they are not actually faces in the way that VTT implements faces). Each face is created using the [_deckSuitsColor_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitscolor), [_deckSuitsImage_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitsimage), and [_deckSuitsText_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#decksuitstext) properties of the active deck. The number in the `customFaceCount` property is the upper boundary on the items used in those array properties. For example, the default value is 6. That corresponds to the following that will be displayed on the trump widget each time it is clicked:

| Value  | Displayed  |
| -----  | -------------- |
| 0 |blank|
| 1 |club symbol|
| 2 |diamond symbol|
| 3 |spade symbol|
| 4 |heart symbol|
| 5 |"No Trump"|

Note that this only affects what is displayed on the trump widget when clicked. Through the bidding system widgets, players could display information that is not available just by clicking on it.

### dealCount
**Optional**. Should be set to a scalar value or an array. This works in connection with the [Deal](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#dealbutton) button. When set to a scalar value, cards are dealt in the amount specified to each seat in turn. For example, 5. When set to an array value, cards will be dealt in groups of each size in turn. For example, each player gets 4 cards, then 5, then 4.

### dealLimit
**Optional**. Should be set to a whole number or null. This works in connection with the [Deal](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#dealbutton) button. When set to a number, pressing the deal button will not deal any more cards to players that already have the number of cards set in the value. Other players will be dealt cards up to that number. For example, in Truco 3 cards are dealt to players that do not already have 3 cards.

### displayArray
**Optional**. This is one of three objects consisting of a series of arrays used to set up the room. The arrays in this object do not appear on the [Decks & Players](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button or the [Visuals & Other](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settings) button shown as Options in the bottom-right corner of the screen. The values in the `displayArray` are custom settings created for specific buttons and other widgets often for a single game. The 0 index of the array is the actual name of the widget in the room that is to be turned on or off. The next value in the array is etiher 0 or 1. A 0 means the widget is not displayed by default and a 1 means that it is displayed. The following values are processed by the "Default" widget. New game type widgets only need to include a `displayArray` property when changing a value from the default. It is also possible to add new values; see the end of this entry for an explanation.

* 99BidLabel - _Default: not displayed_. When activated, causes a couple of text areas to appear above the hand. Includes a separate area corresponding to each seat. Only used in the 99 game as a way of reminding players what they bid. The value of the labels are only visible to one seat.
* agonyAuntBack - _Default: not displayed_. When activated, causes the 3x3 grid and buttons used in Agony Aunt to appear in the upper-left of the screen.
* bidWinner - _Default: displayed_. When activated, causes a the Declarer identification button to appear in the lower-left of the screen. The button will set itself to the first person to play a card in a round (which is often, but not always correct). Clicking on it will rotate through the player names.
* burnButton - _Default: not displayed_. When activated, causes a button to appear across from the Take button. Only used in the Auctions game as a way of removing bid cards in the case of a tie bid.
* doppelLabel - _Default: not displayed_. When activated, causes a text widget to appear below and to the right of the [Recall & Shuffle](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#recallbutton) button. Only used in the Doppelkopf game as a way to remind players of when certain announcements must be made.
* mightyWidgets - _Default: not displayed_. When activated, causes two other indicator widgets to appear in the lower-left of the screen. Only used in the Mighty game as a way to indicate which card suit is the Mighty and which is the Ripper. This group of widgets can be dragged around the room by the players.
* passCardsButton - _Default: not displayed_. When activated, causes a blue button and a white button to appear to the right of the hand. Used in the Hearts and Papayou games. The white button (passCountButton) is used to select the number of cards to be passed. The blue button, when activated by each player individually, allows the player to choose the number of cards to pass. Once all players have selected cards, a changeRoutine on the button moves cards to new players based on the direction indicated in the passIndicator button.
* passIndicator - _Default: not displayed_. When activated, causes a white button to appear to the right of the hand. Used in the Hearts and Papayou games as a way of indicating which direction cards will be passed. Is used by the passCardsButton
* playerAidButton - _Default: not displayed_. When activated, causes the [_playerAidButton_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#playeraidbutton) button to appear in the upper-right corner of the screen. The button allows players to individually toggle on and off player aids for that game.
* rankIndicator - _Default: not displayed_. When activated, causes a text area to appear above the hand. Only used in Cross Purposes to identify the current rank order of cards.
* reverseSortButton - _Default: not displayed_. When activated, causes a button to appear below the [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton) button. This is only used in a few games when some contracts call for the rank order of cards to be inverted. For example, 2 is high and Ace is low.
* score+10 - _Default: displayed_. Causes a series of red and green buttons to appear in the top-left of the screen. These are used for interacting with the scoreboards by easily adding or subtracting values in increments of 1, 5, 10, 50, 100.
* showHideBidsB - _Default: not displayed_. When activated, causes a button to appear to the right of the hand. Only used in the Hold My Beer game as a way to show and hide bids.
* scoreButton - _Default: displayed_. When activated, displays several widgets below the temporary scoreboard, including the [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button and the declarer identification widget.
* scoreMultiplier - _Default: not displayed_. When activated, causes a red, green, and white button to appear to the right of the card deck. Clicking the white part of the button doubles the indicated value for each click. Clicking the red minus or green plus values subtract or add one to the indicated value for each click. The button itself plays no role in scoring. The game widget score routine must use the value in the "multiple" property stored on the widget for any calculations.
* tarokBonusTable - _Default: not displayed_. When activated, causes a graphic to appear below the card deck. Only used in Slovenian Tarok (3P) as a permanent player aid that is not linked to the playerAid system.
* soloSortButton - _Default: not displayed_. When activated, causes a button to appear below the [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton) button. This is only used in the Doppelkopf game as way to sort cards appropriately when the contract is a solo variation.
* suitDice - _Default: not displayed_. When activated, causes a dice to appear in the upper-right of the screen. This widget, [_suitDice_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#suitdice), can be clicked to randomly choose a suit. Clicking the dice will set the trump on the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump) widget in the lower-left of the screen. The images or text on the dice are set using the [_deckDiceFaces_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#deckdicefaces) property of each deck.
* talonButton - _Default: not displayed_. When activated, causes a button to appear to the right of the card deck. Only used in Slovenian Tarok (3P) as a way to deal cards from the talon onto the board.
* teamsandContracts - _Default: not displayed_. When activated, causes an invisible holder to appear at the top of the screen to the left of the card deck. The holder contains Contract Type and Team Buttons.
* trackTrickBack - _Default: not displayed_. When activated, causes the 3x3 grid used in Tracktrick to appear in the lower-right of the screen. Nine cards and a couple of buttons are also linked to the grid and used only in that game.
* transferScoreButton - _Default: displayed_. When activated, causes the [_transferScoreButton_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#transferscorebutton) button to appear in the bottom-left of the screen. This is used to transfer scores from the temporary (small) scoreboard to the main (large) scoreboard. This does not display unless the [_scoreButton_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) is also displayed.
* trump - _Default: displayed_. Causes a widget to appear in the lower-left of the screen. The widget can be clicked to cycle through various options, including the suits. Used to indicate the trump suit in the game. The [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump) widget can be dragged around the screen by players. In games that use the [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button to calculate card points, the setting on this widget determines which cards are added to the various collections (trump and non-trump) used in calculating points.

As you can see from the information provided it, it is possible to create widgets that serve only a single game or a limited subset of games. To implement this, simply add the widget to the room then add the name of the widget and the value 0 to the `displayArray` in the "Default" widget. Finally, add the same (except change the value to 1) for the new game's widget. If more than one widget is needed, generally you only need to list one of them in the array and make the other widgets children of the listed one, but that may not work in all circumstances.  Finally, if the added widget is a holder, remember that even though the scale of the widget is 0 when it is not displayed, objects matching the `dropTarget` of the holder can still be dropped into the invisible widget. You will need to manage that through some other mechanism. Holders currently in the room are turned "off" and "on" by setting the `dropLimit` to 0 or null.

### doNotCount
**Optional**. This works in connection with the [Add Score Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button. Possible values are `holder`, `backHolder`, `capturedHolder`. You can only exclude one holder. If this property is on the widget, the cards in the specified holder will not be included when adding the total card points.

### gameID
**Mandatory**. Must be set to true. This is used by the [Game](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button to select widgets to be listed in the drop-down menu.

### hintText
**Optional**. This is text that is displayed when the player hovers over the name of the game to the right of the [Game](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button. Must be in the format `"\"Text\\a\\a More text.\""` Use `\\a` to create a new line and `\\a\\a` to create a new line with a blank space.

### hideCardsByType
**Optional**. This is an array that specifies one or more cards by `cardType` to be removed from play.  The `hideCards` property of [_settingsDecksArray_](#settingsDecksArray) removes all cards with the specified value (two, threes, etc.). By including the `hideCardsByType` property on the game type widget, specific individual cards can be removed. For example if a game needs both red twos removed, then set the value of this array to `["D 02", "H 02"]`.

### messageArray
**Optional**. These are the options the player will see in the drop-down menu when clicking the [Message](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#messagebutton) button. This is typically used for players to indicate contracts, announcements, and other bid-related activities that will be displayed in the activity log. The [Message](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#messagebutton) button will appear on screen automatically if this property is not null and the button will not be displayed if the property is null. Each entry in the object should contain a "value" entry that is displayed on the activity log and a "text" entry that is displayed on the screen when the player presses the button.

### playerAidHeader1
**Optional**. Works in connection with the [Show/Hide Player Aid](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#playeraidbutton) button. The player aids in some games are scoreboard widgets (not for keeping score but simply to display information in a table). The value in this property is what will be displayed in the header row of the second column of the widget. You can have multiple scoreboard type player aids. There are currently 4 temporary off-screen seats that have player aid information. If you need additional ones, add a new property like `playerAidHeader5`and a new seat named `playerAidDetail5`.

### roundsTemp
**Optional**. This is an array of values that are displayed as the rounds on the temporary scoreboard. By default, the only entry is Card Points.

### settingsArray
**Optional**. This is another of the three objects consisting of a series of arrays used to set up the room. The arrays in this object correspond directly to the options in the [Visuals & Other](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settings) button in the bottom-right corner of the screen. The 0 index of the array is the name of the property on the [Visuals & Other](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settings) button. The next value in the array is either true or false. New game type widgets only need to include a `settingsyArray` property when changing a value from the default.

* capturedHolder - _Default: false_. When true, displays a mini-holder on top of the main holder by the seat. The holder can be used to display captured cards. Using the [_capturedArray_](#capturedArray) property, designated cards can be automatically moved to the holder. Or cards can be manually placed there. The cards are spread out and re-sized so as to maximize their visibility. When false, the holder is not displayed.
* centerFace - _Default: true_. When true, cards dropped in the main center holder are displayed face up.  When false, they are displayed face down.
* centerShow - _Default: false_. When true, the main center holder is displayed. Tricks from cards are moved to the holder by each seat. When false, the main center holder is not displayed. This is simply an alternate way of showing which cards have been played by stacking them in a horizontal row (like cards are displayed in the `hand`). For example, this is used in Counterpoint and 99.
* centerSpread - _Default: true_. When true, the main center holder cards are fanned out. As increasing numbers of cards are added to the holder, the spacing gets more narrow so that all cards fit within the holder. The holder can hold any number of cards, but if the number is larger than about 12, it becomes difficult to view the card corner indices. When false, the main center holder stacks the cards.
* clickPlay - _Default: true_. When true, during their turn players can click the cards in their hand to play them directly to the appropriate holder (the main center holder if enabled, and if not, then the holder by the player's seat). If it is not the player's turn, then clicking the card will raise it up a few pixels and stage it for autoplay as soon as it becomes the player's turn. Clicking the card again while it is raised will lower it. Clicking another card will raise it and lower the one that was previously raised. When false, click to play is disabled for all players.
* showBidHistory - _Default: true_. When true, a log in the lower-right of the screen shows a history of bids and other messages. The log briefly flashes red to show a new entry has been made. Entries start with a short note about what activity the player just made then identify the player. Messages are listed from newest to oldest, top to bottom. When false, the log is hidden.
* showBidSuit - _Default: true_. When true, a white square widget near the right edge of each seat is displayed. Clicking this will bring up a menu that only that player can see. The menu allows the player to pass, enter numbers, and/or enter suits. If a suit (or no trump, or all trump) is selected from the right side of the menu, that will be immediately reflected on the bid suit widget. The bid will only be entered in the log if the player presses the `Bid` button. When false, the bid suit button is hidden.
* showBidValue - _Default: true_. When true, a white square widget near the left edge of each seat is displayed. Clicking this will bring up a menu that only that player can see. The menu allows the player to pass, enter numbers, and/or enter suits. If a number button is pressed, each number will appear in sequence on this widget. The widget can display any value, but numbers larger than 3 digits will not fit on the button. The bid will only be entered in the log if the player presses the `Bid` button. When false, the bid value button is hidden.
* showDiscard - _Default: false_. When true, a holder just above the bid history log will be available. This can be used during play as a discard area. When false, the holder is not displayed. Before play, it is used in connection with the _showDelete_ property of [_settingsDecksArray_](#settingsDecksArray) to remove cards not needed for that game.
* showPublicBid - _Default: true_. When true, bids entered using the menu available with the bid suit or bid value buttons are displayed showing what the player bid along side the player name. When false, the entry will only state that the player bid, but not the value or suit of the bid. Also, the bid widgets near the seats are only visible to the player in that seat. If needed as part of the game mechanics, the bids can be revealed individually by each player clicking on the [Actions](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#actionsbutton) button and then on the `Show Bid` button in the pop-up menu. 
* showScore - _Default: true_. When true, the main (large) scoreboard on the left side of the screen is displayed. When false, the scoreboard (along with the red and green +/- buttons) is hidden.
* showTricks - _Default: true_. When true, a scoreboard widget in the center-right of the screen is displayed showing the number of tricks taken by each player. The scoreboard is automatically increased by 1 for the player pressing the [Take](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takebutton) button. When false, the scoreboard is hidden, but the total number of tricks (the total number of times the [Take](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takebutton) button has been pressed during the current round) is always displayed just below the [Recall & Shuffle](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#recallbutton) button.
* turnDirection - _Default: true_. When true, the [Turn](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#turnbutton) button (and the automatic turn feature activated upon various events) moves clockwise. When false, the turn moves counterclockwise.

### settingsDecksArray
**Optional**. This is the third of the three objects consisting of a series of arrays used to set up the room. The arrays in this object correspond directly to the options in the [Decks & Players](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button in the bottom-right corner of the screen. The 0 index of the array is the name of the property on the [Decks & Players](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button. The next value in the array is either a number, true, or false. New game type widgets only need to include a `settingsDecksArray` property when changing a value from the default.

* cardCount - _Default: 13_. Sets the number of cards dealt to each player (and the dummy hand, if used) when the [Deal](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#dealbutton) button is pressed.
* contractType - _Default: false_. Displays or hides the [Contract Type](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#contractbutton) button.
* deckType - _Default: 0_. Works in connection with the [_deckOptions_](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#deckoptions) widget (hidden off screen on the right), and specifically the `decksArray` object. The following values are available: 0 = standard 52 card deck; 1 = two standard 52 card decks; 2 = tarot card deck; 3 = crow (similar to Rook) deck; 4 = Spanish card deck; 5 = German card deck. Setting the property to one of those values will move those cards from an off-screen holder to the main `deckHolder` in the upper-right of the screen. Changing this also triggers code that sets the bid system widgets so that the available suits for bidding match the deck suits. See [Important Deck Properties](https://github.com/96LawDawg/Cards-Tricks/wiki/Cards-and-Decks#important-deck-properties).
* dummyHand - _Default: 0_. When 0, no dummy hand is displayed. When 1, a dummy hand is used and the cards are face up. When 2, a dummy hand is used and the cards are face down. The dummy hand is always positioned at `seat1`, which is the seat in the bottom center of the screen closest to the hand. The dummy hand is a miniature holder with the cards spread out for maximum visibility. Any player can drag a card out of the dummy hand and play it to the appropriate holder. The dummy hand is included in the deal when the [Deal](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#dealbutton) button is pressed.
* hideCards - _Default: 0_. When 0, all the cards available based on the selected `deckType` are part of the deck. Other possible values, each of which is associated with the removal of certain cards, are listed in the following table. Cards are removed based on the `order` property on each `cardType`. Selecting one of the non-0 values for this option removes all cards with the value, irrespective of suit. Also see the [_hideCardsByType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#hidecardsbytype) property.

     | Value  | Removed Cards  |
     | -----  | -------------- |
     | 1 |2|
     | 2 |2, 3|
     | 3 |2, 3, 4|
     | 4 |2 ,3, 4, 5|
     | 5 |2, 3, 4, 6|
     | 6 |2, 3, 4, 5, 6|
     | 7 |2, 3, 4, 5, 6, 7|
     | 8 |2, 3, 4, 5, 6, 7, 8|
     | 9 |8, 9, 10|

* jokerCount - _Default: 0_. When 0, no jokers are used. When set to 1, the black joker 1 is added to the cards used during play. When set to 2, the red joker 2 is added. When set to 3, another black joker 1 is added. When set to 4, another red joker 2 is added.
* seatCount - _Default: 4_. Sets the number of seats to display in the room. Seats are numbered sequentially from 1 to 8 clockwise starting with the bottom center seat. The specific seats that are selected for each `seatCount` are predetermined and cannot be changed. A 4-player game uses seats 1, 3, 5, and 7. Changing the seat count forces all players out of existing seats and they must choose a seat again. Also, changing between versions or pre-sets that use anything other than 4 seats will also force all players out of existing seats.
* showDelete - _Default: false_. When true, shows a red delete button next to the discard holder and forces the `showDiscard` property of [_settingsArray_](#settingsArray) to be true. This can be used by players to permanently remove a card from the deck. When false, the button is not displayed. As an example of how this would be used, assume there is a game that needs just the two of hearts to be removed. So to remove just the two of hearts, deal the cards to the players. The player with the two of hearts drags it to the discard holder and presses the delete button. That card is physically deleted from the game room. The card can only be returned to the room using a VTT edit mode or by reloading the game from its default saved state. This is intended for situations when there players are using the room and there is no pre-set available. When using a pre-set, setting `hideCards` or the [_hideCardsByType_](#hidecardsbytype) property is the peferred method to remove cards from play.
* teamScore - _Default: false_. When true, players are assigned partnerships (North-South, East-West) that are displayed on the scoreboard and used when calculating scores. When false, each player's score is separately displayed (and separately calculated unless `variableScore` is true).
* tempScore - _Default: false_. When true, shows a small scoreboard in the lower-left. This is used to automatically count card points and manually enter bonuses, announcements, declarations or other things related to scoring. Depending on the game, some of this may be automated. But the main point of this scoreboard is to have a place to display the point value of cards captured in tricks for point-trick games. The entries that are available for display on this scoreboard are set using [_roundsTemp_](#roundsTemp). When false, the temporary scoreboard is not displayed. While usually this is a temporary scoreboard because the values are erased after each round, that can be changed using [_tempScoreReset_](#tempScoreReset)
* variableScore - _Default: 1_. When 1, variable partnership scoring is off and scoring is either individual or fixed partnership based (if teamScore is true). When 2, the Declarer(s) and Opponent(s) buttons are displayed for players to use to select the partnership for that round. When 3, the Declarer(s), Opponent(s), and Separate buttons are displayed. Used in connection with the [Team Buttons](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#teambutton1-or-2-or-3). Team button 1 is declarer, 2 is opponents, and 3 is separate. In prior versions of the game, this was a true/false value that displayed small black, red, and white squares near each seat. Those widgets still exist but are always hidden because they are now set using the Team Buttons. The hidden widgets are used during games with variable partnerships to indicate who the partners are. This could be 1 vs 3, or 2 vs 2, or whatever combination fits the game. It does not matter which letters are which so long as each group of partners match. When the [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button is pressed, scores are calculated based on the letter groupings.

### showTempScoreTotals
**Optional**. When set to false, hides the totals row on the temporary scoreboard.

### scoreSystem
**Optional**. This object and its arrays play a vital role in automatically counting captured points in point-trick games. This works in conjunction with the [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button. There is no default `scoreSystem.` It must be added for each game that needs it. The object consists of 4 arrays, usually of 14 values each, but that number is flexible depending on the deck and the scoring system. The first (0 index) value in each array is always 0 and is unused in the calculations but must not be left blank. The remaining values are the points for cards in order of A,2,3,4,5,6,7,8,9,10,J,Q,K. The point values must also be correctly added as the `order` value in the `cardType`.

The first array is for situations when all cards are worth the same points no matter if there are trumps or not (for example, Hearts). The second and third arrays are used when point values differ for trumps and non-trumps. The second array is for the point value of trump cards. The third array is for the point value of non-trump cards. The fourth array is for when trumps exist, but the contract is a "no trump" contract (as in some Jass games).

The same basic set-up is used for non-standard decks. For example, look at Crow (using different suits and card values) or Pitch (adding jokers). The game scoring system for a tarot deck when cards are counted in groups of 3 (Austrian games) is an object of 1 array of 6 values. The first value is always 0 as an index. Then cards are listed in point order of 0.333, 1.333, 2.333, 3.333, 4.333. The cards in the deck that are worth each value are reflected in the `order` value in the `cardType`. For example, look at the "Königrufen" game widget. This same set-up would also work for French tarot games by changing the values to 0.5, 1.5, etc. and for Hungarian and Slovenian games by changing the values to whole numbers, but currently there are no pre-set games of those types in the room.

Here is an example with an explanation from the Jass games:

```
 "scoreSystem": [
    [],     The "allCards" array is not used but it must be included as a blank array
    [       This is the array for "trumpCards"
      0,    The first entry is not used, but must be included. Could be 0 or "null"
      11,   Ace = 11
      0,    Two through Five are not present in Jass, but must be included as 0 or "null"
      0,
      0,
      0,
      0,    Six = 0
      0,    Seven = 0
      0,    Eight = 0
      14,   Nine = 14
      10,   Ten = 10
      20,   Jack = 20
      3,    Queen = 3
      4     King = 4
    ],
    [       This is the array for "otherCards"
      0,    The first entry is not used, but must be included. Could be 0 or "null"
      11,   Ace = 11
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      10,  Ten = 10
      2,   Jack = 2
      3,   Queen = 3
      4    King = 4
    ],
    [      This is the array for "noTrumpCards" when there are no trumps
      0,   The first entry is not used, but must be included. Could be 0 or "null"
      11,  Ace = 11
      0,
      0,
      0,
      0,
      0,
      0,
      8,   Eight = 8
      0,   Nine = 0
      10,  Ten = 10
      2,   Jack = 2
      3,   Queen = 3
      4    King = 4
    ]
  ]
```

### sort1
**Optional**. Used as the primary sort key when the [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton) button is pressed. This value should correspond to the appropriate property on the deck being used. Although this is optional, it must be included for the `Sort` button to work. The game widgets do not automatically use the sort keys from "Default".

### sort2
**Optional**. Used as the secondary sort key when the [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton) button is pressed. This value should correspond to the appropriate property on the deck being used. Although this is optional, it must be included for the `Sort` button to work. The game widgets do not automatically use the sort keys from "Default".

### tempScoreReset
**Optional**. When set to false, prevents resetting of the temporary scoreboard between rounds (after pressing the [Recall & Shuffle](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton) button). In most cases, this scoreboard should be reset. But for example in Spades, this scoreboard is used to record bags and that information needs to remain available throughout the entire game.

### trumpFaces
**Optional**. Used as the available faces on the `trump` widget in the lower-left of the screen. By default, the faces are "", clubs, diamonds, hearts, spades, and No Trump. The faces of the widget can be changed as needed for each game type. Changing this will not change the options available to players using the bid buttons but may interfere with certain automatic scorekeeping routines.

### transferButtonReturn
**Optional**. Used only in connection with [_transferExceptionsRoutine_](#transferExceptionsRoutine). If true, after the [_Transfer Score_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#transferscorebutton) button is pressed, only the routine on the game widget will be used. The normal routine on the button will not run. If false, the routine on the game widget will activate first, then the normal routine on the button will run. 

### trumps
**Optional**. Used to automatically set the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump) widget to a certain suit when a game always has a set trump suit. Possible values are the same as in the table in [_capturedArray_](#capturedarray). These values correspond to the `customFace` of the `trump` widget as well as the `suit` property in the `cardType`. For example, in the game Hearts, this property is set to 4 to assist with automatic scoring.

### trumpIndicator
**Optional**. When true, this is used to display a pop-up warning to players when the [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button has been pressed but the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump) widget is "".

### versionX
**Optional**. (When different versions of a pre-set are available, replace X with a number indicating the version). This is an object containing each property (or routine) name that should be replaced when changing versions along with the expected values of that property for that version. Activated by pressing the [Version](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#versionbutton) button. Works in connection with [_versionArray_](#versionarray). Every versionX (version1, version2, version3, etc.) should each set the same properties (or routines), but of course, the values in those properties/routines may be different or even `null`. Only properties or routines that need to be different between versions need to be included in the object and default values from the Default pre-set will be used unless overridden.

### versionArray
**Optional**. When different versions of a pre-set are available, this creates the drop-down menu that players see. The first entry must have a value of "0" and the following entries should have values of whole numbers. See Crow for an example. Activated by pressing the [Version](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#versionbutton) button. Works in connection with [_versionX_](#versionX).

# Custom Routines

These routines activate when `CALL`ed by another routine in the room. The routines are the key to automating many features of the room. However, a pre-set can be designed simply by modifying properties and not adding custom routines. Doing that is much simpler and requires less understanding of VTT coding, but limits that amount of automation available. When debugging the room, you will get an error notification if the main routine calls one of these routines and it does not exist. That is not a problem; that is just how VTT indicates there was no routine being called.

### capturedEnterRoutine
**Optional**. _Called by: N/A (when card enters `captureHolder1`, `captureHolder2`, etc.)_. This routine is called when a card enters the capturedHolder for each seat. For example, in Auctions, this moves the 2x card to the far right.

### capturedLeaveRoutine
**Optional**. _Called by: N/A (when card leaves `captureHolder1`, `captureHolder2`, etc.)_. This routine is called when a card leaves the capturedHolder for each seat. No games currently use this. It is available as a possible expansion option.

### centerEnterRoutine
**Optional**. _Called by: N/A (when card enters `centerHolder`)_. This routine is called when a card is played into the common center holder. For example, in State, this calculates the total points currently played into the holder.

### centerLeaveRoutine
**Optional**. _Called by: N/A (when card leaves `centerHolder`)_. This routine is called when a card leaves the common center holder. For example, in State, this calculates the total points currently played into the holder. However, since this is identical to what happens in State when a card enters, this does not duplicate the code and just simply calls the other routine.

### bidRoutine
**Optional**. _Called by: [Bid](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#bidbutton)_. This routine is called when a player presses the green `Bid` button on the bid widget menu. For example, in Spades, this calculates the combined team bid and enters it on the trick taking scoreboard.

### dealRoutine
**Optional**. _Called by: [Deal](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#dealbutton)_. This routine is called at the end of the dealing process. For example, in State, this does the entire deal over again so that players get the starting cards they are supposed to have instead of random cards.

### playEnterRoutine
**Optional**. _Called by: N/A (when card enters `holder1`, `holder2`, etc.)_. This routine is called when a card is played into the holder near a player's seat. For example, in Auctions, this sets a property on the pre-set widget when the ally card is played.

### playLeaveRoutine
**Optional**. _Called by: N/A (when card leaves `holder1`, `holder2`, etc.)_. This routine is called when a card leaves the holder near a player's seat. No games currently use this. It is available as a possible expansion option.

### playerSitRoutine
**Optional**. _Called by: clicking a seat widget_. This routine is called when a player is sitting down at a seat. For example, in Agony Aunt, this routine adds color and other properties to the tokens added near the seats. 

### playerLeaveRoutine
**Optional**. _Called by: clicking a seat widget_. This routine is called when a player gets up from a seat. No games currently use this. It is available as a possible expansion option. 

### preSetExceptionsRoutine
**Optional**. _Called by: [Game](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) (when a player chooses a game pre-set)_. This is a quirky ad-hoc routine used to set a few things that it is not possible to do using other properties. For example, in both Coiffeur Jass games, this is used to modify the scoreboard displays. If you create a new game widget that uses this, be sure to counter-act the effect to restore things to normal in the "Default" widget under the `preSetExceptionsRoutine` located there.

### postSetExceptionsRoutine
**Optional**. _Called by: [Game](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) (when a player chooses a game pre-set)_. This is a quirky ad-hoc routine used to set a few things that it is not possible to do using other properties. This is substantially the same as the [preSetExceptionsRoutine](#preSetExceptionsRountine) except that it is called as the very last step in the setup. For example, in Agony Aunt, this is used to move the tokens to the holders by the seats. Currently, these settings do not have to be counteracted on the default widget like with `preSetExceptionsRoutine`.

### recallRoutine
**Optional**. _Called by: [Recall & Shuffle](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#recallbutton)_. No games currently use this. It is available as a possible expansion option.

### resetRoutine
**Optional**. _Called by: [Reset Scores](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#resetscoresbutton)_. This routine is called as part of the overall resetting of the scores. For example, this is used in Coiffeur Jass to reset the specialized scoreboard used in that game.

### scoreExceptionsRoutine
**Optional**. _Called by: [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton)_. This routine is called after the points are calculated using the normal button routine. To manipulate the value that will ultimately be placed in each player's Card Points entry on the temporary scoreboard, start with the variable `${points}`. Then perform whatever calculations are necessary and store the final value in the variable `${result}`. The variable `${value}` is available in this routine and it is equal to the `index` of the seat of the player being calculated in that `FOREACH` loop. THen `${result}` gets passed back to the main routine to be entered into the players' Card Points line. For example, in Hearts, this routine is used to add the 13 points for value of the queen of spades to the player that captured that card.

### scoreSpecialRoutine
**Optional**. _Called by: [Score](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorespecialbutton)_. This routine is called by a special purpose button that replaces the [_Add Card Points_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button in some games. It is used when card points do not matter. For example, in Israeli Whist, only tricks matter and this alternate button and routine is used.

### sortExceptionsRoutine
**Optional**. _Called by: [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton)_. This routine is called **after** the normal sort (using the [_sort1_](#sort1) and [_sort2_](#sort2) properties) has been run. For example, this is used in the Jass games to sort the cards in the trump suit in a different way than the cards in the non-trump suits.

### sortPreExceptionsRoutine
**Optional**. _Called by: [Sort](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#sortbutton)_. This routine is called **before** the normal sort has been run. For example, this is used in the Mighty to specify how the Might and Ripper cards should be sorted as that depends on what suit is set as trumps.

### takeRoutine
**Optional**. _Called by: [Take](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takebutton)_. This is used to automate game-specific actions needed at the end of a trick. For example, in Coiffeur Jass, this flips the direction arrow when the contract is slalom.

### takeSpecialRoutine
**Optional**. _Called by: [Take (special)](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takespecialbutton)_. This routine is called by a special purpose button that replaces the regular [_Take_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#takebutton) button. For example, in 99, the cards in the regular holders by the seats need to be left in place for bidding.

### transferExceptionsRoutine
**Optional**. _Called by: [Transfer Score](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#transferscorebutton)_. If the [_transferButtonReturn_](#transferButtonReturn) property is false, then this routine will be run in place of the normal button routine. If true, then this routine is run before the regular routine. For example, in Königrufen, this routine is used only to add a confirmation prompt and tweak the calculations. The regular routine enters the value from the Totals row in the temporary scoreboard for each player into the current round on the main scoreboard.

### trumpRoutine
**Optional**. _Called by: [Trump](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump)_. Unlike most other routines that are activated direclty by a button, this routine is activated by a `changeRoutine` on the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). That `changeRoutine` is activated either when a player clicks on the widget or when the suit bidding system is used. For example, in Skat, this sets the value of the base contract on the small temporary scoreboard.

### turnRoutine
**Optional**. _Called by: [Turn](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#turnbutton)_. No games currently use this. It is available as a possible expansion option.

### variablePartnerExceptionsRoutine
**Optional**. _Called by: [Add Card Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton)_. This routine is called during the calculation of variable partner team scores. To manipulate the value that will ultimately be placed in each player's Card Points entry on the temporary scoreboard, start with the variable `${result}`. Then perform whatever calculations are necessary and store the final value in the variable `${result}`. That gets passed back to the main routine to be entered into the players' Card Points line. For example, in Auctions, this routine is used divide the ally team's points in half.