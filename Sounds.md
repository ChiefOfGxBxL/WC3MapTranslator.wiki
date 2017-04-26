## Translator 
`Translator.Sounds`

## Usage
```js
var soundsTranslator = new Translator.Sounds(soundData[, outDir]);
soundsTranslator.write();
```

## Specification
```js
soundData: [<Sound>]; // Array of sounds
```

Where `<Sound>` is a sound structure defined by:
```js
{
    name: "gg_snd_HumanGlueScreenLoop1",
    path: "Sound\\Ambient\\HumanGlueScreenLoop1.wav",
    eax: "Default",
    flags: {
        looping: false,
        3dSound: false,
        stopOutOfRange: false,
        music: false
    },
    fadeRate: {
        in: 0,
        out: 0
    },
    volume: -1,
    pitch: 1.0,
    channel: 0,
    distance: {
        min: 0.0,
        max: 0.0,
        cutoff: 0.0
    }
}
```