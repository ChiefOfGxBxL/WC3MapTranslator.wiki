## Translator 
`Translator.Sounds`

## Usage
```js
var soundsTranslator = new Translator.Sounds(soundData);
soundsTranslator.write(outDir);
```

## Specification
```js
soundData: [<Sound>]; // Array of sounds
```

Where `<Sound>` is a sound structure defined by:
```js
{
    name: <String> // e.g. "gg_snd_HumanGlueScreenLoop1",
    path: <String> // e.g. "Sound\\Ambient\\HumanGlueScreenLoop1.wav",
    eax: <String = "DefaultEAXON">,
    flags: {
        looping: <Boolean = false>,
        3dSound: <Boolean = false>,
        stopOutOfRange: <Boolean = false>,
        music: <Boolean = false>
    },
    fadeRate: { <Object = {in:10, out:10}>
        in: <Integer = 10>,
        out: <Integer = 10>
    },
    volume: <Integer = -1>,
    pitch: <Float = 1.0>,
    channel: <Integer = 0>,
    distance: {
        min: <Float>,
        max: <Float>,
        cutoff: <Float>
    }
}
```