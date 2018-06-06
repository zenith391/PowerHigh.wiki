## Viewport Managers

Viewport managers are used to stretch/center/etc., with them, calling `win.setViewport` is not necessary again in each update(), plus, ViewportManagers are more optimized (resizing viewport only if window resized), they can of course be created by extending `ViewportManager`class. With thems, only one method is needed for the viewport to automatically resize 👍 
    
