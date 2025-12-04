## Usage
```js
import { SoundsTranslator } from 'wc3maptranslator';
var result = SoundsTranslator.jsonToWar(soundData);
// Now you can write result.buffer to a war3map.w3s file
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
        min: <Integer>,
        max: <Integer>,
        cutoff: <Integer>
    }
}
```

**EAX Effects enum**
```
default = DefaultEAXON
combat = CombatSoundsEAX
drums = KotoDrumsEAX
spells = SpellsEAX
missiles = MissilesEAX
hero speech = HeroAcksEAX
doodads = DoodadsEAX
```

**Channel enum**
```
0 = General
1 = Unit Selection
2 = Unit Acknowledgment
3 = Unit Movement
4 = Unit Ready
5 = Combat
6 = Error
7 = Music
8 = User Interface
9 = Looping Movement
10 = Looping Ambient
11 = Animations
12 = Constructions
13 = Birth
14 = Fire
```