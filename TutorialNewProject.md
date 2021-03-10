# Tutorial 1: Getting started

We're going to be creating a small program in which you can paste in polygons from IPE, modify the polygons, and then copy it back to IPE again.

### Prior knowledge

To complete this tutorial, you are assumed...
* to have experience programming in Java
* to have created a new java project in your favorite IDE, and linked it to the GeometryCore code or compiled JAR file
* to have [IPE](http://ipe.otfried.org/) installed and understand how to draw a polygon in it

### Learning objectives

In this tutorial, you will learn...
* to set up a new project with a GUI consisting of a draw panel and a sidebar
* to import and export geometry from and to IPE
* to work with the default interactions of a draw panel
* to implement simple interactions

# Step 1: creating a blank GUI

### Defining the basic classes

We need to do three things: create a class deriving from `GeometryPanel` and a class deriving from `TabbedSidePanel`. Then, we link these together via a single central data class that handles data storage and events.

Let's call our draw panel `DrawPanel` (how original), the sidebar `SidePanel` (just to mix things up a bit) and our central storage / handler `Data`. Below are the three classes with void implementations for the necessary abstract functions in the base classes, and we construct the GUI classes within the `Data` class and passing them on to the GUI classes. This gives us the following basic classes.

```
package gc.tutorials.gettingstarted;

import nl.tue.geometrycore.geometry.Vector;
import nl.tue.geometrycore.geometry.linear.Rectangle;
import nl.tue.geometrycore.geometryrendering.GeometryPanel;

public class DrawPanel extends GeometryPanel {

    private final Data data;

    public DrawPanel(Data data) {
        this.data = data;
    }

    @Override
    protected void drawScene() {

    }

    @Override
    public Rectangle getBoundingRectangle() {
        return null;
    }

    @Override
    protected void mousePress(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {

    }

    @Override
    protected void keyPress(int keycode, boolean ctrl, boolean shift, boolean alt) {

    }
}
```

```
package gc.tutorials.gettingstarted;

import nl.tue.geometrycore.gui.sidepanel.SideTab;
import nl.tue.geometrycore.gui.sidepanel.TabbedSidePanel;

public class SidePanel extends TabbedSidePanel {

    private final Data data;

    public SidePanel(Data data) {
        this.data = data;
    }

}
```

```
package tutorials.gettingstarted;

public class Data {
    
    // keep these last!
    DrawPanel draw = new DrawPanel(this);
    SidePanel side = new SidePanel(this);
    
}
```

### Starting the program

Now, all we need is to create the basic `JFrame` that contains the GUI elements and start the program. To do so, we're going write a `main()` function that uses `GUIUtils` to start the program. We add the following piece of code (anywhere, supposedly, but to limit the number of files, let's add it to `Data`):

```
    public static void main(String[] args) {
        Data data = new Data();
        GUIUtil.makeMainFrame("Tutorial: Getting Started", data.draw, data.side);
    }
```

This code creates the central handler which in turn instantiates a draw panel and a sidebar. Then, we create a standard window with the given title, based on the draw panel and sidebar that we just created, and automatically runs the program. 
_TIP: if you don't want to have a sidebar (yet), you can just set it to `null` instead._

You're now ready to run the program! You should see a somewhat boring screen pop up that has a large white rectangle (the draw panel, even if nothing is really drawn yet) and a gray sidebar (which is otherwise empty). Nothing to exciting yet, but you're now set to start adding functionality!

# Step 2: loading in some polygons

### Defining storage

Let's now get something on screen. We want to import some polygons. First, we add to our `Data` class, some storage for polygons. Let's just use a list! We add the following variable definition -- make sure to place this before the initialization of the `DrawPanel` and `SidePanel`! The reason to do is, is because initiating these may eventually rely on the rest of the data being initialized.

``` 
    // geometries to draw
    List<Polygon> geometries = new ArrayList();
```

Be sure to also add ```import nl.tue.geometrycore.geometry.linear.Polygon;``` at the top of the file -- many IDEs may be able to auto-resolve this for you. Various classes are added during this tutorial. We assume you have an auto-resolve option to help you locate these. Some names are not generally unique with Java standard libraries (such as `Polygon`). So, make sure you always use the ones starting with `nl.tue.geometrycore` if available, unless indicated otherwise.

### Reading the clipboard

Then, we write a function in this class that reads the current clipboard (which you hopefully copied the IPE editor) and see if we can find any polygons. We add the following code in `Data`

```
    void pasteIPE() {
        try (IPEReader read = IPEReader.clipboardReader()) {
            List<ReadItem> items = read.read();
            for (ReadItem i : items) {
                if (i.getGeometry().getGeometryType() == GeometryType.POLYGON) {
                    polygons.add((Polygon) i.toGeometry());
                }
            }
            draw.zoomToFit();
        } catch (IOException ex) {
            Logger.getLogger(Data.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
```

So, how does this code work? We create an `IPEReader` that is to read from clipboard. Note that all readers implement the `AutoCloseable` interface native to Java and thus try-catch structure ensures that the reader is closed at the end. We parse the information in the clipboard to a list of items: `ReadItem` has a reference to the geometric shape, as well as other information such as colors and line thicknesses. We're going to be ignoring this other information here.

We then go through the items looking for polygons. Note geometries all derive from `BaseGeometry` -- we don't know whether we're actually reading polygons or other things. But we can ask for its type using `getGeometryType()`. We can also simply use the Java `instanceof Polygon`. However, the underlying `enum` makes code that needs to handle various geometries a bit nicer to read, as you can use a `switch` statement. In any case, if it is indeed a polygon, we add it to our newly created list.

Finally, we notify the draw panel that something changed and it should repaint (using the rendering code we'll write in the next step).

### Adding a hotkey

The final step is now to add some functionality to actually invoke the `pasteIPE()` function. We add a hotkey in the draw panel by modifying the `keyPress()` function.

```
    @Override
    protected void keyPress(int keycode, boolean ctrl, boolean shift, boolean alt) {
        switch (keycode) {
            case KeyEvent.VK_V:
                data.pasteIPE();
                break;
            case KeyEvent.VK_C:
                data.copyIPE();
                break;
        }
    }
```

The keycodes that this function provides you are simply the default Java keycodes. So, be sure to import `java.awt.event.KeyEvent`. Let's put it in a `switch` such that its easy to add other hotkeys later. All this code needs to do, is invoke `pasteIPE()` to read the clipboard contents and repaint.

# Step 3: drawing polygons and default interaction

### Drawing the polygons

We now need to tell our draw panel to actually draw the polygons in memory. So, we modify `drawScene()` in `DrawPanel`:

```
    @Override
    protected void drawScene() {
        setSizeMode(SideMode.VIEW);
        setStroke(Color.black, 1, Dashing.SOLID);
        setFill(null, Hashures.SOLID);
        draw(data.polygons);
    }
```

Drawing happens in _world coordinates_, that is, in whatever coordinates you happen to have stored your geometry in. You don't have to worry about zooming and panning, etc. But, things like line thickness, we may want to specify in _view coordinates_ (that is, in number of pixels). That way, the lines stay equally thick visually when we zoom in or out. To indicate this, we use `setSizeMode()`. If we would set it to `WORLD` instead, line thickness would be rendered also in world coordinates. That is, the line thickness would be equally thick with respect to the size of the polygon, but this makes the lines narrower or thicker as we zoom out or in. This applies to other parameters of the drawer as well (mark sizes, arrow heads, etc), but this is beyond the scope of this first tutorial.

Now, we tell the renderer how to draw our polygon, by specifying a stroke color, thickness and pattern, as well as a fill color and pattern. We draw it with 1-pixel thick solid black lines, and do not fill the polygon (`null` color). 

Finally, we draw all the polygons in the list.

### Zooming to fit and other default interactions

You can now run the program. If you hit "v" (you may need to click the draw panel once, to give it focus), after having copied some polygons that you drew in IPE, you should see them on screen.

... somewhere, hopefully. We called `zoomToFit()` -- that suggests that it should update the view to nicely fit the data, shouldn't it? That would be kind of helpful, otherwise we could have just called `repaint()` instead. It should, but we haven't told the drawpanel just yet how it should determine the bounding box.So, we modify the function `getBoundingRectangle()` in `DrawPanel`. We use the following code to construct the bounding box of the polygons in memory:

```
    @Override
    public Rectangle getBoundingRectangle() {
        return Rectangle.byBoundingBox(data.polygons);
    }
```

If you try again, it should now work as you may have expected. In addition to the hotkey "v", there is some default interaction defined in the `GeometryPanel`.
* Spacebar: calls `zoomToFit()`. If you also hold shift, it clears any zooming and panning done.
* Right-mouse button dragging: pans the view
* Scroll-wheel: zooms in and out centered on your current mouse location
* Middle-mouse button dragging: define an area to zoom into.

### Adding a button in the sidebar

As a last point, let's actually start our sidebar, by adding a button that also invokes the paste functionality, and remind us of the hotkey. To do so, we add a new function to `SidePanel`, which we immediately call from the constructor.

```
    public SidePanel(Data data) {
        this.data = data;
        addMyTab();
    }

    private void addMyTab() {
        SideTab tab = addTab("Tab");

        tab.addButton("Paste IPE [v]", (e) -> data.pasteIPE());
    }
```

We add a tab with label "Tab" (yes, excellent naming!). To this `SideTab` object, we can now add GUI elements. 

For now, we just add a simple button with label "Paste IPE [v]". The lambda expression is called when the button is pressed (`e` is the standard Java `ActionEvent`, but typically, this can be ignored). 

You can safely pass `null`, but that would create a button that doesn't do anything. Seems somewhat pointless. The function also returns the `JButton` object in case you want to do more custom things -- but the entire point is that you don't have to worry about specific handlers, layout, etc. Fully exploring the functionality here is beyond the tutorial, but in the next steps we'll see at least some other functionality as well as we add some more interaction.

# Step 3: adding interaction

_Under development_

# Step 4: exporting back to IPE

_Under development_