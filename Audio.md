# Audio
  
**IMPORTANT:**  Audio in PowerHigh is currently alpha. It may changes at any moment !  
  
Audio in PowerHigh can be used via SimpleGame field "audio".
If you're not using SimpleGame, it is usable via:
```java
static Audio audio = new Audio();
```

The Audio class uses sounds defined by Sound class.
Theses sounds are defined as following:
```java
public byte getNextSample() {
    // ...
}

public boolean hasNextSample() {
    // ...
}
```

Of course, there is implementations of Sound class for reading files.
Here for the example we will use WavSound from the Swing module (only reads WAV, AIFF(-C), SND, and some less known format made by Sun Microsystems [now Oracle])
This class is very good for some debugs/examples. Because it just asks a file and get the samples from it.
But it only support the formats below, and since designed for debug, it is not optimized.

So, here Audio in action:

```java
WavSoundsound = new WavSound(new File("path/to/sound"));
audio.playSound(sound);
```

There is of course Musics, which load on-the-fly the music file. Current decoder supported is WAV, AIFF-C, AIFF, SND, and some less known formats. That's why currently, the only decoder is named WavMusic. To play a music, you just need to change `audio.playSound(sound)` to `audio.playMusic(music)`.

The master volume can be set using audio.setMasterVolume(volume), the value is a float. It is used to control the
mutliplier of sound/music volume. Example: 1.0f means volume is normal, 0 is mute, and 2 means 2x time higher volume than specified by sound/music