## Making your first game

***/!\ Warning! This page is only valid for versions after or equals to 0.9.7.1***

### 1. Build project

### 2. Make a new class

```java
import org.powerhigh.game.AbstractGame;
import org.powerhigh.graphics.Interface;

public class TestGame extends AbstractGame {

  public static void main(String[] args) {
      new TestGame().start();
  }

  public ImplementationSettings getImplementationSettings() {
      return new ImplementationSettings(ImplementationSettings.Interface.SWING, ImplementationSettings.Audio.AWT);
  }

  public void update(Interface win, double delta) {
    
  }

  public void exit(Interface win) {
    System.exit(0);
  }

  public void init(Interface win) {
      win.setTitle("Hello PowerHigh!");
      win.setSize(640, 480);
      win.setResizable(true);
  }

}
```

_How it works ?_

By calling new TestGame().start(), the SimpleGame class will launch the game and call it's init() method
In the init() method we say the title will be "Hello PowerHigh!"
it will have a size of 640x480px
and the window will be resizable

After, the SimpleGame class call update() one time per frame. Meaning the update per seconds is set by the number of
frames per second.
SimpleGame class, before each updates, will check if the window has been closed and will then call one the
exit(Interface) method, where a game would usually do a shutdown sequence before closing completly.

ImplementationSettings says to what technology the game should use.
Each platforms is compatible with a set of technologies, here is the list

| Platform | Audio            | Interface      |
|:---------|:----------------:|---------------:|
| PC       | AWT / OpenAL     | SWING / JAVAFX / OPENGL |
| Android  | ANDROID / OpenAL | ANDROID        |

### 3. Test it!
_Result_  

!["Hello LGGL!" window (on Windows 10)](https://gamexmc.000webhostapp.com/misc/HelloLGGL.png)



[<< Home |](https://github.com/zenith391/PowerHigh/wiki/)
[Using Game Objects >>](https://github.com/zenith391/PowerHigh/wiki/Using-Game-Objects)
