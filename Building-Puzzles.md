This mod supports user-defined "puzzle packs." Packs are defined in JSON-formatted files, aka "puzzle files." You can construct your own puzzle pack by making one of these JSON files. The mod loads puzzle files at run time, and builds a custom act based on its contents. A given pack consists of some number of "puzzle rooms", followed by a "puzzle boss." These concepts translate into a Slay the Spire act rather directly: puzzle rooms replace monster/event/treasure rooms, and the puzzle boss replaces the act boss.

![](https://github.com/will-snavely/PuzzleMod/blob/master/wiki_images/actexample.png)

There are some limitations to keep in mind:
- The mod currently only supports single act puzzle packs.
- No path branching is currently supported; the dungeon map will consist of all the puzzles in your pack connected in a straight-line path.

## The Puzzle File Format

### Top Level Organization
```
{
  "name": "The name of your pack",
  "author": "The author of the pack",
  "version": "A version number, used at your discretion",
  
  "puzzles": [
    <puzzle object 1>,
    <puzzle object 2>,
    ...
  ],
  
  # One puzzle is designated as the boss puzzle, which means it
  # shows up in the boss room of the act
  "boss": {
       <puzzle object>
  }
}
```