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
            {
              // Required for all mods
              id: <FieldId>,
              type: 'int' | 'real' | 'unreal' | 'string',
              value: <Value>,
              
              // Use as needed
              column: 0, // for 'Abilities': 0 = unused, 1 = A, 2 = B, ...
              level: 2 // for abilities, doodads, and upgrades
            },
            ... etc.
        ]
    },
    custom: {
        <NewId:OrigId>: [
            {
              // Required for all mods
              id: <FieldId>,
              type: 'int' | 'real' | 'unreal' | 'string',
              value: <Value>,
              
              // Use as needed
              column: 0, // for 'Abilities': 0 = unused, 1 = A, 2 = B, ...
              level: 2 // for abilities, doodads, and upgrades
            },
            ... etc.
        ]
    }
}
```

## Example
**Units** - Modify original footman and create a custom unit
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

**Abilities** - Modify the Holy Light ability's healing value
```js
{
    "original": {
        "AHhb": [
            { "id": "Hhb1", "column": 1, "level": 1, "value": 1200, "type": "unreal" },
            { "id": "Hhb1", "column": 1, "level": 2, "value": 2400, "type": "unreal" },
            { "id": "Hhb1", "column": 1, "level": 3, "value": 3600, "type": "unreal" }
        ]
    },
    "custom": {}
}
```

**Buffs** - Modify original avatar, and create custom banish spell
```js
{
    "original": {
        "BHav": [
            { "id": "fnam", "value": "hello world!" }
        ]
    },
    "custom": {
        "B000:BHbn": [
            { "id": "frac", "value": "orc" },
            { "id": "feff", "value": 1 }
        ]
    }
}
```

## Notes
* The `type` field can be left out if your value is an `int` or `string`. In these cases, the `type` can be inferred from what value you've supplied. However, if your value is of type `real` or `unreal`, you *must* specify `type`!
* **How do I find the `id`s for the fields I want to modify?** These ids are in the various `~~MetaData.slk` files found in the `war3.mpq` and `war3x.mpq` files. Refer to lookup tables for these values.