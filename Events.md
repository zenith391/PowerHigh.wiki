## Events (Keyboard, mouse, etc.)

Events allow to listen for keyboard and mouse
(and controllers if "" addon is enabled), they are listenable within 2 ways.

### Way 1: In update()
  
In the update() method, there is 2 classes you must know, Mouse and Keyboard.  
The Keyboard class, with it's isKeyDown() method (isKeyPressed() is deprecated)  
  
Here is an example inside update() for keyboard:

```java
import org.powerhigh.input.AbstractKeyboard;
import org.powerhigh.input.KeyCodes;

AbstractKeyboard k = win.getInput().getKeyboard();
if (k.isKeyDown(KeyCodes.KEY_G)) {
    System.out.println("Pressed G !");
}
```
  
And for Mouse:
```java
import org.powerhigh.input.Mouse;

if (Mouse.isPressed()) {
    System.out.println("Mouse pressed ! :D");
}
```

### Way 2: Inside a GameObject

Inside a GameObject, there is a re-definable method called onEvent(String, Object...), this method is cleaner to get events for UI components, but is still preferred to use Way 1 only for a player controller. Because for this way, it use a (can be disabled) focus system.

Here is for example a method that print in console "Hello you pressed me at {X}, {Y}" when pressed

```java

public void onEvent(String type, Object... args) {
    if (type.equals("mousePressed")) {
        int x = (int) args[0];
        int y = (int) args[1];
        System.out.println("Hello you pressed me at " + x + ", " + y);
    }
}
```
    
Here is a list of events:
    
**Mouse:**
- mousePressed  (int: x, int: y, int: button)
- mouseReleased (int: x, int: y, int: button)
- mouseClicked  (int: x, int: y, int: button)
- mouseDragged  (int: x, int: y, int: button)
- mouseMoved    (int: x, int: y)
    
**Keyboard:**
- keyPressed    (char: keyChar, int: keyCode)
- keyReleased   (char: keyChar, int: keyCode)
- keyTyped      (char: keyChar, int: keyCode)

[<< Using Game Objects |](https://github.com/zenith391/PowerHigh/wiki/Using-Game-Objects) [ Buttons >>](https://github.com/zenith391/PowerHigh/wiki/Buttons)