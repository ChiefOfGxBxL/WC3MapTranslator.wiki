## Translator 
`Translator.Doodads`

## Usage
```js
var doodadsTranslator = new Translator.Doodads(doodadData);
doodadsTranslator.write([outDir]);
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
  angle: <Float = 0>, // in radians
  scale: [<Float = 1>, <Float = 1>, <Float = 1>],
  life: <Int = 100> // % health (0-100),
  flags: { <Object = { visible: true, solid: true }>
    visible: true,
    solid: true
  }
}
