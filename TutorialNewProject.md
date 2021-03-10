# Tutorial 1: Getting started

### Prior knowledge

To complete this tutorial, you are assumed...
* to have experience programming in Java
* to have created a new java project in your favorite IDE, and linked it to the GeometryCore code or compiled JAR file.

### Learning objectives

In this tutorial, you will learn...
* to set up a new project with a GUI consisting of a draw panel and a sidebar
* to import and export geometry from and to IPE
* to work with the default interactions of a draw panel
* to implement simple interactions

## First step: creating a blank GUI

We need to do three things: create a class deriving from `GeometryPanel` and a class deriving from `TabbedSidePanel`. Then, we link these together via a single central `Data` class that handles data storage and events.

Let's call our draw panel DrawPanel (how original). This gives us the following basic class.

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