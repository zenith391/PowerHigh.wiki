## Making your first game

***/!\ Warning! This page is only valid for versions after or equals to 0.9.7.1***

### 1. Build project

### 2. Make a new class

```java
import org.powerhigh.game.SimpleGame;
import org.powerhigh.graphics.Interface;

public class TestGame extends SimpleGame {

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
      win.setTitle("Hello LGGL!");
      win.setSize(620, 480);
      win.setResizable(true);
  }

}
```

_How it works ?_

By calling new TestGame().start(), the SimpleGame class will launch the game and call it's init() method
In the init() method we say the title will be "Hello LGGL!"
it will have a size of 620x480px
and the window will be resizable

After, the SimpleGame class call update() 60 times a second.
The update method asks if window is closed, and stop game if yes

ImplementationSettings says to what technology the game should use.
Each platforms is compatible with a set of technologies, here is the list
```
+-------+-----------+-------------------------------------------------+
| Platform |   Audio   |                Interface                     |
|          |           |                                              |
|   PC     | AWT       |    SWING   (AWT can be used with OPENGL)     |
|          | OPENAL    |    OPENGL  (OpenAL can be used with SWING)   |
|          |           |                                              |
| Android  | ANDROID   |    ANDROID                                   |
|          | OPENAL    |                                              |
|+--------+-----------+-----------------------------------------------+
```

### 3. Test it!
_Result_  

!["Hello LGGL!" window (on Windows 10)](https://gamexmc.000webhostapp.com/misc/HelloLGGL.png)



[<< Home |](https://github.com/XIOTeam/LGGL/wiki)
[Using components >>](https://github.com/XIOTeam/LGGL/wiki/Using-components)
