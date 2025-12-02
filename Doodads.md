## Usage
```js
import { DoodadsTranslator } from 'wc3maptranslator';
var result = DoodadsTranslator.jsonToWar(doodadData);
// Now you can write result.buffer to a war3map.doo file
```

## Specification
```js
doodadData: [<Doodad>]; // Array of doodads
```

Where `<Doodad>` is a doodad structure defined by:
```js
{
  id: <Int>,
  type: <String>,
  variation: <Int = 0>,
  position: [<Float>, <Float>, <Float>],
  angle: <Float = 0>, // in degrees
  scale: [<Float = 1>, <Float = 1>, <Float = 1>],
  life: <Int = 100> // % health (0-100),
  flags: { <Object = { visible: true, solid: true }>
    visible: true,
    solid: true
  }
}
