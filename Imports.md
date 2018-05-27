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
  path: <String>,
  pathType: <String> // valid values: "standard" or "custom" (custom will add on war3mapImported\ to the path)
}
```

## Example
```js
[
    { path: "file1.mdx", pathType: 'standard' },
    { path: "file2.blp", pathType: 'custom' },
]
```
As seen, the file is quite minimal to create the `war3map.imp` file. All that is needed is an array of structures, each containing a `path` to the file, and a `pathType`. These are at the root level for now. 