## Using components (GameObject)

GameObject is the vital class of a game, it represent an entity (monster, player), an image, an intro, a video, etc. and much more

Let's add a rectangle to our test game:

New Imports:
```java
import org.lggl.graphics.objects.Rectangle;
import java.awt.Color;
```

At the end of init()
```java
Rectangle rect = new Rectangle(100, 100, 100, 100, Color.YELLOW);
win.add(rect);
```

And we need something new in the update() method to show the rectangle:

```java
win.setViewport(0, 0, win.getWidth(), win.getHeight());
```

Here is the result:

![Result on Windows10](https://gamexmc.000webhostapp.com/misc/HelloLGGL2.PNG)

_How it work ?_

We create a new rectangle called "rect", at position 100, 100 and with a size of 100x100px
then it is added to the window container.
win.setViewport(...) is used to change what the users can view. We added this to not render invisible objects on screen.

[<< Making a simple game | ](https://github.com/XIOTeam/LGGL/wiki/Making-a-simple-game)
[Events (Keyboard, mouse, etc.) >>](https://github.com/zenith391/LGGL/wiki/Events)