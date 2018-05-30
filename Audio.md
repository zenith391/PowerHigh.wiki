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
Here for the example we will use AISSound (it is not suited for production)
This class is very good for some debugs/examples. Because it just asks a file and get the samples from it.
But it only support .wav, and since designed for debug, it is not optimized.

So, here Audio in action:

```java
AISSound sound = new AISSound(new File("path/to/sound"));
audio.playSound(sound);
```

Audio Technical List:

- Audio is using by default a 91000 Hz sample rate
- It uses by default 16-bit sample depth