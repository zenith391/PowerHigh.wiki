### Button

Do you wanna make a button for your game? Here's a tutorial!

First you need to add a code before the main() method:

```java
Button hello = new Button();
```
After you did that you need to import: org.lggl.graphics.objects.Button;

Add in the init() method:
```java
hello.setSize(100, 70); //Setting size to the BUTTON
hello.setColor(Color.GREEN); // Setting a COLOR to OUR button

//Setting the position of the BUTTON

hello.setX(100);
hello.setY(100);

//Adding a ACTION when the button is clicked (it is using lambda expressions)

hello.addAction(() -> {
      System.out.println("Hello! I am a BUTTON! (With ACTION)"); // Of course you can ADVANCE the code	
   }
);

win.add(hello);
```
**IMPORTANT:** If you don't see your button, then you need to **SEE** that tutorial: [Using Components](https://github.com/zenith391/LGGL/wiki/Using-components)