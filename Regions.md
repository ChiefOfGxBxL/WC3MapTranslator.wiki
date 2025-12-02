## Usage
```js
import { RegionsTranslator } from 'wc3maptranslator';
var result = RegionsTranslator.jsonToWar(regionData);
// Now you can write result.buffer to a war3map.w3r file
```

## Specification
```js
regionData: [<Region>]; // Array of regions
```

Where `<Region>` is a region structure defined by:
```js
{
  id: <Int>,
  name: <String>,
  position: {
    left: <Float>,
    right: <Float>,
    bottom: <Float>,
    top: <Float>
  },
  weatherEffect: <String = 'none'>, // weather effect id
  ambientSound: <String = 'none'>, // name of sound, defined in .w3s
  color: [<Int = 0>, <Int = 0>, <Int = 255>] // red, green, blue of region used by editor
}
