## Events (Keyboard, mouse, etc.)

Events allow to listen for keyboard and mouse
(and controllers if "" addon is enabled), they are listenable within 2 ways.

### Way 1: In update()
  
In the update() method, there is 2 classes you must know, Mouse and Keyboard.  
The Keyboard class, with it's isKeyDown() method (isKeyPressed() is deprecated)  
  
Here is an example inside update() for keyboard:

```java
import org.lggl.input.Keyboard;

Keyboard k = win.getKeyboard();
if (k.isKeyDown(Keyboard.KEY_G)) {
    System.out.println("Pressed G !");
}
```
  
And for Mouse:
```java
import org.lggl.input.Mouse;

```