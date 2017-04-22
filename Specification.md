### Overview
 • [Map specification](#map-json-format) (*how to represent a map using JSON*) 

### World entities
 • [Unit](#unit) (*unit or item*)  
 • [Doodad](#doodad)  
 • [Terrain](#terrain)  
 • [Regions](https://github.com/ChiefOfGxBxL/WC3MapTranslator/wiki/Regions)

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
  terrain: Object,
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

#### Terrain
```js
{
    tileset: 'wxyz',
    customtileset: true,
    tilepalette: ['abcd', 'efgh', 'ijkl'],
    clifftilepalette: ['mnop', 'qrst'],
    map: {
        width: 64,
        height: 64,
        offset: { // Unsupported - leave blank or set to 0,0
            x: 0,
            y: 0
        }
    },
    tiles: [
        [
            // [height, water, flags, tile, texture, cliff tile, layer]
            [0, 0, 0, 0, 0, 0, 0],
            [1, 0, 0, 0, 0, 0, 0],
            [2, 0, 0, 0, 0, 0, 0],
            [3, 0, 0, 0, 0, 0, 0],
            [4, 0, 0, 0, 0, 0, 0]
        ]
    ]
}
```

#### Strings
```js
{
    0: "Joueur 0",
    1: "Joueur 1",
    ...
}
```