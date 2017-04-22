## Translator 
`Translator.Units`

## Usage
```js
var unitsTranslator = new Translator.Units(unitData[, outDir]);
unitsTranslator.write();
```

## Specification
```js
unitData: [<Unit>]; // Array of units
```

Where `<Unit>` is a unit structure defined by:
```js
{
  id: <Int>,
  type: <String>, // Unit type - lookup
  variation: <Int = 0>,
  position: [<Float>, <Float>, <Float>], // x,y,z coords
  rotation: <Float = 0>, // in degrees
  scale: [<Float>, <Float>, <Float>], // x,y,z scaling factor
  flags: <Unknown = 0>,
  player: <Int>,
  hitpoints: <Int>,
  mana: <Int>,
  gold: <Int>,
  targetAcquisition: <Int>,
  hero: {
      level: <Int>,
      str: <Int>,
      agi: <Int>,
      int: <Int>
  },
  inventory: [
      // Up to 6 items: slot index starts at 1,
      // and type is item id string (lookup)
      { slot: <Int>, type: <String> },
      { slot: <Int>, type: <String> }
      ...
  ],
  abilities: [
      // Array of abilities
      // Ability is ability id string (lookup)
      { ability: <String>, active: <Boolean>, level: <Int> },
      { ability: <String>, active: <Boolean>, level: <Int> },
      ...
  ],
  color: <Int>
}
```

#### Unsupported fields
1. Dropped item sets
2. Waygate