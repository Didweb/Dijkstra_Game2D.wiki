# Cómo usarlo

En el código veras 2 paquetes:

* dijkstra
* principal

El importante es **dijkstra** el principal simplemente es un ejemplo de funcionamiento y donde se pinta el ejemplo en pantalla.

Realmente solo te interesa **dijkstra**.

Descarga el código completo y ejecútalo desde tu IDE para ver el resultado dentro de **principal** podrás cambiar parámetros.

# Qué parámetros necesita

Dentro de **principal.java** veras un comentario donde se ve como se utiliza en el ejemplo. El resto de código de este archivo es para mostrarlo no le hagas caso.

La cuestión es que te instales el paquete en tu programa. Luego para hacer una instancia debes hacer simplemente...

```[java]

Dijkstra Dij;
Dij = new Dijkstra(6, 1, facesX, facesY, obstacles);
Dij.crear();

```

Donde...
* **6** es el valor X del objetivo.
* **1** es el valor Y del objetivo.
* **facesX** es el número de columnas del mapa.
* **facesY** es el número de filas del mapa.
* **obstacles** es un array tipo int[][] donde deberás indicar con un 0 si esa casilla es transitable y un 1 si no se puede pasar por ella.

Se instancia, y se ejecuta crear() donde se genera el array con los valores.

# Qué valores podemos obtener de esta clase.

La clase tiene varios Gets por donde obtendrás el resultado y otros datos.

El más importante es : 
**getMapaDi()** el cual devuelve un int[][] con los valores de la distncai hacia el objetivo en cada casilla.

Para obtenerlo ...

```[java]
Dij.getMapaDi();
```


Luego puedes obtener, aunque son los mismos valores que y ase pasaron como parámetros:

**getObstaculos()** el array con los obstáculos que se introdujeron.

**getFacesX()** el ancho del mapa que ya se introdujo.

**getFacesY()** el alto del mapa que ya se introdujo.


# A tener en cuenta

Cómo es lógico si el objetivo esta en movimiento se ha de generar el código en cada *loop* del juego o bien cada vez que el objetivo cambie de posición. Si por lo contrario el objetivo es estático se puede generar fuera de el *loop* generandolo una única vez.

Se ha de tener en cuenta que hablamos de Tiles y no de pixeles.

También se ha de tener en cuenta que las casillas con obstáculos tendrán un valor -1. Por lo tanto el personaje ha de buscar la casilla con el valor más bajo pero igual o mayor que 0.