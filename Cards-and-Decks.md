A couple of widgets maintained off-screen are key to properly implementing the cards and decks used in the Cards-Tricks room. There are also a couple of other off-screen widgets in the same area unrelated to cards and they are described in [Other Widgets](https://github.com/96LawDawg/Cards-Tricks/wiki/Other-Widgets).

# Miscellaneous Widgets

### deckOptions

This basic widget is located off-screen to the right. If you add a new deck to the room, you need to update the `decksArray` object on this widget with the name of the deck. This works in conjunction with the `deckType` property of the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object. Whether a player uses the [_Decks & Players_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button to choose a deck or uses the [_Game_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button to select a pre-set, this object is what is referenced to set the active deck. 

### offHolder

This holder is located off-screen to the right. It is the parent for all deck widgets in the room and also holds all cards not being used in the current game. The unused cards remain unchanged during play, including when the [_Recall and Shuffle_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#recallbutton) button is used because recalling and shuffling cards is one of the most computationally time consuming events that takes place in a VTT room.

# Decks



The parent of all decks should set to [_offHolder_](#offholder)

# Cards

decks and cards




A couple of widgets maintained off-screen are key to properly implementing the cards and decks used in the Cards-Tricks room. There are also a couple of other off-screen widgets in the same area unrelated to cards and they are described in [Other Widgets](https://github.com/96LawDawg/Cards-Tricks/wiki/Other-Widgets).

# Miscellaneous Widgets

### deckOptions

This basic widget is located off-screen to the right. If you add a new deck to the room, you need to update the `decksArray` object on this widget with the name of the deck. This works in conjunction with the `deckType` property of the [_settingsDecksArray_](https://github.com/96LawDawg/Cards-Tricks/wiki/Game-Pre-Sets#settingsdecksarray) object. Whether a player uses the [_Decks & Players_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#settingsdecks) button to choose a deck or uses the [_Game_](https://github.com/96LawDawg/Cards-Tricks/wiki/Buttons#presetsbutton) button to select a pre-set, this object is what is referenced to set the active deck. 

