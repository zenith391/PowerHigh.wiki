### FPS Text

You wanna do a **FPS TEXT** ? Well here's the tutorial how to do it!

You have to put this before the main() method and after import it:

```java
Text showFPS = new Text();
```

After you did that, put in init() method that code:

```java
win.add(showFPS);
showFPS.setColor(Color.YELLOW); //import java.awt.Color;
showFPS.setText("FPS: " + win.getFPS());
showFPS.setX(5);
showFPS.setY(15);
```

If you test this, it will show: FPS: 0

To make the text updating, write in the update() method:

```java
showFPS.setText("FPS: " + win.getFPS());
```

Done! If you test it, you will see the FPS Text is updating!