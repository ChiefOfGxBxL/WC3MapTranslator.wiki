## Translator 
`Translator.Object.Units`

## Usage
```js
var unitObjTranslator = new Translator.Object.Units(unitObjData[, outDir]);
unitObjTranslator.write();
```

## Specification
```js
{
    original: {
        "hfoo": [
            { id: "umvs", value: 500 },
            { id: "umpr", type: "unreal", value: 452.14 }
        ]
    },
    custom: {
        "h000:hfoo": [
            { id": "ua1b", type: "int", value: 13 },
            { id": "uhpm", value: 999 },
            { id": "utip", value: "hey there! this is a custom footman tooltip!" }
        ]
    }
}
```