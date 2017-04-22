## Specification
### Overview
 • [Map specification](#map-json-format) (*how to represent a map using JSON*) 

### World entities
 • [Units](https://github.com/ChiefOfGxBxL/WC3MapTranslator/wiki/Units) (*unit or item*)  
 • [Doodads](https://github.com/ChiefOfGxBxL/WC3MapTranslator/wiki/Doodads)  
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