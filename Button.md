### Button

Do you wanna make a button for your game? Here's a tutorial!

First you need to add a code before the main() method:

```java
Button hello = new Button();
```
After you did that you need to import: org.lggl.graphics.objects.Button;

Add in the init() method:
```java
win.add(hello); //To add the button to the WINDO
hello.setSize(100, 70); //Setting size to the BUTTON
hello.setColor(COLOR.Green); // Setting a COLOR to OUR button

//Setting the position of the BUTTON

hello.setX(100);
hello.setY(100);

//Adding a ACTION when the button is clicked

playButton.addAction(new Runnable() {

   @Override
   public void run() {	
      System.out.println("Hello! I am a BUTTON! (With ACTION)"); // Of course you can ADVANCE the code	
   }			
});
```
**IMPORTANT:** If you don't see your button, then you need to **SEE** that tutorial: [Using Components](https://github.com/zenith391/LGGL/wiki/Using-components)