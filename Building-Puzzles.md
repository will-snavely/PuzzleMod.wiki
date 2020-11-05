# Table Of Contents 
- [The Puzzle File Format](#the-puzzle-file-format)
  * [Top Level Organization](#top-level-organization)
  * [Puzzle Objects](#puzzle-objects)
  * [Card Objects](#card-objects)
  * [Relic Objects](#relic-objects)
  * [Potion Objects](#potion-objects)
  * [Monster Objects](#monster-objects)
    + [Using a Monster Template](#using-a-monster-template)
    + [Without a Template](#without-a-template)
    + [Manual Monster Layout](#manual-monster-layout)
- [Puzzle File Examples](#puzzle-file-examples)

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
     "layout": <layout settings>,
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
  "key": "Relic Key",
}
```

### Potion Objects
Potion are specified with a JSON entity as follows. See [the Potion Keys page](https://github.com/will-snavely/PuzzleMod/wiki/Potion-Keys)
for a listing of potion keys.
```
{
  "key": "Potion Key",
}
```

### Monster Objects
Monsters are one of the trickier aspects of defining a puzzle. For each monster,
you need to define: what it looks like (sprite + animation), its action (e.g. attacking
for 20 damage), and it's location on the screen. This mod tries to simplify this process
as much as possible by providing: 
- Monster templates, that allow you to base your puzzle monsters on existing Spire enemies.
- A simple default layout engine, that automatically places monsters in the scene.

Both of these behaviors can be overridden, but doing so increases your configuration burden.

Regarding monster actions: the mod currently simplifies this problem greatly. Every turn, a
monster will deal a fixed amount of damage. This is configured by setting the "damage" key,
shown below. The mod might support more complex monster move-sets in the future.

#### Using a Monster Template
Monster templates can be used to simplify the specification of a monster.
To use a template, set the "template" key for a monster object.
See [the Monster Templates page](https://github.com/will-snavely/PuzzleMod/wiki/Monster-Templates)
for an up-to-date list of supported templates.

Example: create a cultist monster with 20 HP that deals 20 damage a turn.
```
{
  "name": "My monster",
  "template": "Cultist",
  "maxHp": 20,
  "damage": 20,
}
```
#### Without a Template

If you don't wish you use a template, you can exclude that field and set
additional details on the monster. You will need to set: hitbox details
(x and y offset, width and height), dialog box details (x and y offsets)
and animation details (currently only Spine animations are supported;
thus you need to provide an atlas file, skeleton.json file, and animation
name). Setting the animation keys correctly will require knowing the location of
native game resources, which may require unzipping the game jar and poking 
around.

```
{
  "name": "My monster",
  "maxHp": 20,
  "damage": 20,

  "hb_x": -8.0,
  "hb_y": 10.0,
  "hb_w": 230.0,
  "hb_h": 240.0,
  "dialogX": -50.0,
  "dialogY": 50.0,
  "atlasUrl": "images/monsters/theBottom/cultist/skeleton.atlas",
  "skeletonUrl": "images/monsters/theBottom/cultist/skeleton.json",
  "animation": "waving",
}
```

#### Manual Monster Layout
By default, monsters are laid out in a line along the floor of the
dungeon, with some spacing between them. You have the option 
of manually laying out the monsters in your puzzle room, if you
choose. This is done by adding some configuration to the `"layout"`
key under `"monsterGroup"`, and then setting the `"offsetX"` and
`"offsetY"` fields for each monster. These offsets are relative
to a point on the floor of the dungeon, about halfway between
the player and the right wall.

![](https://github.com/will-snavely/PuzzleMod/blob/master/wiki_images/relativepoint.png)

Here is what the JSON looks like to produce the layout in this
screenshot:

```
"monsterGroup": {
  "layout": {
    "type": "manual"
  },
  "monsters": [
      {
        "name": "My monster",
        "template": "Cultist",
        "maxHp": 20,
        "damage": 20,
        "offsetX": -300,
        "offsetY": 0
      },
      {
        "name": "My monster",
        "template": "Cultist",
        "maxHp": 20,
        "damage": 20,
        "offsetX": 300,
        "offsetY": 0
      }
   ]
}
```

## Puzzle File Examples
See [the test_puzzles directory](https://github.com/will-snavely/PuzzleMod/tree/master/test_puzzles) for various examples of puzzle files.