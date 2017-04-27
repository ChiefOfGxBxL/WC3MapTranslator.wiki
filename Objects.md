## Translator 
`Translator.Objects`

## Usage
```js
var someObjTranslator = new Translator.Objects(type, objData[, outDir]);
someObjTranslator.write();

// Where type is:
type: 'units' | 'items' | 'destructables' | 'doodads' | 'abilities' | 'buffs' | 'upgrades'
```

## Specification
```js
{
    original: {
        <ObjId>: [
            { id: <FieldId>, type: 'int' | 'real' | 'unreal' | 'string', value: <Value> },
            ... etc.
        ]
    },
    custom: {
        <NewId:OrigId>: [
            { id: <FieldId>, type: 'int' | 'real' | 'unreal' | 'string', value: <Value> },
            ... etc.
        ]
    }
}
```

## Example
```js
{
    "original": {
        "hfoo": [ // modifies the human footman in the object editor
            { "id": "umvs", "value": 500 }, // e.g. custom movement speed
            { "id": "umpr", "type": "unreal", "value": 452.14 }, // e.g. custom mana regen
            { "id": "ua1b", "type": "int", "value": 77 } // e.g. custom base attack damage
        ]
    },
    "custom": {
        "h000:hfoo": [ // creates a new unit based off the footman, with some modified fields
            { "id": "ua1b", "type": "int", "value": 13 }, // e.g. base attack dmg is 13
            { "id": "uhpm", "value": 999 }, // e.g. max hitpoints is 999
            { "id": "utip", "value": "hey there! this is a custom footman, woohoo~" } // e.g. tooltip set to custom string
        ]
    }
}
```

## Notes
* The `type` field can be left out if your value is an `int` or `string`. In these cases, the `type` can be inferred from what value you've supplied. However, if your value is of type `real` or `unreal`, you *must* specify `type`!
* **How do I find the `id`s for the fields I want to modify?** These ids are in the various `~~MetaData.slk` files found in the `war3.mpq` and `war3x.mpq` files. Refer to lookup tables for these values.