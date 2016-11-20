# How to use it

In the code you will see 2 packages:

* dijkstra
* principal

The important one is **dijkstra** the main one is simply an example of operation and where the example is painted on the screen.

You really only care about dijkstra.

Download the complete code and run it from your IDE to see the result inside **principal** you can change parameters.

# What parameters you need

Inside **principal.java** you will see a comment where it looks like it is used in the example. The rest of the code in this file is to show you do not listen to it.

The point is that you install the package in your program. Then to make an instance you simply do ...

``` [Java]

Dijkstra Dij;
Dij = new Dijkstra (6, 1, facesX, facesY, obstacles);
Dij.create ();
```

Where...
* **6** is the X value of the target.
* **1** is the Y value of the target.
* **facesX** is the number of columns on the map.
* **facesY** is the number of rows on the map.
* **obstacles** is an array type int[][] where you must indicate with a 0 if that box is passable and a 1 if you can not pass through it.

It is instantiated, and **crear()** is executed where the array is generated with the values.

# What values ​​can we get from this class?

The class has several Gets where you will get the result and other data.

The most important is:
**getMapDi()** which returns an int [] [] with the values ​​of the distance to the target in each cell.

To get it ...

``` [Java]
Dij.getMapaDi ();
```


Then you can get, although they are the same values ​​as and ase passed as parameters:

**getObstacles()** the array with the obstacles that were introduced.

**getFacesX()** the width of the map already entered.

**getFacesY()** the height of the map that was already entered.


# To consider

Of course, if the target is in motion, the code must be generated in each *loop* of the game or whenever the target changes its position. If on the contrary the objective is static it can be generated outside the *loop* generating it only once.

It must be taken into account that we are talking about Tiles and not pixels.

It should also be noted that the boxes with obstacles will have a value of -1. Therefore the character has to look for the box with the lowest value but equal to or greater than 0.