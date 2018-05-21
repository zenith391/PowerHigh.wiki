## Making your first game

1. Build project

**W.I.P**

2. Make a new class

TestGame.java: (Note: win.show() is not required because it is called after init() method)
```java
import org.lggl.game.SimpleGame;
import org.lggl.graphics.Window;

public class TestGame extends SimpleGame {
  public static void main(String[] args) {
    new TestGame().start()
  }

  public void update(Window win) {
    if (win.isClosed()) {
      System.exit(0)
    }
  }

  public void init(Window win) {
    win.setTitle("Hello LGGL!")
    win.setSize(620, 480)
    win.setResizable(true)
  }

}
```

2. Test it!

Result on Windows 10:
!["Hello LGGL!" window (on Windows 10)](https://gamexmc.000webhostapp.com/misc/HelloLGGL.png)

