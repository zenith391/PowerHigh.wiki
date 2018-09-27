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

## Adding a `Sprite`

First of all, you should have a texture:
```java
Texture tex = TextureLoader.getTexture(new File("MyImage.png"));
```
The image must be placed at project root (not "src"),example on eclipse below  
![Eclipse Example](https://gamexmc.000webhostapp.com/misc/Example2.PNG)  
And just make a new Sprite with the Texture as argument.
Example:

```java
Texture tex = TextureLoader.getTexture(new File("MyImage.png"));
Sprite sprite = new Sprite(tex);
```
And of course, don't forget the win.add

If you did all correctly you should get (Note: the result uses the SizedViewport, you can find it here: [Viewport Managers](https://github.com/DigitalSnakeSoftware/PowerHigh/wiki/Viewport-Managers) ):  
![Result on Windows10](https://gamexmc.000webhostapp.com/misc/Example1.PNG)
  
[<< Making a simple game | ](https://github.com/XIOTeam/LGGL/wiki/Making-a-simple-game)
[Events (Keyboard, mouse, etc.) >>](https://github.com/zenith391/LGGL/wiki/Events)