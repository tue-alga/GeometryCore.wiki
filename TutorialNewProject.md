# Tutorial: Getting started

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

### GeometryCore versions

Written using version: 1.0.0.
Last tested using version: 1.0.0.

### Overview

* [Step 1: creating a blank GUI](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#step-1-creating-a-blank-gui)
* [Step 2: loading in some polygons](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#step-2-loading-in-some-polygons)
* [Step 3: drawing polygons and default interaction](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#step-3-drawing-polygons-and-default-interaction)
* [Step 4: adding interaction](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#step-4-adding-interaction)
* [Step 5: exporting back to IPE](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#step-5-exporting-back-to-ipe)
* [Full code](https://github.com/tue-alga/GeometryCore/wiki/TutorialNewProject#full-code)

# Step 1: creating a blank GUI

### Defining the basic classes

We need to do three things: create a class deriving from `GeometryPanel` and a class deriving from `TabbedSidePanel`. Then, we link these together via a single central data class that handles data storage and events.

Let's call our draw panel `DrawPanel` (how original), the sidebar `SidePanel` (just to mix things up a bit) and our central storage / handler `Data`. Below are the three classes with void implementations for the necessary abstract functions in the base classes, and we construct the GUI classes within the `Data` class and passing them on to the GUI classes. This gives us the following basic classes.

```
package tutorials.gettingstarted;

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
package tutorials.gettingstarted;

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

You're now ready to run the program! You should see a somewhat boring screen pop up that has a large white rectangle (the draw panel, even if nothing is really drawn yet) and a gray sidebar (which is otherwise empty). Nothing to exciting yet, but you're now set to start adding functionality! The above code can be useful for any new project that you're wanting to start. But if you're here to learn a bit more about the basics of GeometryCore, keep reading!

# Step 2: loading in some polygons

One of the main objectives of GeometryCore is to easily load in geometric inputs from IPE. So, let's go ahead and make that a reality and get something on screen.

### Defining storage

We want to import some polygons. First, we add to our `Data` class, some storage for polygons. Let's just use a list! We add the following variable definition -- make sure to place this before the initialization of the `DrawPanel` and `SidePanel`! The reason to do is, is because initiating these may eventually rely on the rest of the data being initialized.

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

# Step 4: adding interaction

Let's see how we can now start manipulating polygons. We'll do two things here: adding the option to change the shape of the polygon. Specifically, we'll allow dragging vertices around, or inserting a new vertex somewhere by dragging from an edge. Everything works in world coordinates, but interactions make more sense in view coordinates. So, we'll learn a bit about converting them along the way.

### Dragging vertices

We start by declaring a variable in `DrawPanel` -- I'm storing it here since it is only useful for interactions done in the draw panel and of temporary use only.

```
    Vector drag = null;
```

Now, we'll need to implement three methods: what happens when we first press the mousebutton, what happens when the mouse moves while dragging, and finally on releasing the mousebutton, we clear the state. We override the three methods below with the following implementation. Note: `mousePress` is already overridden since it's abstract. The idea being that you'll usually want a draw panel where you may at least be able to click things, but dragging things around is perhaps not as crucial. With IDEs offering functionality to auto-complete missing abstract functions, you get a skeleton of basic interactions.

```
    @Override
    protected void mousePress(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (button == MouseEvent.BUTTON1) {
            double threshold = convertViewToWorld(4);
            drag = null;
            searchloop:
            for (Polygon P : data.polygons) {
                for (Vector v : P.vertices()) {
                    if (v.isApproximately(loc, threshold)) {
                        drag = v;
                        break searchloop;
                    }
                }
            }
            repaint();
        }
    }

    @Override
    protected void mouseDrag(Vector loc, Vector prevloc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (drag != null) {
            drag.set(loc);
            repaint();
        }
    }

    @Override
    protected void mouseRelease(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (drag != null) {
            drag = null;
            repaint();            
        }
    }
```

Each of these methods is provided with a location in world coordinates, the mouse button pressed (encoded following standard Java, so MouseEvent is the default `java.awt.event.MouseEvent` class (`BUTTON1` is the left mouse button), and any modifiers pressed during the event.

`mousePress` triggers on mouse button down, and we find a vertex that is near the vertex location. We want to find a nearby vertex, say, up to 4 pixels away. However, all our geometry is stored in world coordinates, whereas pixels are in our view. So, we convert the 4 pixels to a distance `threshold` in world coordinates. Then, we search for the first vertex of one of the polygons that is close enough to our clicked location, and we store that vertex in our `drag` variable. _To note, `isApproximately` tests whether the difference in x-coordinates and in y-coordinates does not exceed the given value; it does not actually compute the distance between the checked location._

`mouseDrag` triggers whenever the mouse moves while a button is pressed. So, all we need to do is update the `drag` vertex to a new position. Since we're working with objects, all we need to do is override its coordinates with those provided by `loc`.

`mouseRelease` triggers when the mouse button is released. We clear the temporary variable. 

At the end of each method, we call `repaint()` to make sure we see what we're doing. We can emphasize this a bit, by actually drawing the dragged vertex explicitly. After the current code in `drawScene()` we thus add the following: this draws a red dot with a radius of three pixels for the dragged vertex.

```
        if (drag != null) {
            setStroke(Color.red, 1, Dashing.SOLID);
            setPointStyle(PointStyle.CIRCLE_SOLID, 3);
            draw(drag);
        }
```

You should now be able to click & drag near vertices to modify their location. Give it a try! If you find clicking the vertices a bit fiddly, try increasing the threshold value in `mousePress()`.

### Adding vertices on edges

Let's spice things up a bit. What if we didn't click a vertex, but we did click an edge? Can we subdivide it, and start dragging a new vertex from there? Of course we can! Let's go ahead and do that. We add the following code in `mousePress()`, just before the `repaint()` at the end of the current code:

```
            if (drag == null) {
                searchedgeloop:
                for (Polygon P : data.polygons) {
                    for (int e = 0; e < P.edgeCount(); e++) {
                        LineSegment ls = P.edge(e);
                        if (ls.distanceTo(loc) <= threshold) {
                            P.addVertex(e+1, loc);
                            drag = loc;
                            break searchedgeloop;
                        }
                    }
                }
            }
```

If we didn't find a vertex, we go over all polygon edges and test whether it is close to the clicked location -- if so, we add the clicked location to the polygon and set that as the new `drag` vertex. This should already be functioning. Of course, it is a bit annoying to decide whether you're going to be adding a vertex, or inserting a new one (or just missing things completely). So, let's add a bit of code to show what we're about to do. 

First, add a variable that stories the geometry of the preview: we use `BaseGeometry` as we want to be able to show a vertex (`Vector`) or edge (`LineSegment`) depending on what we'd be doing if we now clicked the mouse button. We also add a `mouseMove()` override which triggers whenever the mouse moves without having a button down. We use very similar code to what we have in `mousePress`, but instead, we use our `preview` variable instead.

```
    BaseGeometry preview = null;
```

```
    @Override
    protected void mouseMove(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        double threshold = convertViewToWorld(4);
        preview = null;
        searchloop:
        for (Polygon P : data.polygons) {
            for (Vector v : P.vertices()) {
                if (v.isApproximately(loc, threshold)) {
                    preview = v;
                    break searchloop;
                }
            }
        }

        if (preview == null) {
            searchedgeloop:
            for (Polygon P : data.polygons) {
                for (int e = 0; e < P.edgeCount(); e++) {
                    LineSegment ls = P.edge(e);
                    if (ls.distanceTo(loc) <= threshold) {                       
                        preview = ls;
                        break searchedgeloop;
                    }
                }
            }
        }

        repaint();
    }
```

Add a line to `mousePress()` to set the `preview` back to `null` and add the following code to `drawScene()`:

```
        if (preview != null) {
            setStroke(Color.blue, 1.2, Dashing.SOLID);
            setPointStyle(PointStyle.CIRCLE_SOLID, 3);
            draw(preview);
        }
```

This renders the preview as a blue circle (for a vertex) or a slightly thicker blue line (for an edge). We're making it slightly thicker here as to avoid visual artifacts with the black edge that's already drawn. That's just easier than trying to avoid that one edge being drawn from that particular polygon.

You can now run the program and see what you're about to do before clicking!

# Step 5: exporting back to IPE

Now, let's try to get out modified polygons out of the program, and back into IPE.

### Writing to IPE

First, add the following function to our `Data` class.

```
    void copyIPE() {
        try (IPEWriter write = IPEWriter.clipboardWriter()) {
            
            write.initialize();            
            draw.render(write);
            
        } catch (IOException ex) {
            Logger.getLogger(Data.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
```

This looks far to simple, doesn't it? What we're doing here is leveraging the unified drawing interface that GeometryCore offers. It is implemented by `GeometryPanel` (from which we derived our draw panel), but also by `IPEWriter` which we are creating here. This allows us to simply reuse the `drawScene()` method we have already implemented. It doesn't apply any zooming or panning transformations while doing so, so we get it back in the same coordinates as we used in our initial IPE drawing that we copied from: both are in world coordinates. However, do note that it doesn't preserve the color, line thickness, etc., from your original IPE drawing as we lost these in parsing the input: though the information is available in `ReadItem`, it is beyond this tutorial to really use that.

### Hooking it up

Of course, we do need to make sure you can actually call this code. So we add a hotkey in `DrawPanel`, modifying the switch in `keyPress()` with this extra case:

```
            case KeyEvent.VK_C:
                data.copyIPE();
                break;
```

And we add another button in our `SidePanel`, by appending the following line in `addMyTab()`:

```
        tab.addButton("Copy IPE [c]", (e) -> data.copyIPE());
```

And that's it: you now wrote your own polygon editor (just in case you want to have a slightly different way of interacting with polygons than IPE offers...). But hopefully you got the main ideas of how you can get started with GeometryCore! For completeness, below is the full code.

# Full code

### Data.java
```
package tutorials.gettingstarted;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.logging.Level;
import java.util.logging.Logger;
import nl.tue.geometrycore.geometry.GeometryType;
import nl.tue.geometrycore.geometry.linear.Polygon;
import nl.tue.geometrycore.gui.GUIUtil;
import nl.tue.geometrycore.io.ReadItem;
import nl.tue.geometrycore.io.ipe.IPEReader;
import nl.tue.geometrycore.io.ipe.IPEWriter;
  
public class Data {
    
    public static void main(String[] args) {
        Data data = new Data();
        GUIUtil.makeMainFrame("Tutorial: Getting Started", data.draw, data.side);
    }
    
    // geometries to draw
    List<Polygon> polygons = new ArrayList();

    // keep these last
    DrawPanel draw = new DrawPanel(this);
    SidePanel side = new SidePanel(this);
    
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

    void copyIPE() {
        try (IPEWriter write = IPEWriter.clipboardWriter()) {
            
            write.initialize();            
            draw.render(write);
            
        } catch (IOException ex) {
            Logger.getLogger(Data.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
}
```

### DrawPanel.java
```
package tutorials.gettingstarted;

import java.awt.Color;
import java.awt.event.KeyEvent;
import java.awt.event.MouseEvent;
import nl.tue.geometrycore.geometry.BaseGeometry;
import nl.tue.geometrycore.geometry.Vector;
import nl.tue.geometrycore.geometry.linear.LineSegment;
import nl.tue.geometrycore.geometry.linear.Polygon;
import nl.tue.geometrycore.geometry.linear.Rectangle;
import nl.tue.geometrycore.geometryrendering.GeometryPanel;
import nl.tue.geometrycore.geometryrendering.glyphs.PointStyle;
import nl.tue.geometrycore.geometryrendering.styling.Dashing;
import nl.tue.geometrycore.geometryrendering.styling.Hashures;
import nl.tue.geometrycore.geometryrendering.styling.SizeMode;

public class DrawPanel extends GeometryPanel {

    private final Data data;
    Vector drag = null;
    BaseGeometry preview = null;

    public DrawPanel(Data data) {
        this.data = data;
    }

    @Override
    protected void drawScene() {
        setSizeMode(SizeMode.VIEW);
        setStroke(Color.black, 1, Dashing.SOLID);
        setFill(null, Hashures.SOLID);
        draw(data.polygons);

        if (drag != null) {
            setStroke(Color.red, 1, Dashing.SOLID);
            setPointStyle(PointStyle.CIRCLE_SOLID, 3);
            draw(drag);
        }

        if (preview != null) {
            setStroke(Color.blue, 1.2, Dashing.SOLID);
            setPointStyle(PointStyle.CIRCLE_SOLID, 3);
            draw(preview);
        }
    }

    @Override
    public Rectangle getBoundingRectangle() {
        return Rectangle.byBoundingBox(data.polygons);
    }

    @Override
    protected void mousePress(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (button == MouseEvent.BUTTON1) {
            double threshold = convertViewToWorld(4);
            drag = null;
            preview = null;
            searchloop:
            for (Polygon P : data.polygons) {
                for (Vector v : P.vertices()) {
                    if (v.isApproximately(loc, threshold)) {
                        drag = v;
                        break searchloop;
                    }
                }
            }

            if (drag == null) {
                searchedgeloop:
                for (Polygon P : data.polygons) {
                    for (int e = 0; e < P.edgeCount(); e++) {
                        LineSegment ls = P.edge(e);
                        if (ls.distanceTo(loc) <= threshold) {
                            P.addVertex(e + 1, loc);
                            drag = loc;
                            break searchedgeloop;
                        }
                    }
                }
            }

            repaint();
        }
    }

    @Override
    protected void mouseDrag(Vector loc, Vector prevloc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (drag != null) {
            drag.set(loc);
            repaint();
        }
    }

    @Override
    protected void mouseRelease(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        if (drag != null) {
            drag = null;
            repaint();
        }
    }

    @Override
    protected void mouseMove(Vector loc, int button, boolean ctrl, boolean shift, boolean alt) {
        double threshold = convertViewToWorld(4);
        preview = null;
        searchloop:
        for (Polygon P : data.polygons) {
            for (Vector v : P.vertices()) {
                if (v.isApproximately(loc, threshold)) {
                    preview = v;
                    break searchloop;
                }
            }
        }

        if (preview == null) {
            searchedgeloop:
            for (Polygon P : data.polygons) {
                for (int e = 0; e < P.edgeCount(); e++) {
                    LineSegment ls = P.edge(e);
                    if (ls.distanceTo(loc) <= threshold) {                       
                        preview = ls;
                        break searchedgeloop;
                    }
                }
            }
        }

        repaint();
    }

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

}
```

### SidePanel.java
```
package tutorials.gettingstarted;

import nl.tue.geometrycore.gui.sidepanel.SideTab;
import nl.tue.geometrycore.gui.sidepanel.TabbedSidePanel;

public class SidePanel extends TabbedSidePanel {

    private final Data data;

    public SidePanel(Data data) {
        this.data = data;
        addMyTab();
    }

    private void addMyTab() {
        SideTab tab = addTab("Tab");

        tab.addButton("Paste IPE [v]", (e) -> data.pasteIPE());
        tab.addButton("Copy IPE [c]", (e) -> data.copyIPE());
    }

}
```