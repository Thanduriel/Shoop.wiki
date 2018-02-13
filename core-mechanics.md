# Auto Balance:

## Möglichkeit 1: 
* Kraft wirkt immer entgegengesetz zur Gewichtskraft (Fg)
* F = x * Fg
* Da die Kraft senkrecht zur Gewichtskraft wirkt, entsteht keine Übersteuerung
* auf x wird eine sinuide Kurve gelegt, sodass es einen Punkt gibt, ab dem der Charakter nicht mehr aufgerichtet wird, sie * aber nie zu schwach wird
* Das Gewicht des Körpers sei deutlich geringer als das Gewicht des Rades, damit zu starke veränderung der Gravitation am boden vermieden wird

## Möglichkeit 2:
* Die Kraft wirkt immer senkrecht zur Körperachse, richtung Balancepunkt
* F = x * Ff (Fallkraft senkrecht zum Körperachse)
* Ff sollte ab 90° künstlich angepasst werden
* x sollte monoton abfallen (ev bis auf den anfang) sein und gegen y > 0 tangieren

Manuelle Balance Steuerung:

## Vorgaben:
* Spieler soll sich aus Liegen aufrichten und aus Stehen umkippen können
* Spieler soll sich in bestimmter Stellung halten können
* Spieler soll (die nicht zu komplizierte) möglichkeit haben, dass Schaf auf den Balancepunkt zu bringen
=> geringe Übersteuerung

## Ideen:
* Anpassung der wirkenden Kraft an den Winkel
  * konstant
  * Anpassbare Quadratische Kurve (bei kleinem Winkel angepasst um einen Impuls zuzulassen)
  * nicht angepasste Quadratische Kurve
* Impuls
  * Nach auslösen
  * optional nach auslösen
  * jederzeit durch seperaten Auslöser

# Jump

## Vorgaben:
- 

## Ideen:
* Sprung entsprechend der Schafachse
* Sprung braucht eine Weile um aufgebaut zu sein
  * linear
  * regressives Wachstum (damit Achse mit Aufladung übereinstimmt)
  * Aufladebalken als Darstellung
  * Indikator am Schaf als Darstellung
  * Dampfend
  * brennend
  * Sprungzwang ne Weile nach Aufladung
