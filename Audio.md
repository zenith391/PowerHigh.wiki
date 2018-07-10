# Audio
  
**IMPORTANT:**  Audio in LGGL is currently alpha. It may changes at any moment !  
  
Audio in lggl can be used via SimpleGame field "audio".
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
Here for the example we will use AISSound (only reads WAV, AIFF(-C), SND, and some less known format maintenaid by Sun Microsystems [now it is by Oracle])
This class is very good for some debugs/examples. Because it just asks a file and get the samples from it.
But it only support .wav, and since designed for debug, it is not optimized.

So, here Audio in action:

```java
AISSound sound = new AISSound(new File("path/to/sound"));
audio.playSound(sound);
```

There is of course Musics, which load on-the-fly the music file. Current decoder supported is WAV, AIFF-C, AIFF, SND, and some less known formats. That's why currently, the only decoder is named WavMusic. To play a music, you just need to change `audio.playSound(sound)` to `audio.playMusic(music)`