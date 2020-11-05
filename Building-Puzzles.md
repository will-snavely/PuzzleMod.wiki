This mod supports user-defined "puzzle packs." Packs are defined in JSON-formatted files, aka "puzzle files." You can construct your own puzzle pack by making one of these JSON files. The mod loads puzzle files at run time, and builds a custom act based on its contents. A given pack consists of some number of "puzzle rooms", followed by a "puzzle boss." These concepts translate into a Slay the Spire act rather directly: puzzle rooms replace monster/event/treasure rooms, and the puzzle boss replaces the act boss.

![](https://github.com/will-snavely/PuzzleMod/blob/master/wiki_images/actexample.png)

There are some limitations to keep in mind:
- The mod currently only supports single act puzzle packs.
- No path branching is currently supported; the dungeon map will consist of all the puzzles in your pack connected in a straight-line path.

## The Puzzle File Format
This section describes the contents of the puzzle file in detail.
Comments are embedded in the JSON files snippets, starting with `--`
(note that this is not legal JSON syntax, so if you copy and paste
any examples you will need to remove those comments)

### Top Level Organization
```
{
  "name": "The name of your pack",
  "author": "The author of the pack",
  "version": "A version number, used at your discretion",
  
  -- The "puzzles" key defines the non-boss rooms in the pack
  "puzzles": [
    <puzzle object 1>,
    <puzzle object 2>,
    ...
  ],
  
  -- The "boss" key defines the puzzle that shows up in boss room
  "boss": {
       <puzzle object>
  }
}
```

### Puzzle Objects
Each puzzle object is specified in a JSON structure as follows:
```
{
  -- The puzzle name currently isn't used
  "name": "Puzzle Name",

  -- The player's max health
  "maxHp": 20,

  -- The player's current health
  "curHp": 20,

  -- The size of the initial hand
  "masterHandSize": 5,

  -- The initial draw pile, in order. This order will be maintained
  -- when the puzzle is loaded. So the first 'masterHandSize' cards
  -- you list here will be drawn at the start of combat
  "startingDrawPile": [
    <card object 1>,
    ...
  ],

  -- The starting hand. Note that the player will still draw cards at the 
  -- beginning of the first turn, on top of what's specified here (unless 
  -- masterHandSize is set to 0)
  "startingHand": [
    <card object 1>,
    ...
  ],

  -- The starting discard pile.
  "startingDiscardPile": [
    <card object 1>,
    ...
  ],

  -- The starting draw pile. The order in which cards are listed is maintained in game.
  "startingDrawPile": [
    <card object 1>,
    ...
  ],

  -- The starting exhaust pile.
  "startingExhaustPile": [
    <card object 1>,
    ...
  ],

  -- The player's relics
  "relics": [
    <relic object 1>,
    ...
  ],

  -- The player's potions
  "potions": [
    <potion object 1>,
    ...
  ],
  
  -- The number of orb slots the player has
  "orbSlots": 0,
  "orbs": [
    <orb object 1>,
    ...
  ],

  "startingStance": "Wrath" | "Calm" | "Divinity"
   
  -- A description of the monsters in the room
  "monsterGroup": {
     "monsters": [
         <monster object 1>,
         ...
     ]
  }
}
```
### Card Objects
Cards are specified with a JSON entity as follows. See [the Card Keys page](https://github.com/will-snavely/PuzzleMod/wiki/Card-Keys)
for a listing of card keys.
```
{
  "key": "Card Key",
  "upgradeCount": 0 | 1 | 2 | ...
}
```

### Relic Objects
Relics are specified with a JSON entity as follows. See [the Relic Keys page](https://github.com/will-snavely/PuzzleMod/wiki/Relic-Keys)
for a listing of relic keys.
 ```
{
  # The relic unique key; needs to be looked up in the game sources.
  "key": "Relic Key",
}
```

### Potion Objects
Potion are specified with a json object as follows.
```
{
  # The unique potion key; needs to be looked up in the game sources.
  "key": "Potion Key",
}
```

