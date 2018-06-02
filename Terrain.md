## Translator 
`Translator.Terrain`

## Usage
```js
var terrainTranslator = new Translator.Terrain(terrainData);
// Now you can write terrainTranslator.buffer to a war3map.w3e file
```

## Specification
```js
terrainData: {
    tileset: <String>, // Tileset - lookup
    customtileset: <Boolean>,
    tilepalette: [<String>, ...], // Array of strings; each is the string id of a tile - lookup
    clifftilepalette: [<String>, ...], // Array of strings; each is the string id of a cliff tile - lookup
    map: {
        width: <Int>,
        height: <Int>
    },
    tiles: [ // Array of tile rows
        [ // Row of tiles
            // Tile: [height, water, flags, tile, texture, cliff tile, layer]
            [0, 0, 0, 0, 0, 0, 0],
            [1, 0, 0, 0, 0, 0, 0],
            [2, 0, 0, 0, 0, 0, 0],
            [3, 0, 0, 0, 0, 0, 0],
            [4, 0, 0, 0, 0, 0, 0],
            ...
        ],
        ...
    ]
}
```

#### Unsupported fields
1. map.offset = {x: 0, y: 0}