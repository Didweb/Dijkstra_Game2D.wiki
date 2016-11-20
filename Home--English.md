![Dijkstra_Game2D](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/logo_Dijkstra.png)

**Welcome to Dijkstra_Game2D wiki!**

# What is Dijkstra_Game2D?
It is a small code to solve a specific problem in the creation of games.

Return a map to tell your characters in the game which is the shortest way to get to a specific point.

It is based on allogarithm [Dijkstra allogarithm. -Wikipedia-] (https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)


# That makes.

In case we have a map divided in Tiles, and we need to know which is the shortest path.
The code returns an array with the value of each Tile. With this information we can tell the character to choose the lowest value of the boxes that are around him.

![Ejemplo](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/opcion_1.png)

In the example image you can see how it starts to generate the numbering from the target (*the banana*), covering the entire board. Taking into account places you can not walk (*walls, objects, etc.*). The character (*the gorilla*) to reach his goal should only choose between the lowest values.


# Limitations on this version

In this version the movements can only be lateral, never diagonal.

Not ready for maps with isometric perspective.

If I have time I will implement these improvements, or if someone is encouraged to implement them ... :grinning: