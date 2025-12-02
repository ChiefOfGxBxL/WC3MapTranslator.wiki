## Usage
```js
import { CamerasTranslator } from 'wc3maptranslator';
var result = CamerasTranslator.jsonToWar(cameraData);
// Now you can write result.buffer to a war3map.w3c file
```

## Specification
```js
cameraData: [<Camera>]; // Array of cameras
```

Where `<Camera>` is a camera structure defined by:
```js
{
  name: <String>,
  target: {
    x: <Float>,
    y: <Float>
  },
  offsetZ: <Float>, // i.e. height
  rotation: <Float = 0>, // in degrees
  aoa: <Float>, // angle of attack, in degrees
  distance: <Float>,
  roll: <Float = 0>,
  fov: <Float>, // field of view, in degrees
  farClipping: <Float>
}
```
