# Where do I download?
- Download a zip file either from this repository's Releases or from the Codea Talk forums. The name of the file should be something like "Unit.codea.zip".
- Alternatively, clone this repository and compress the `Unit.codea` folder into a zip file.
- Unit is composed entirely of several `.lua` files, so you can even just copy/paste Unit into your project if you want.

# How do I install?
- On your iOS/iPadOS device, open the zip file using Codea. It should appear as its own project in the app. If you want, you can long-press it and select "Make Template" to turn it into a template.
- If you use a template, your project is now ready to use Unit! For other projects, you can make Unit a dependency by selecting Unit from "Dependencies" in the "Do" menu of your project.
- If you are using Unit as a dependency, remember to add the corresponding Unit function to all of the global functions. These include:
  - `Unit.setup()` in the `setup()` function
  - `Unit.draw()` in the `draw()` function
  - `Unit.sizeChanged(width, height)` in the `sizeChanged(width, height)` function
  - `Unit.touched(touch)` in the `touched(touch)` function
  - `Unit.hover(gesture)` in the `hover(gesture)` function
  - `Unit.scroll(gesture)` in the `scroll(gesture)` function
  - `Unit.keyboard(key)` in the `keyboard(key)` function
- Note that only the global functions `setup()` and `draw()` are included by default in the default Codea template. You will need to add in the rest yourself.
- If any global functions are missing the corresponding Unit function, Unit will not be able to receive data from that global function. For example, if you are missing the `Unit.touched(touch)` function, Unit will not be able to respond to touch input.

# How do I use it?
- See the "Getting Started" tab on the sidebar.