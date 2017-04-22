## Translator 
`Translator.Doodads`

## Usage
```js
var doodadsTranslator = new Translator.Doodads(doodadData[, outDir]);
doodadsTranslator.write();
```

## Specification
```js
doodadData: [<Doodad>]; // Array of doodads
```

Where `<Doodad>` is a doodad structure defined by:
```js
{
  id: <Int>,
  type: <String>,                         // type of tree - see lookup
  variation: <Int = 0>,                   // (optional) variation number
  position: [<Float>, <Float>, <Float>],  // x,y,z coords
  angle: <Float = 0>,                     // (optional) in radians
  scale: [<Float>, <Float>, <Float>],     // x,y,z scaling factor - 1 is normal size
  life: <Int>                             // % health
}
