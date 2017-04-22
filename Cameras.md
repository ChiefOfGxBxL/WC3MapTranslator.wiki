## Translator 
`Translator.Cameras`

## Usage
```js
var camerasTranslator = new Translator.Cameras(cameraData[, outDir]);
camerasTranslator.write();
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
  rotation: <Float = 0>, // (optional) rotation in degrees
  aoa: <Float>, // angle of attack, in degrees
  distance: <Float>,
  roll: <Float>,
  fov: <Float>, // field of view, in degrees
  farClipping: <Float>
}
```
