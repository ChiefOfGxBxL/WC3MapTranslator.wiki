## Translator 
`Translator.Imports`

## Usage
```js
var importsTranslator = new Translator.Imports(importData);
importsTranslator.write([outDir]);
```

## Specification
```js
importData: [<Import>]; // Array of imports
```

Where `<Import>` is an import structure defined by:
```js
{
  path: <String>
}
```

## Example
```js
[
    { "path": "file1.mdx" },
    { "path": "file2.blp" },
]
```
As seen, the file is quite minimal to create the `war3map.imp` file. All that is needed is an array of structures, each containing a path to the file. These are at the root level for now. The translator will make sure that the path always starts with `war3mapImported\`, so no custom paths are supported at this time.