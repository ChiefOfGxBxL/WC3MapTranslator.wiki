### Overview
 • [Map specification](#map-json-format) (*how to represent a map using JSON*) 

### World entities
 • [Unit](#unit) (*unit or item*)  
 • [Doodad](#doodad)  
 • Tile

### Object definitions
 • Unit  
 • Item  
 • Destructable  
 • Doodad  
 • Ability  
 • Buff  
 • Upgrade  

### Other
 • [Strings](#strings)  

***

#### Map JSON Format
```js
// Define our map using JSON
var wc3Map = {
  units: Array<Unit>,
  doodads: Array<Doodad>,
  terrain: <Unknown>,
  strings: Object
};
```

#### Unit
```js
{
    type: 'HPal',
    variation: 0,
    position: [x, y, z],
    rotation: 0.0, // in radians
    scale: [x, y, z],
    flags: 0, // Unsupported - keep as 0 or disregard
    player: 0,
    hitpoints: 500,
    mana: 200,
    droppedItemSets: [], // Unsupported - keep as empty array
    gold: 100,
    targetAcquisition: 100,
    hero: {
        level: 2,
        str: 15,
        agi: 16,
        int: 12
    }
    inventory: [
        { slot: 1, type: 'WXYZ' },
        { slot: 2, type: 'WXYZ' }
    ],
    abilities: [
        { ability: '', active: true, level: 1 },
        { ability: '', active: false, level: 2 }
    ],
    color: 0,
    waygate: false, // Unsupported - always use false!
    id: 0
}
```

#### Doodad
```js
{
    type: 'Wxyz',
    variation: 0,
    position: [0.0, 0.0, 0.0],
    angle: 0.0, // in radians
    scale: [0.0, 0.0, 0.0],
    life: 100,
    id: 0
}
```

#### Strings
```js
{
    player0: "Joueur 0",
    player1: "Joueur 1",
    ...
}
```