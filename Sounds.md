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
    eax: "DefaultEAXON", // optional (defaults to "DefaultEAXON") - use a lookup table
    flags: { // optional (if none of these flags apply, you can leave this whole field out)
        looping: false,
        3dSound: false,
        stopOutOfRange: false,
        music: false
    },
    fadeRate: { // optional (if you want both in/out to be default values, leave this field out)
        in: 0, // optional (defaults to 10)
        out: 0 // optional (defaults to 10)
    },
    volume: -1, // optional (defaults to -1 for default volume)
    pitch: 1.0, // optional (defaults to 1.0 for normal pitch)
    channel: 0, // optional (defaults to 0 for General channel) - use a lookup table
    distance: {
        min: 0.0,
        max: 0.0,
        cutoff: 0.0
    }
}
```