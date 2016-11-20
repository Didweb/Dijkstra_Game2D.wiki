# Wie zu verwenden

Im Code sehen Sie zwei Pakete:

* dijkstra
* Haupt

Der  **Dijkstra** wichtig ist die Haupt einfach ein Beispiel für den Betrieb und wo das beispielsweise auf dem Bildschirm gezeichnet wird.

Sie wirklich daran interessiert nur **Dijkstra** .

Laden Sie die komplette Code und führen Sie es von Ihrem IDE das Ergebnis im **Principal** zu sehen Sie können die Parameter ändern.

# Was Parameter müssen

Innerhalb **principal.java ** erhalten Sie einen Kommentar zu sehen, die wie im Beispiel verwendet wird. Der andere Code in dieser Datei ist nicht zu ihm zu zeigen, zu hören.

Der Punkt ist, dass Sie das Paket auf Ihrem Programm installieren. Dann auf eine Instanz sollten Sie tun, nur ...

```[Java]

Dijkstra Dij;
Dij = new Dijkstra (6, 1, facesX, facesY, obstaobstaclesules);
Dij.crear ();

```

Wo ...
* **6** X wird der Zielwert.
* **1** ist der Wert und Zweck.
* **FacesX**  ist die Anzahl der Spalten in der Karte.
* **FacesY**  ist die Anzahl der Reihen in der Karte.
* **obstacles**  ist ein Typ int [Array] [], wo Sie 0, wenn das Feld passierbar ist und eine 1, wenn es durch sie nicht gehen kann angeben.

Es wird instanziiert und läuft **crear()**, wobei das Array mit den Werten erzeugt.

# Welche Werte können wir aus dieser Klasse zu bekommen.

Die Klasse hat mehrere Ruft wo Sie die Ergebnisse und andere Daten.

Das wichtigste ist:
**getMapaDi()**, die einen  zurückgibt int[][] mit Werten distncai auf das Ziel in jedem Kasten.

Um ...

```[Java]
Dij.getMapaDi ();
```


Dann können Sie bekommen, obwohl sie die gleichen Werte übergeben als Parameter und broil sind:

 **getObstaculos()** Das Array mit den Hindernissen, die eingeführt wurden.

 **getFacesX()** Kartenbreite bereits eingeführt.

 **getFacesY()** hohe Karte bereits eingeführt.


# Hinweis

Wie ist es logisch, wenn das Ziel in Bewegungscode in jedem Spiel *Schleife* generieren müssen oder jede Zeitposition das Ziel ändert. Wenn im Gegenteil das Ziel statisch ist, kann außerhalb der Schleife erzeugt werden  es einmal erzeugt wird.

Es ist daran zu erinnern, dass wir über Fliesen und nicht Pixel sprechen.

Es muss auch bedenken, dass die Boxen mit Hindernissen einen Wert von -1 haben. So hat der Charakter die Box mit dem niedrigsten Wert zu finden, aber gleich oder größer als 0 ist.