![Dijkstra_Game2D](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/logo_Dijkstra.png)

**Bienvenidos a Dijkstra_Game2D wiki!**

# Qué es Dijkstra_Game2D?
Es un pequeño código para solucionar un problema concreto en la creación de juegos.

Devuelve un mapa para indicar a tus personajes del juego cual es el camino más corto para llegar a  un punto concreto.

Esta basado en al alogartimo  [Alogaritmo de Dijkstra. -Wikipedia- ](https://es.wikipedia.org/wiki/Algoritmo_de_Dijkstra)


# Qué hace.

En el caso de que tengamos un mapa dividido en Tiles, y precisemos saber cuales es el camino más corto. 
El código nos devuelve un array con el un valor de cada Tile. Con esta información podremos decirle al personaje que elija el valor más bajo de las casillas que se encuentran de su alrededor.

![Ejemplo](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/opcion_1.png)

En la imagen de ejemplo se puede ver como empieza a generar la numeración desde el objetivo ( *el plátano* ), cubriendo todo el tablero. Teniendo en cuenta los lugares que no se puede caminar ( *paredes, objetos, etc* ). El personaje ( *el gorila* ) para llegar a su objetivo solo debe elegir entre los valores más bajos.


# Limitaciones en esta versión

En esta versión los movimientos solo pueden ser laterales, nunca en diagonal. 

No esta preparado para mapas con perspectiva isométrica.

Si tengo tiempo lo implementare estas mejoras, o bien si alguien se anima a implementarlas ... :grinning: 