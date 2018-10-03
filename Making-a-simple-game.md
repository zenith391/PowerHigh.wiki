## Making your first game

## ***/!\ Warning! The wiki page is currently only for 0.9.6 or less. New examples in building.***

### 1. Build project

**W.I.P**

### 2. Make a new class

TestGame.java: (Note: win.show() is not required because it is called after init() method)
```java
import org.lggl.game.SimpleGame;
import org.lggl.graphics.Window;

public class TestGame extends SimpleGame {

  public static void main(String[] args) {
      new TestGame().start();
  }

  public void update(Window win, double delta) {
      
  }

  public void exit() {
    System.exit(0);
  }

  public void init(Window win) {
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

### 3. Test it!
_Result_  

!["Hello LGGL!" window (on Windows 10)](https://gamexmc.000webhostapp.com/misc/HelloLGGL.png)



[<< Home |](https://github.com/XIOTeam/LGGL/wiki)
[Using components >>](https://github.com/XIOTeam/LGGL/wiki/Using-components)
