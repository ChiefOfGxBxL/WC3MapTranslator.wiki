## Usage
```js
import { ImportsTranslator } from 'wc3maptranslator';
var result = ImportsTranslator.jsonToWar(importData);

// Now you can write result.buffer to a war3map.imp file
```

## Specification
```js
importData: [<Import>]; // Array of imports
```

Where `<Import>` is an import structure defined by:
```js
{
  path: <String>,
  type: <String = 'standard'> // valid values: "standard" or "custom" (custom will add on war3mapImported\ to the path)
}
```

## Example
```js
[
    { path: "file1.mdx", type: 'standard' },
    { path: "file2.blp", type: 'custom' },
]
```
As seen, the file is quite minimal to create the `war3map.imp` file. All that is needed is an array of structures, each containing a `path` to the file, and a `type`. These are at the root level for now. 