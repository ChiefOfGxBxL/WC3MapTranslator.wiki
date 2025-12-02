## Usage
```js
import { TerrainTranslator } from 'wc3maptranslator';
var result = TerrainTranslator.jsonToWar(terrainData);
// Now you can write result.buffer to a war3map.w3e file
```

## Specification
```js
terrainData: {
    tileset: <String>, // Tileset - lookup
    customTileset: <Boolean>,
    tilePalette: [<String>, ...], // Array of strings; each is the string id of a tile - lookup
    cliffTilePalette: [<String>, ...], // Array of strings; each is the string id of a cliff tile - lookup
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