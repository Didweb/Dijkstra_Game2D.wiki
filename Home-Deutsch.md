![Dijkstra_Game2D](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/logo_Dijkstra.png)

**Willkommen bei Dijkstra_Game2D Wiki!**

# Was ist Dijkstra_Game2D?
Es ist ein kleines Code ein spezielles Problem bei der Schaffung von Spielen zu lösen.

Gibt eine Karte, um Ihre Spielfiguren um anzuzeigen, welche der kürzeste Weg ist, einen bestimmten Punkt zu erreichen.

Es basiert auf der algorithmus [Algorithmus Dijkstra. -Wikipedia-] (https://de.wikipedia.org/wiki/Dijkstra-Algorithmus)


# Was sie tut.

Im Fall haben wir eine Karte in Kacheln aufgeteilt, und wissen, was uns den kürzesten Pfad angeben.
Der Code gibt ein Array mit einem Wert von jeder Kachel. Mit dieser Information, die wir den Charakter sagen können, wählen Sie den niedrigsten Wert der Auswahlboxen um sie herum.

![Ejemplo](https://github.com/Didweb/Dijkstra_Game2D/blob/master/recursos/opcion_1.png)

Im Beispielbild können Sie sehen, wie es beginnt die Nummerierung aus dem Ziel (*Banane*) zu erzeugen, das gesamte Board abdeckt. In Anbetracht der Orte, die Sie kann nicht gehen (*Wände, Gegenstände, usw.*). Das Zeichen (*Gorilla*) zu erreichen ihr Ziel nur unter den niedrigsten Werten wählen.


# Einschränkungen in dieser Version

In dieser Version können die Bewegungen werden nur seitlich, niemals diagonal.

Nicht bereit für Karten mit isometrischen Perspektive.

Wenn ich Zeit habe implementare ich diese Verbesserungen, oder wenn jemand ermutigt sie zu implementieren ... :grinsend: 