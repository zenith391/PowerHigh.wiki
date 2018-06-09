## Custom GameObjects

Extending GameObjects allow you to make an entity system (players, monsters), items, GUI, etc.

### 1. Test Object
For example, here is a TestObject drawing a red circle:

```java
package org.mygame;

import org.lggl.graphics.objects.GameObject;
import org.lggl.graphics.Window;

import java.awt.Graphics;
import java.awt.Color;

public class TestObject extends GameObject {
  public void paint(Graphics g, Window source) {
    g.setColor(Color.red);
    g.fillOval(x, y, width, height);
  }
}
```

You might want to make it draw an item, for example by using other Graphics methods, like g.drawImage(...)
[or many more..](https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html)

if you want [more methods](https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics2D.html), you can cast Graphics to Graphics2D as following:

```java
Graphics2D g2d = (Graphics2D) g;
```

### 2. An Item ?

First, to show an image, your item must extends the "Sprite" class

```java
public class Item extends Sprite {
    public Item() {
        try {
            super(TextureLoader.getTexture(new File("sword.png")));
            setWidth(64);
            setHeight(64);
        } catch (Exception e) {
            super();
        }
    }
}