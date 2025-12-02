## Usage
```js
import { StringsTranslator } from 'wc3maptranslator';
var result = StringsTranslator.jsonToWar(stringData);
// Now you can write result.buffer to a war3map.wts file
```

## Specification
```js
stringData: {
    // Associates a key (id #), with a string value
    "1": "Player 0",
    "2": "Player 1",
    "3": "Player 2",
    "4": "Player 3",
    "5": "Player 4",
    "6": "Player 5",
    ...
}
```