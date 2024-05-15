A few widgets maintained off-screen are key to properly implementing the cards and decks used in the Card Games room. There are also a couple of other off-screen widgets in the same area unrelated to cards and they are described in [Other Widgets](https://github.com/96LawDawg/Cards-Tricks/wiki/Other-Widgets).

# Miscellaneous Widgets

### deckSuitsSettings
This basic widget is located off-screen to the right. It contains [several deck settings](#important-deck-properties) (with names starting `deckDice...` and `deckSuit...`) used in populating the bidding system widgets and the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). These are the default settings applied unless there is a similarly named property on a game pre-set widget. Any new deck should add similar settings on to this widget. This widget also contains the routine that is called when the deck type changes that forces the deck suit properties to change.

### deckOptions

This basic widget is located off-screen to the right. If you add a new deck to the room, you need to update the `decksArray` object on this widget with the name of the deck. This works in conjunction with the `deckType` property of the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object. Whether a player uses the [_Decks & Players_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button to choose a deck or uses the [_Game_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button to select a pre-set, this object is what is referenced to set the active deck. 

### offHolder

This holder previously was used as the parent for all deck widgets. Now, a few games use it as a temporary holder for cards that need to be held off the board. There is also another temporary holder, "tempHolder", used in the room. "tempHolder" is invisible and located behind the hand. It should only be used during routines that need a temporary holder and not as a place to maintain cards during play.

# Decks

## Important Deck Properties

### parent
The parent of all decks should be set to "deckHolder".

### inheritFrom

This should be included on all decks (see the `cardDefaults` from [_deck1_](#deck1) for an explanation):

```
"inheritFrom": {
  "deck1": [
    "cardDefaults"   
  ]
}
```

Each of the examples listed in the properties below come from [_deck1_](#deck1).The following properties are mainly used by the bidding system widgets and the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). If adding a new deck that will use the bidding system or the trump indicator, add the following properties with the appropriate adjustments. Do not modify existing properties on existing decks.

### deckDiceFaces
This is an array that is used to populate the `suitDice` widget. The dice can be used to randomly pick a suit. This setting makes the dice images adapt to the active deck. Example from the standard deck:

```
"deckDiceFaces": [
    {
      "image": "i/icons/clubs.svg"
    },
    {
      "image": "i/icons/diamonds.svg",
      "deckSuitColor": "#e50932"
    },
    {
      "image": "i/icons/spades.svg"
    },
    {
      "image": "i/icons/hearts.svg",
      "deckSuitColor": "#e50932"
    }
  ],
```
These settings can be modified on a game pre-set widget by adding a property `0deckDiceFaces`, where `0` is the `deckType` for the deck being used.

### deckSuits
This is an array that lists the 'names' of the suits. This is used to pass the `message` property to the activity log in the `bids` widget. Only a few games use this. Example from the standard deck:

```
 "deckSuits": [
    "clubs",
    "diamonds",
    "spades",
    "hearts"
  ],
```
These settings can be modified on a game pre-set widget by setting a property `0deckSuits`, where `0` is the `deckType` for the deck being used.

### deckSuitsColor
This is an array that lists the colors to be used in `svgReplaces` to change from the default color in an SVG image. This is used in the bid system widgets and by the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). Note that this only works if the color being changed is called `currentColor` (as is the case with most default images that are VTT assets). Some decks (for example, Spanish and German) do not use this as their colors are specified in the SVG file and are not just black. Example from the standard deck:

```
  "deckSuitsColor": [
    "",
    "#e50932",
    "",
    "#e50932",
    "",
    ""
  ],
```
These settings can be modified on a game pre-set widget by setting a property `0deckSuitsColor`, where `0` is the `deckType` for the deck being used. For example, the Skat game uses this to modify the standard deck (`"deckType": 0`).

### deckSuitsImage
This is an array that lists the images that will be displayed in the bid system widgets in order from top left to bottom right in the suit portion of the bid system. This is also used by the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). Example from the standard deck:

```
  "deckSuitsImage": [
    "i/icons/clubs.svg",
    "i/icons/diamonds.svg",
    "i/icons/spades.svg",
    "i/icons/hearts.svg",
    "",
    ""
  ],
```
These settings can be modified on a game pre-set widget by setting a property `0deckSuitsImage`, where `0` is the `deckType` for the deck being used. For example, the Skat game uses this to modify the standard deck (`"deckType": 0`).

### deckSuitsText
This is an array that lists the text that will be displayed in the bid system widgets in order from top left to bottom right in the suit portion of the bid system. This is also used by the [trump indicator](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#trump). Example from the standard deck:

```
  "deckSuitsText": [
    "",
    "",
    "",
    "",
    "No\nTrump",
    "All\nTrump"
  ],
```
These settings can be modified on a game pre-set widget by setting a property `0deckSuitsText`, where `0` is the `deckType` for the deck being used. For example, the Skat game uses this to modify the standard deck (`"deckType": 0`).

### deckSuitsUni
This is an array that lists the Unicode that will be displayed in the activity log. There is not always a perfect Unicode that represents the symbol, but the Unicode is necessary in order to keep the activity log display short. List the Unicode in the same order from top left to bottom right used for the other suit bid system widgets. Example for the standard deck:

```
  "deckSuitsUni": [
    "♣",
    "♦",
    "♠",
    "♥",
    "NT",
    "AT"
  ],
```
These settings can be modified on a game pre-set widget by setting a property `0deckSuitsUni`, where `0` is the `deckType` for the deck being used. For example, the Skat game uses this to modify the standard deck (`"deckType": 0`).

### deckType
This is a whole number that corresponds to the deck number as listed below. This is only used in the bid system.

## Included Decks

### crowDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 3

This deck is similar in function (but not appearance) to a deck of Rook cards but with an extra suit for added flexibility. The colors and shapes were chosen for this deck based on making them accessible to [color-blind players](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Public-Library-Guidelines#key-principles). It consists of 5 colored/shaped suits of cards with values of 1 - 14. It also includes one "Crow" card. The deck is made entirely using CSS and shapes included in the VTT assets. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

This deck also has the potential to be used in a variety of different applications. If you just need a four-suited deck with numbers, then this could be easily modified for different games. For example, you could simply hide the Crow card and cards numbered 11-14 if you just needed cards 1-10 in your deck. You can do that using the [_hideCardsByType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#hidecardsbytype) property of the game type widget.

### deck1
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 0

This deck is the main deck used by the room. It is a standard French-suited 52 card deck consisting of 13 cards in each of the clubs, spades, hearts, and diamonds suits. The corner indices on the cards and all the card markings and colors are made using CSS and shapes included in the VTT assets. The face cards are images in the VTT assets. The cards are built this way, rather than as a single image per card, to reduce file size and provide maximum flexibility for color and positioning of the symbols.

This deck has some elements that should be inherited by other decks:

`cardDefaults`:
 - The `classes` parameter is used to make the cards glide smoothly around the room, even during most movement initiated by routines.
 - The `css` parameter is used to make sure the appearance of the cards look the same no matter what holder they are in. This is necessary since the cards use CSS, they inherit the properties of their ancestor widgets, which in the case of the seat holders, would cause a change in appearance if not for this code. This paramater also adds a blue border effect when the cards are being hovered over in the `hand`.
 - The `stagedChangeRoutine` is part of the code used by the `clickPlay` property of the [_settingsArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsarray) object.
 - The `clickRoutine` is also part of the click-to-play system.

### deck2
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 1

This deck is essentially a mirror image of [_deck1_](#deck1). It uses `inheritFrom` to copy all of the information from `deck1`. This deck is activated in conjunction with `deck1` when a game uses two decks.

### germanDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 5

This is a 40-card deck with 4 suits (acorns, bells, leaves, hearts) numbered from 5-A. The corner indices are made in the same way as [_deck1_](#deck1). The layout of the suits on each card is defined in a unique SVG just for that card. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

### spanishDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 4

This is a 48-card deck with 4 suits (clubs, coins, cups, and swords) numbered from 1-12. The corner indices are made in the same way as [_deck1_](#deck1). The layout of the suits on each card is defined in a unique SVG just for that card. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

### swissDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 6

This is a 32-card deck with 4 suits (acorns, bells, roses, and shields) numbered from 6-9, banner, under, ober, king, ace. The corner indices are made in the same way as [_deck1_](#deck1). The layout of the suits on each card is defined in a unique SVG just for that card. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

### tarokyDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 2

This is a deck of Tarot cards with 4 suits plus 22 cards in a tarot suit. The suits are clubs, spades, hearts, and diamonds. Each suit consists of 4 face cards. The black suits also have cards 7-10 and the red suits also have cards 1-4. This deck should be limited for use in Tarot games that count in groups of 3 like Konigrufen and Czech Taroky. Note the special `order` property values on the cards for the trumps when calculating point values. Like `deck1`, the cards are made using CSS and VTT assets shapes. The face card images, except for the "Cavalier", are also VTT assets. The Cavalier was made for this deck. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

### tarotDeck
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): 7

This is a deck of Tarot cards with 4 suits plus 22 cards in a tarot suit. The suits are the standard suits and cards (Ace, Two, etc. to King) of the standard deck. This deck is suitable for any game that uses Tarot cards. Note the special `order` property values on the cards for the trumps when calculating point values. Like `deck1`, the cards are made using CSS and VTT assets shapes. The face card images, except for the "Cavalier", are also VTT assets. The Cavalier was made for this deck. It uses `inheritFrom` to copy the `cardDefaults` from [_deck1_](#deck1).

### jokers
[_deckType_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray): N/A

This is a deck consisting only of 4 joker cards. This deck is not used on its own, but the joker cards can be added to a deck using the `jokerCount` property of the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object.

# Cards

Cards are created using the `faceTemplates` and `cardTypes` properties of the decks. For more information, see the [VTT wiki](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Cards-and-Decks). For purposes of this room, there are several important properties to keep in mind when making a new game or new deck.

Cards in this room are generated by cloning a basic widget and changing almost everything about it. The cards are deleted and then re-created every time the preset changes. Otherwise, cards in the room behave identically to cards in any VTT room. This aspect of decks and cards is transparent to the developer and to players and should not be modified. If you make a deck, or update a deck, following the instructions on this page, the card cloning system will handle the rest.

Generally, the 'rank' property is the index that will appear on the corner of the card. The `suit` property is used as one of the sorting keys. Other sort keys will depend on the game. For example, on the default deck, suit is a primary sort key (and the suits alternate black/red/black/red to help keep cards visually distinct in the hand). Another sort key is `sortDefault`. But other sort keys have been added, including `sortJassTrump`, `sortDoppel`, `sortAceTen`, and `sortCoincheTrump`. You can add any additional sort keys you may need on each card in the `cardTypes`. Please preface any new sort keys with the word "sort" as in the existing samples unless sorting by suit, in which case preface with the word "suit."

The other important element is the `order` property. This property is used in conjunction with the [Add Score Points](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#scorebutton) button and the [_scoreSystem_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#scoresystem) property on game type widgets. The `order` is the order in which the cards are listed in the `scoreSystem` array. If you are adding a game that does not count points in tricks (for example the game Spades) then the `order` property is not important.