**ONLY FOR < 0.9.7, no debug is printed on the renderer after**

Well how you can see, you can disable the PowerHigh Debugs using:

**IMPORTANT:** You must add that code in the main() method, before: new TestGame().start();
```java
SimpleGame.enableLaunchDebug = false;
```

If you would like to disable Lightning (renderer) debugs, in the init() method, do the following:
```java
((Lightning) win.getRenderer()).turnOffDebug();
```

**IMPORTANT:** This only works if the Renderer is Lightning, any other renderer must have a way to do this, even if currently the IRenderer interface don't use this method as default