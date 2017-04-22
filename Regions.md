## Translator 
`Translator.Regions`

## Usage
```js
var regionsTranslator = new Translator.Regions(regionData[, outDir]);
regionsTranslator.write();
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
  weatherEffect: <String>, // optional (defaults to none) - weather effect id
  ambientSound: <String>, // optional (defaults to none) - name of sound, defined in .w3s
  color: [<Int>, <Int>, <Int>] // red, green, blue of region used by editor
}
