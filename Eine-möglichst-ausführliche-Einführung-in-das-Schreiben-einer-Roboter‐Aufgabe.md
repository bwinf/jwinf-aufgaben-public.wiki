Im folgenden Dokument wird sowohl auf den Aufbau der einzelnen Dateien eingegangen, als auch die konkreten Eigenschaften der  `blocklyRobot_lib-1.1.js`. 

# Erstellen einer Aufgabe
Eine Aufgabe besteht immer aus einer `index.html` und einer `task.js`
 
Einen eher ausführlichen, beispielhaften Aufbau einer `index.html` und einer `task.js` kann man gut an den [Beispieldateien](https://github.com/bwinf/jwinf-aufgaben-public/tree/main/beispiel) sehen.

## index.html
In dieser Datei werden hauptsächlich zwei Dinge getan:
- Es werden die benötigten Bibliotheken importiert
- Es wird der Aufgabentext formuliert.

Die Zeile `<img src="icon.png" style="display:none" />` muss bei Roboter-Aufgaben immer stehen. Die Bildquellen werden unter der Überschrift `<h1>...<\h1>` definiert. 

## task.js
In dieser Datei wird die Funktionalität der Aufgabe definiert.
- Welche Bausteine stehen zur Verfügung
- Was sind die Erfolgsbedingungen
- Wie sind die einzelnen Versionen aufgebaut


# Roboteraufgaben
Verschiedene Aufgabentypen werden über `contextTypes` definiert. Jeder Typ kommt mit einem eigenen Design und eigenen Übersetzungen. 
So wird zum Beispiel je nach Kontext einmal der Baustein `onObject` mit `auf Murmel` und einmal mit `auf Buch` übersetzt.
Ebenso ist der Roboter je nach Kontext ein anderer. Dabei lassen sich die Roboter in zwei Kategorien unterteilen:

## Der Roboter 
Es gibt zwei verschiedene Roboteransichten.
*<span style="color:#5dbb63">Die Roboter heißen in der `task.js` immer `robot`</span>*
Für alle Roboter stehen die Sensoren
| Bausteinname       | Bild                                                     |
| ------------------ |:-------------------------------------------------------- |
|row|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/row.svg)|
|col|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/col.svg)|

zur Verfügung. Die Nummerierung der Zeilen und Spalten kann in der `task.js` mit `showLabels: true,` aktiviert werden.

### Seitliche Perspektive

![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/yellow_robot.png)

Man schaut von vorne oder von der Seite auf den Roboter. Der Roboter kann geradeaus laufen und sich drehen. Es müssen also die Bausteine 
| Bausteinname       | Bild                                                     |
| ------------------ |:-------------------------------------------------------- |
|forward|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/gehevorw%C3%A4rts.svg)|
|backwards|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/geher%C3%BCckw%C3%A4rts.svg)|
|turnAround|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/turnAround.svg)|
|left|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/drehenachlinks.svg)|
|right|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/drehenachrechts.svg)|

verwendet werden. Weiterhin haben alle diese Roboter Sensoren für Hindernisse. Wenn diese Bausteine in einem Kontext anders übersetzt sind, dann wird dies weiter unten ergänzt. Diese Sensoren ergeben natürlich nur Sinn in Kontexten, in denen es Hindernisse gibt.
| Bausteinname       | Bild                                                     |
| ------------------ |:-------------------------------------------------------- |
|obstacleInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleInFront.svg)|
|obstacleRight|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleLeft.svg)|
|obstacleLeft|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleRight.svg)|

Wenn dieser Roboter für eine Version auf ein Feld gestellt wird, kann mit `dir: 0` eine Blickrichtung definiert werden. Mit `0` schaut er zum Beispiel bei Start nach rechts.

### Vogelperspektive: 

![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/blue_robot.png)

Man schaut von oben auf den Roboter. Dieser kann nach rechts, links, oben und unten laufen. Es müssen also die Bausteine
| Bausteinname       | Bild                                                     |
| ------------------ |:-------------------------------------------------------- |
|east|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/geheRechts.svg) |
|west|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/geheLinks.svg)|
|north|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/geheOben.svg) |
|south|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/geheUnten.svg)|

verwendet werden. Weiterhin haben alle diese Roboter Sensoren für Hindernisse (nur sinnvoll in Kontexten, wo es Hindernisse gibt) und die Gitterkante. Wenn diese Bausteine in einem Kontext anders übersetzt sind, dann wird dies weiter unten ergänzt. 
| Bausteinname       | Bild                                                     |
| ------------------ |:-------------------------------------------------------- |
|gridEdgeNorth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/GridEdgeNorth.svg) |
|gridEdgeSouth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/GridEdgeSouth.svg) |
|gridEdgeEast|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/GridEdgeEast.svg) |
|gridEdgeWest|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/GridEdgeWest.svg) |
|obstacleEast|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleEast.svg) |
|obstacleWest|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleWest.svg) |
|obstacleNorth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstaceNorth.svg) |
|obstacleSouth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/ObstacleSouth.svg) |

Für diesen Roboter darf **keine** `dir` definiert werden, da er sonst beim Navigieren verschwinden würde. Die Beschriftung der Himmelsrichtungen kann in der `task.js` mit `showCardinals: true,` aktiviert werden.

## Objekte und Container

Es wird nicht zwischen Murmeln, Büchern, Farben etc. im Detail unterschieden, sondern es sind alles Objekte mit unterschiedlichen Eigenschaften. So gibt es `dropObject` (und `withdrawObject` als äquivalent). Je nach Kontext, ist das Objekt dann eine Blume, ein Buch, Farbe, oder etwas, was vorher aufgehoben wurde. Um zu detektieren, ob der Roboter auf einem Objekt steht, muss `onObject` genutzt werden.

Einige Objekte können außerhalb von Containern abgelegt werden, aber der Standard ist, dass sie in Container sortiert werden müssen. Zum Detektieren von Containern steht der Baustein `onContainer` zur Verfügung.

## Plattformen
![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/shelf.png)

Plattformen können mit `dropPlatformInFront` und `dropPlatformAbove` selbst konstruiert werden.
Mit `platformAbove` und `platformInFront` kann getestet werden, wo sich eine Plattform befindet.

Es gibt den Baustein `jump`. Der Roboter kann also nur nach oben, nicht nach unten springen. Um von einer Plattform herunter zu kommen kann einfach gefahren werden. Es kann maximal eine Ebene tiefer gefahren werden, sonst würde der Roboter kaputt gehen. Die Plattformen müssen also entsprechend überlappend gebaut sein. 

Die Blöcke `left` und `right` sind für Plattformen-Aufgaben nicht sinnvoll, da der Roboter nicht "abheben" kann.
Dies wird über `hasGravity: [true,false]` in der `task.js` gesetzt bzw. automatisch über den Kontext.

## Parameter
![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/island.png)
![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/net.png)

Für die Aufgabentypen `fishing`, `packages` und `veterinary` stehen Objekte und Container mit Parametern zur Verfügung. Dies kann man sich vorstellen, als dass an einer Stelle mehrere Objekte liegen können und ein Container eine genau vorgeschriebene Anzahl an Objekten verlangt.
Bei diesen Aufgabentypen dürfen die Objekte am Ende normalerweise auch außerhalb der Container zu finden sein. Wichtig ist, dass alle Container die vorgegebene Anzahl Objekte erhalten haben.

Die Objekte und Container müssen über die `initItems` einer Aufgabe jeweils initialisiert werden. So kann das zum Beispiel aussehen:

```
// 5 sind Fisch-Objekte und 6 sind Insel-Container
easy: [{
    tiles: [
            [1, 1, 1, 1],
            [1, 1, 1, 5],
            [1, 5, 1, 1],
            [1, 1, 5, 1],
            [6, 1, 1, 6],
    ],
    initItems: [
        { row: 0, col: 0, type: "robot" },
        { row: 1, col: 3, type: "net" },
        { row: 2, col: 1, type: "net" },
        { row: 3, col: 2, type: "net" },
        { row: 4, col: 0, type: "island", containerSize: 4 },
        { row: 4, col: 3, type: "island", containerSize: 2 },
    ].concat(initArray(3, {
        row: 1, col: 3, type: "fishes"
    }))
    .concat(initArray(1, {
        row: 2, col: 1, type: "fishes"
    }))
    .concat(initArray(2, {
        row: 3, col: 2, type: "fishes"
    }))
}],
```

## Boards

Zahlen stehen in der Regel auf `boards` (der Übersicht halber grau hinterlegt). Diese sind für folgende Kontexte bereits definiert: `dominoes`, `laser`, `marbles`, `paint`, `course`, `sokoban` und `rocket`.

Es gibt zwei Arten von Tafeln:

1. `board`: Diese sollten mit einem `board_background` hinterlegt werden. Diese Tafel wird mit `onNumber` (auf Zahl) **oder** `onWritable` (auf Tafel) erkannt. Mit `readNumber` kann die Zahl eingelesen werden und mit `writeNumber` kann eine Zahl geschrieben werden. Über `initItems` kann ein `value: x` (Die Zahl, die bei Start auf dem Feld steht) und eine `answer: y` (Die Zahl, die bei Ende auf dem Feld stehen soll) definiert werden.
2. `board_notwritable`: Diese sollten **nicht** mit einem anderen Hintergrund hinterlegt werden. Diese Tafel wird mit `onNumber` erkannt. Mit `readNumber` kann die Zahl eingelesen werden. Über `initItems` kann ein `value: x` definiert werden.

Die relevanten `itemTypes` sind wie folgt definiert:
```
         board_background: {
            num: 90, //Die Zahl, mit welche unten bei tiles dieser typ aufgerufen wird.
            color: "#d3d3d3",
            side: 60, //Die Größe des Felds. Ein Standard Kästchen ist immer 60 groß.
            zOrder: 0 //liegt ganz unten, ist also background.
         },
         board: {
            num: 91,
            side: 60,
            isWritable: true, //Auf diesem Feld kann writeNumber benutzt werden
            zOrder: 1, //Schreibe auf den background
            isNumber: true, 
            isBoard: true 
         },
         board_notwritable: { //Hier wird isWritable nicht auf true gesetzt, bei writeNumber würde also ein Fehler geworfen werden
            num: 92,
            side: 60,
            zOrder: 1,
            isNumber: true
         },
```
Eine Tafel wird dann bei den `initItems` einer Aufgabenversion definiert:
```
easy: [{
            tiles: [
               [1, 1, 90],
               [1, 1, 90],
               [1, 1, 1],
            ],
            initItems: [
                { row: 0, col: 0, dir: 0, type: "robot" },
                { row: 0, col: 2, type: "board", value: 5, answer: 6 },
                { row: 1, col: 2, type: "board", value: 4, answer: 5 },
                { row: 2, col: 2, type: "board_notwritable", value: 3 }
            ]
         },
```

Für die Endbedingung ist wichtig:
Wenn die Endbedingung zum Beispiel standardmäßig nur `containersFilled` ist, muss, falls auch korrekte Zahlen auf Tafeln geschrieben werden müssen, eine weitere Endbedingung genutzt werden, oder selbst etwas implementiert werden. 

*<span style="color:#5dbb63">Ein Beispiel für eine Endbedingung ist unten zu finden.</span>*

# Die Aufgabentypen

Im folgenden wird jeder Kontext noch einmal vorgestellt mit den dazugehörigen Bausteinen und itemTypes.

## Allgemeine Information

Die Bausteine `row` und `col` können in jedem Aufgabentyp verwendet werden.

*<span style="color:#5dbb63">In der Bibliothek sollten durchgehend die Pfade für alle Grafiken eingebunden sein. Die Grafiken müssen also nicht lokal in den Ordner kopiert werden.</span>*

## Arrows
* `contextType: "arrows"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|onRightArrow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/arrows_onRightArrow.svg)|  |
|onLeftArrow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/arrows_onLeftArrow.svg)|  |
|onTopArrow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/arrows_onTopArrow.svg) |  |
|onBottomArrow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/arrows_onBottomArrow.svg)|  |
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint.svg)|  |
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onMarker.svg)|  |

**Bausteine zum Kopieren**

"onRightArrow", "onLeftArrow", "onTopArrow", "onBottomArrow", "dropObject", "onContainer", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest", "obstacleEast", "obstacleWest", "obstacleNorth", "obstacleSouth"

### itemTypes

| itemType| Bild | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/blue_robot.png" width="60"/> |  |
|cell| |num: 1  |
|box|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/chest.png" width="60"/>|num: 3  |
|marker|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/paint_marker.png" width="60"/>|num: 2  |
|paint|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/paint.png" width="60"/>|  |
|leftArrow|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/leftArrow.png" width="60"/>|num: 4  |
|rightArrow|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/rightArrow.png" width="60"/>|num: 5  |
|topArrow|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/topArrow.png" width="60"/>|num: 6  |
|bottomArrow|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/bottomArrow.png" width="60"/>|num: 7  |

```
         itemTypes: {
            robot: { img: imgPath+"blue_robot.png", side: 90, nbStates: 1, isRobot: true, offsetX: -15, offsetY: 15, zOrder: 2 },
            cell: {num: 1, color: "#d3e7b6", side: 60, isObstacle: true, zOrder: 0 },
            box: { num: 3, img: imgPath+"chest.png", side: 80, isExit: true, zOrder: 1, offsetX: -10, offsetY: 5 },
            leftArrow: { num: 4, img: imgPath+"leftArrow.png", isArrow:true, side: 60, forwardsLeft: true, zOrder: 0},
            rightArrow: { num: 5, img: imgPath+"rightArrow.png", isArrow:true, side: 60, forwardsRight: true, zOrder: 0},
            topArrow: { num: 6, img: imgPath+"topArrow.png",isArrow:true,  side: 60, forwardsTop: true, zOrder: 0},
            bottomArrow: { num: 7, img: imgPath+"bottomArrow.png", isArrow:true, side: 60, forwardsBottom: true, zOrder: 0},
            marker: { num: 2, img: imgPath+"paint_marker.png", side: 60, isContainer: true, containerFilter: function(item) {return item.type === "paint";}, zOrder: 0 },
            paint: { img: imgPath+"paint.png", side: 60, isWithdrawable: true, isColor: true, zOrder: 1 },
         },
```

* Die Endbedinung ist:
  - `checkEndCondition: robotEndConditions.checkReachExit`
* Anmerkungen: 
  - Standardmäßig bedeutet es bei dieser Aufgabe, dass ein Fehler geworfen wird, wenn der Pfad aus Pfeilen verlassen wird. Das normale Feld `cell: 1` ist somit ein Hindernis. 


## Cards
* `contextType: "cards"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|onRound| ![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onCircle.svg) ||
|onSquare|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onSquare.svg)  ||
|onTriangle| ![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onTriangle.svg) ||
|onQuadrille|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onQuadrille.svg)  ||
|onStriped|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onStriped.svg)  ||
|onDotted|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onDotted.svg)  ||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onObject.svg)  ||
|onContainer| ![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_onContainer.svg)  | |
|nbInBag|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/nbInBag.svg)| |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_withdrawObject.svg)  ||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cards_dropObject.svg)  ||

**Bausteine zum Kopieren**

"onRound", "onSquare", "onTriangle", "onQuadrille", "onStriped", "onDotted","onObject", "onContainer", "nbInBag", "withdrawObject", "dropObject", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest"

### itemTypes

| itemType| Bild | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/red_robot.png" height="60"/>|  |
|square|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/square_empty.png" width="60"/>|num: 2 |
|round|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/round_empty.png" width="60"/>|num: 3 |
|triangle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/triangle_empty.png" width="60"/>|num: 4 |
|striped|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/striped.png" width="60"/>|num: 5 |
|dotted|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/dotted.png" width="60"/>|num: 6  |
|quadrille|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/quadrille.png" width="60"/>|num: 7 |
|roundQuadrille|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_roundQuadrille.png" width="60"/>|num: 10  |
|squareQuadrille|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_squareQuadrille.png" width="60"/>|num: 11  
|triangleQuadrille|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_triangleQuadrille.png" width="60"/>| num: 12  |
|roundStriped|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_roundStriped.png" width="60"/>|num: 13  |
|squareStriped|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_squareStriped.png" width="60"/>|num: 14  |
|triangleStriped|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_triangleStriped.png" width="60"/>|num: 15  |
|roundDotted|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_roundDotted.png" width="60"/>|num: 16  |
|squareDotted|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_squareDotted.png" width="60"/>|num: 17 |
|triangleDotted|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/card_triangleDotted.png" width="60"/>|num: 18  |

```
         itemTypes: {
            robot: { img: imgPath+"red_robot.png", side: 90, nbStates: 1, isRobot: true, offsetX: -15, offsetY: 15, zOrder: 2 },
            square: { num: 2, img: imgPath+"square_empty.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isSquare === true; }, zOrder: 0 },
            round: { num: 3, img: imgPath+"round_empty.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isRound === true; }, zOrder: 0 },
            triangle: { num: 4, img: imgPath+"triangle_empty.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isTriangle === true; }, zOrder: 0 },
            dotted: { num: 5, img: imgPath+"dotted.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isDotted === true; }, zOrder: 0 },
            striped: { num: 6, img: imgPath+"striped.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isStriped === true; }, zOrder: 0 },
            quadrille: { num: 7, img: imgPath+"quadrille.png", side: 60, isContainer: true, containerFilter: function(obj) { return obj.isQuadrille === true; }, zOrder: 0 },
            roundQuadrille: {num: 10, img: imgPath+"card_roundQuadrille.png", side: 60, isWithdrawable: true, isRound: true, isQuadrille: true, zOrder: 1 },
            squareQuadrille: { num: 11,img: imgPath+"card_squareQuadrille.png", side: 60, isWithdrawable: true, isSquare: true, isQuadrille: true, zOrder: 1 },
            triangleQuadrille: {num: 12, img: imgPath+"card_triangleQuadrille.png", side: 60, isWithdrawable: true, isTriangle: true, isQuadrille: true, zOrder: 1 },
            roundStriped: {num: 13, img: imgPath+"card_roundStriped.png", side: 60, isWithdrawable: true, isRound: true, isStriped: true, zOrder: 1 },
            squareStriped: {num: 14, img: imgPath+"card_squareStriped.png", side: 60, isWithdrawable: true, isSquare: true, isStriped: true, zOrder: 1 },
            triangleStriped: {num: 15, img: imgPath+"card_triangleStriped.png", side: 60, isWithdrawable: true, isTriangle: true, isStriped: true, zOrder: 1 },
            roundDotted: {num: 16, img: imgPath+"card_roundDotted.png", side: 60, isWithdrawable: true, isRound: true, isDotted: true, zOrder: 1 },
            squareDotted: { num: 17,img: imgPath+"card_squareDotted.png", side: 60, isWithdrawable: true, isSquare: true, isDotted: true, zOrder: 1 },
            triangleDotted: {num: 18, img: imgPath+"card_triangleDotted.png", side: 60, isWithdrawable: true, isTriangle: true, isDotted: true, zOrder: 1 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Es kann nur ein Objekt auf einmal getragen werden:
    - `bagSize: 1`
* Anmerkungen:
    - In die Container können jeweils nur passende Objekte abgelegt werden. Also ein `squareStriped`, darf nur in einen Viereck-Container `num: 2` oder einen Streifen-Container `num: 6` gelegt werden. Ein Objekt kann mehrere Eigenschaften haben.
    - Die Blöcke `onRound` etc. werfen keine Fehler, falls sie auf einem Feld ohne Objekt aufgerufen werden (vgl. `onNumber` und `readNumber`).


## Castle
* `contextType: "castle"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|jump|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/jump.svg)||
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/castle_withdrawObject.svg)||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/castle_dropObject.svg)||
|dropPlatformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/buildPlatformAbove.svg)   ||
|dropPlatformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/buildPlatformAbove.svg)||
|platformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/platformBelow.svg)||
|platformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/platformAbove.svg)||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/castle_onObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/castle_onContainer.svg)||

**Bausteine zum Kopieren**

"jump", "dropPlatformInFront", "dropPlatformAbove", "withdrawObject", "dropObject" , "platformInFront", "platformAbove", "onObject", "onContainer", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/castle_robot.png" height="60"/>|  |
|platform|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/platform.png" width="60"/> |num: 2  |
|hearth|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/hearth.png" width="60"/>|num: 4  |
|wood|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/wood.png" width="60"/>|num: 5  |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall.png" width="60"/>|num: 6  |

```
itemTypes: {
            robot: { img: imgPath+"castle_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, offsetY: 3, zOrder: 3 },
            platform: { num: 2, img: imgPath+"platform.png", side: 60, isObstacle: true, zOrder: 0 },
            hearth: { num: 4, img: imgPath+"hearth.png", side: 60, isContainer: true, zOrder: 1},
            wood: { num:5, img: imgPath+"firewood.png", side: 60, isWithdrawable: true, zOrder: 2},
            wall: { num: 6, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
    - Alles Holz muss für die Endbedingung in Kamine sortiert sein.
* Es kann nur ein Holz aufeinmal getragen werden:
    - `bagSize: 1`
* Es kann nur ein Holz in jeden Kamin gelegt werden:
    - `containerSize: 1`

## Cones
* `contextType: "cones"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cones_dropObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cones_onContainer.svg) ||
|obstacleInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/cones_ObstacleInFront.svg) ||

**Bausteine zum Kopieren**

"dropObject", "onContainer", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/pink_robot.png" height="60"/>|  |
|marker|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/cones_marker.png" width="60"/>| num: 2  |
|cone|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/cone.png" width="60"/>| num: 3|
|fixed_cone|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/cone.png" width="60"/>| num: 5 |
|exit|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/flag.png" width="60"/>| num: 7 |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall.png" width="60"/>|num: 8  |

```
itemTypes: {
            robot: { img: imgPath+"pink_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -20, zOrder: 2 },
            marker: { num: 2, img: imgPath+"cones_marker.png", side: 60, isContainer: true, zOrder: 0 },
            cone: { num: 3, img: imgPath+"cone.png", side: 60, isWithdrawable: true, isObstacle: true, zOrder: 1 },
            contour: { num: 4, img: imgPath+"contour.png", side: 60, zOrder: 1 },
            fixed_cone: { num: 5, img: imgPath+"cone.png", side: 60, isObstacle: true, zOrder: 1 },
            exit: {num: 7, img: imgPath+"flag.png", side: 60, isExit: true},
            wall: { num: 8, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Der Roboter trägt von Anfang an 200 Leitkegel:
    - `bagInit: {count: 200, type: "cone"}`
* Anmerkung:
    - Standardmäßig ist es bei diesem Kontext **nicht** notwendig den Ausgang zu erreichen (vgl. Endbedingung). Der Ausgang wurde hinzugefügt für eine Anpassung des Kontextes an z.:B die Aufgabe Paketzusteller - 2022 Runde 1: Jgst. 9 – 13

## Course
* `contextType: "course"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)||

**Bausteine zum Kopieren**

"writeNumber", "onNumber", "onWritable", "readNumber", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest", "obstacleEast", "obstacleWest", "obstacleNorth", "obstacleSouth"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/red_robot.png" width="60"/> |  |
|board_background| |num: 90  |
|board||num: 91  |
|board_notwritable| |num: 92  |
|bush|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/bush.png" width="60"/>|num: 2  |
|flag|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/flag.png" width="60"/>|num: 3  |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/brick_wall.png" width="60"/> |num: 4  |
|horizontal_closed_door|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/horizontal_closed_door.png" width="60"/>|num: 7  |
|vertical_closed_door|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/vertical_closed_door.png" width="60"/>|num: 8  |
|horizontal_open_door|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/horizontal_open_door.png" width="60"/>|num: 11  |
|vertical_open_door|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/vertical_open_door.png" width="60"/>|num: 12  |
|water|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/water.png" width="60"/>|num: 13  |
|water_full|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/water_full.png" width="60"/>|num: 17  |
|tree|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/tree.png" width="60"/>|num: 15  |
|flowers|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/flowers.png" width="60"/>|num: 16  |
|bridge|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/water%2Bboard.png" width="60"/>|num: 14  |


```
itemTypes: {
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
            robot: { img: imgPath+"red_robot.png", side: 70, nbStates: 1, offsetX: -5, offsetY: 5, isRobot: true, zOrder: 2 },
            bush: { num: 2, img: imgPath+"bush.png", side: 60, isObstacle: true, zOrder: 0 },
            flag: { num: 3, img: imgPath+"flag.png", side: 60, isExit: true, zOrder: 0},
            wall: { num: 4, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
            horizontal_closed_door: { num: 7, img:  imgPath+"horizontal_closed_door.png", side: 60, isObstacle: true, zOrder: 1 },
            vertical_closed_door: { num: 8, img:  imgPath+"vertical_closed_door.png", side: 60, isObstacle: true, zOrder: 1 },
            horizontal_open_door: { num: 11, img:  imgPath+"horizontal_open_door.png", side: 60, zOrder: 1},
            vertical_open_door: { num: 12, img:  imgPath+"vertical_open_door.png", side: 60, zOrder: 1},
            water: { num: 13, img: imgPath+"water.png", side: 60, isObstacle: true, zOrder: 1 },
            water_full: { num: 17, img: imgPath+"water_full.png", side: 60, isObstacle: true, zOrder: 1 },
            tree: { num: 15, img: imgPath+"tree.png", side: 80, isObstacle: true, zOrder: 2, offsetX: -15, offsetY: 8 },
            flowers: { num: 16, img: imgPath+"flowers.png", side: 50, isObstacle: true, zOrder: 1, offsetX: 5 },
            bridge: { num: 14, img: imgPath+"water+board.png", side: 60, zOrder: 1 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkReachExit`

## Labyrinth
* `contextType: "labyrinth"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|onExit|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/labyrinth_onExit.svg)  | Dieser Baustein gibt `true` zurück, sobald der Roboter auf dem Feld mit der roten Flagge steht.|

**Bausteine zum Kopieren**

"onExit", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/pink_robot.png" height="60"/>|  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall.png" width="60"/>|num: 2  |
|obstacle_small| <img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall_small.png" width="60"/>|num: 4  |
|flag|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/flag.png" width="60"/>|num: 3  |

```
         itemTypes: {
            robot: { img: imgPath+"pink_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, offsetY: 3, zOrder: 3 },
            obstacle: { num: 2, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
            obstacle_small: { num: 4, img: imgPath+"grey_brick_wall_small.png", side: 60, isObstacle: true, zOrder: 0 },
            flag: { num: 3, img: imgPath+"flag.png", side: 60, isExit: true, zOrder: 0},
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkReachExit`

## Dominoes
* `contextType: "dominoes"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/dominoes_dropObject.svg)||
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/dominoes_withdrawObject.svg)||
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)||
|onStar|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/dominoes_onStar.svg)||
|onCross|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/dominoes_onCross.svg)||
|onSquare|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/dominoes_onSquare.svg)||
|nbInBag|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/nbInBag.svg)||

**Bausteine zum Kopieren**

"withdrawObject", "dropObject", "writeNumber", "readNumber", "onStar", "onCross", "onSquare", "onNumber", "onWritable", "nbInBag" "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/pink_robot.png" height="60"/>|  |
|contour|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/contour.png" width="60"/>|num: 2  |
|GG|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/GG.png" width="60"/>|num: 3  |
|GO|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/GO.png" width="60"/>|num: 4  |
|GB|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/GB.png" width="60"/>|num: 5  |
|OG|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/OG.png" width="60"/>|num: 6  |
|OO|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/OO.png" width="60"/>|num: 7  |
|OB|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/OB.png" width="60"/>|num: 8  |
|BG|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/BG.png" width="60"/>|num: 9  |
|BO|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/BO.png" width="60"/>|num: 10  |
|BB|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/BB.png" width="60"/>|num: 11  |
|board_background| |num: 90  |
|board| |num: 91  |
|board_notwritable| |num: 92  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/brick_wall.png" width="60"/>|num: 14  |

```
         itemTypes: {
            robot: { img: imgPath+"pink_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            contour: { num: 2, img: imgPath+"contour.png", side: 60, zOrder: 0 },
            GG: { num: 3, img: imgPath+"GG.png", side: 60, isWithdrawable: true, isCross: true, zOrder: 1 },
            GO: { num: 4, img: imgPath+"GO.png", side: 60, isWithdrawable: true, isCross: true, isStar: true, zOrder: 1 },
            GB: { num: 5, img: imgPath+"GB.png", side: 60, isWithdrawable: true, isCross: true, isSquare: true, zOrder: 1 },
            OG: { num: 6, img: imgPath+"OG.png", side: 60, isWithdrawable: true, isStar: true, isCross: true, zOrder: 1 },
            OO: { num: 7, img: imgPath+"OO.png", side: 60, isWithdrawable: true, isStar: true, zOrder: 1 },
            OB: { num: 8, img: imgPath+"OB.png", side: 60, isWithdrawable: true, isStar: true, isSquare: true, zOrder: 1 },
            BG: { num: 9, img: imgPath+"BG.png", side: 60, isWithdrawable: true, isSquare: true, isCross: true, zOrder: 1 },
            BO: { num: 10, img: imgPath+"BO.png", side: 60, isWithdrawable: true, isSquare: true, isStar: true, zOrder: 1 },
            BB: { num: 11, img: imgPath+"BB.png", side: 60, isWithdrawable: true, isSquare: true, zOrder: 1 },
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
            obstacle: { num: 14, img: imgPath+"brick_wall.png", side: 60, isObstacle: true, zOrder: 0 }
         }
```

* Es gibt keine Standard Erfolgsbedingung
* Anmerkung:
   - Genau wie bei `contextType "cards"` können für jedes Object mehrere Bedingungen wahr ein. Ein Dominostein kann einen Stern und ein Kreuz haben. Die Dominosteine müssen nicht wieder abgelegt werden (kein Container). Der Roboter kann beliebig viele Steine aufsammeln.

## Fishing
* `contextType: "fishing"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_withdrawObject.svg)||
|withdrawNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_withdrawNum.svg)||
|withdrawNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_withdrawNum_noShadow.svg)||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_dropObject.svg)||
|dropNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_dropNum.svg)||
|dropNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_dropNum_noShadow.svg)||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_onObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_onContainer.svg)||
|containerSize|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_containerSize.svg)||
|nbWithdrawables|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/fishing_nbWithdrawables.svg)||

**Bausteine zum Kopieren**

"withdrawObject", "withdrawNum", "withdrawNum_noShadow", "dropObject", "dropNum", "dropNum_noShadow", "onObject", "onContainer", "containerSize", "nbWithdrawables", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest", "obstacleEast", "obstacleWest", "obstacleNorth", "obstacleSouth"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/buoy_robot.png" height="60"/>|  |
|island|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/island.png" width="60"/>|num: 2  |
|fishes|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/fishes.png" width="60"/>|num: 3  |
|fishes_outside|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/fishes.png" width="60"/>|num: 4  |
|count_fishes| |num: 5  |
|count_needs| |num: 6  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/brick_wall.png" width="60"/>|num: 7  |
|net|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/net.png" width="60"/>|num: 8  |

```
itemTypes: {
            robot: { img: imgPath+"buoy_robot.png", side: 60, nbStates: 1, isRobot: true, zOrder: 4, customDisplay: function(obj) {
            	if(context.bag.length != 0)
            		obj.img = imgPath+"buoy_robot_fishes.png";
            	else
            		obj.img = imgPath+"buoy_robot.png";
            } },
            island: { num: 2, img: imgPath+"island.png", side: 75, isContainer: true, offsetX: -7, offsetY: 0, zOrder: 0, containerFilter: function(obj) { return obj.isWithdrawable === true; } },
            fishes: { num: 3, img: imgPath+"fishes.png", side: 60, isWithdrawable: true, offsetY: 2, zOrder: 1 },
            fishes_outside: { num: 4, img: imgPath+"fishes.png", side: 60, isWithdrawable: true, offsetY: 8, offsetX: 2, zOrder: 1, canBeOutside: true, customDisplay: function(obj) {
            	if(context.hasOn(obj.row, obj.col, function(item) { return item.num == 2; }))
            		obj.offsetX = 0;
            } },
            count_fishes: { num: 5, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isWithdrawable === true;
               }).length;
            }, side: 60, isWritable: true, fontColor: "#ffffff", fontBold: true, zOrder: 3, offsetX: -14, offsetY: -14},
            count_needs: { num: 6, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isContainer === true;
               })[0].containerSize;
            }, side: 60, isWritable: true, fontColor: "#ffffff", fontBold: true, zOrder: 3, offsetX: -15, offsetY: -14},
            obstacle: { num: 7, img: imgPath+"brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
            net: { num: 8, img: imgPath+"net.png", side: 60, zOrder: 2 },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Mit `bagSize:` kann bestimmt werden, wie viele Fische getragen werden können. Falls der Roboter nur einen Fisch tragen soll, schreibt man `bagSize: 1`
* Anmerkungen:
    - Für diese Aufgabe stehen Objekte und Container mit Parametern zur Verfügung.
    - Alle Inseln müssen für die Endbedingung mit Fischen beliefert worden sein. Es dürfen noch Fische außerhalb der Inseln liegen.


## Flowers
* `contextType: "flowers"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/flowers_dropObject.svg) ||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/flowers_onContainer.svg) ||
|obstacleInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/flowers_obstacleInFront.svg)  ||

**Bausteine zum Kopieren**

"dropObject", "onContainer", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"
### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/garden_robot.png" height="60"/>|  |
|earth|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/earth.png" width="60"/>| num: 2  |
|flower|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/flower.png" width="60"/>| num: 3|
|fixed_flower|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/fixed_flower.png" width="60"/>|num: 5 |
|bush|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/bush.png" width="60"/>| num: 7 |
|water|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/water.png" width="60"/>|num: 8  |
|tree|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/tree.png" width="60"/>|num: 9  |
|bridge|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/water%2Bboard.png" width="60"/>|num: 10  |

```
         itemTypes: {
            robot: { img: imgPath+"garden_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            earth: { num: 2, img: imgPath+"earth.png", side: 60, isContainer: true, zOrder: 0 },
            flower: { num: 3, img: imgPath+"flower.png", side: 60, isWithdrawable: true, isObstacle: true, zOrder: 1 },
            fixed_flower: { num: 5, img: imgPath+"fixed_flower.png", side: 60, isObstacle: true, zOrder: 1 },
            bush: { num: 7, img: imgPath+"bush.png", side: 60, isObstacle: true, zOrder: 0 },
            water: { num: 8, img: imgPath+"water.png", side: 60, isObstacle: true, zOrder: 1 },
            tree: { num: 9, img: imgPath+"tree.png", side: 80, isObstacle: true, zOrder: 2, offsetX: -15, offsetY: 8 },
            bridge: { num: 10, img: imgPath+"water+board.png", side: 60, zOrder: 1 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Der Roboter trägt von Anfang an 200 Samen/Blumen:
    - `bagInit: {count: 200, type: "flower"}`
* Anmerkungen:
    - Dieser Aufgabentyp ist mehr oder weniger äquivalent zu dem `cones`-Aufgabentypen.

## Gears
* `contextType: "gears"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|jump|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/jump.svg)||
|dropPlatformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/buildPlatformAbove.svg)   ||
|dropPlatformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/buildPlatformAbove.svg)||
|platformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/platformBelow.svg)||
|platformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/platformAbove.svg)||
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/gears_withdrawObject.svg)||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/gears_dropObject.svg)||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/gears_onObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/gears_onContainer.svg)||

**Bausteine zum Kopieren**

"jump", "dropPlatformInFront", "dropPlatformAbove", "withdrawObject", "dropObject" , "platformInFront", "platformAbove", "onObject", "onContainer", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/castle_robot.png" height="60"/>|  |
|platform|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/platform.png" width="60"/>|num: 2  |
|gears|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/gears.png" width="60"/>|num: 4  |
|wheel|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/wheel.png" width="60"/>|num: 5  |

```
         itemTypes: {
            robot: { img: imgPath+"castle_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, offsetY: 5, zOrder: 3 },
            platform: { num: 2, img: imgPath+"platform.png", side: 60, isObstacle: true, zOrder: 0 },
            gears: { num: 4, img: imgPath+"gears.png", side: 60, isContainer: true, zOrder: 1},
            wheel: { num:5, img: imgPath+"wheel.png", side: 60, isWithdrawable: true, zOrder: 2},
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Es kann nur ein Zahnrad aufeinmal getragen werden:
    - `bagSize: 1`
* Es kann nur ein Zahnrad in jede Maschine eingebaut werden:
    - `containerSize: 1`
* Anmerkungen:
    - Dieser Aufgabentyp ist ähnlich zu dem `marbles`-Aufgabentypen. Hier ist der Roboter allerdings in Seitenansicht. 

## Gems
* `contextType: "gems"`

### Bausteine

**Bausteine zum Kopieren**

"forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/yellow_robot.png" height="60"/>|  |
|gem|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/gem.png" width="60"/>|num: 3  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/brick_wall.png" width="60"/>|num: 4  |

```
         itemTypes: {
            robot: { img: imgPath+"yellow_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            gem: { num: 3, img: imgPath+"gem.png", side: 60, isWithdrawable: true, autoWithdraw: true, zOrder: 1 },
            obstacle: { num: 4, img: imgPath+"brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkPickedAllWithdrawables`
* Anmerkungen:
    - Zu beachten ist, dass die Edelsteine automatisch aufgesammelt werden, so bald der Roboter drüber fährt. Es werden also keine Bausteine `withdrawObject` etc. benötigt.

## Laser
* `contextType: "laser"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|shoot|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/laser_shoot.svg) ||
|shoot_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/laser_shoot_noShadow.svg) ||
|shootCondition|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/laser_shootCondition.svg) ||
|shootCondition_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/laser_shootCondition_noShadow.svg) ||
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)  ||
|onLauncher|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/laser_onLauncher.svg) ||

**Bausteine zum Kopieren**

"shoot", "shoot_noShadow", "shootCondition", "shootCondition_noShadow", "writeNumber", "onLauncher",  "onNumber", "onWritable", "readNumber", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/white_robot.png" height="60"/>|  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/asteroide.png" width="60"/>| num: 2  |
|light|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/off_spot.png" width="60"/><img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/on_spot.png" width="60"/>| num: 3|
|launcher|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/launcher2.png" width="60"/>|num: 5 |
|mirrorN|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/mirrorN.png" width="60"/>|num: 6  |
|mirrorZ|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/mirrorZ.png" width="60"/>| num: 7 |
|mirrorH|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/mirrorH.png" width="60"/>|num: 8  |
|mirrorI|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/mirrorI.png" width="60"/>|num: 9  |
|board_background||num: 90  |
|board||num: 91  |
|board_notwritable||num: 92  |

```
         itemTypes: {
            robot: { img: imgPath+"white_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2, isOpaque: true },
            obstacle: { num: 2, img: imgPath+"asteroide.png", side: 60, isObstacle: true, isOpaque: true },
            light: { num: 3, img: imgPath+"off_spot.png", states: [imgPath+"off_spot.png", imgPath+"on_spot.png"], isLight: true, state: 0, side: 60 },
            launcher: { num: 5, img: imgPath+"launcher2.png", isLaser: true, side: 60 },
            mirrorN: { num: 6, img: imgPath+"mirrorN.png", isMirror: true, mirrorFunction: function(dir) { return (14 - dir) % 8; }, side: 60 },
            mirrorZ: { num: 7, img: imgPath+"mirrorZ.png", isMirror: true, mirrorFunction: function(dir) { return (10 - dir) % 8; }, side: 60 },
            mirrorH: { num: 8, img: imgPath+"mirrorH.png", isMirror: true, mirrorFunction: function(dir) { return (12 - dir) % 8; }, side: 60 },
            mirrorI: { num: 9, img: imgPath+"mirrorI.png", isMirror: true, mirrorFunction: function(dir) { return (8 - dir) % 8; }, side: 60 },
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkLights`

## Marbles
* `contextType: "marbles"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/marbles_withdrawObject.svg)||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/marbles_dropObject.svg)||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/marbles_onObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/marbles_onContainer.svg)| |
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)||

**Bausteine zum Kopieren**

"withdrawObject", "dropObject", "writeNumber", "onObject", "onContainer", "onNumber", "onWritable", "readNumber", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest", "obstacleEast", "obstacleWest", "obstacleNorth", "obstacleSouth"

### itemTypes

| itemType| Bild | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/red_robot.png" width="60"/>|  |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/wall.png" width="60"/>|num: 2 |
|hole|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/hole.png" width="60"/>|num: 3 |
|marble|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/marble.png" width="60"/>|num: 4 |
|board_background| |num: 90 |
|board| |num: 91 |
|board_notwritable||num: 92 |
|white|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/shadow.png" width="60"/>|num: 7 |

```
         itemTypes: {
            robot: { img: imgPath+"red_robot.png", side: 90, nbStates: 1, isRobot: true,  offsetX: -15, offsetY: 15, zOrder: 2 },
            wall: { num: 2, img: imgPath+"wall.png", side: 60, isObstacle: true, zOrder: 0 },
            hole: { num: 3, img: imgPath+"hole.png", side: 60, isContainer: true, zOrder: 0 },
            marble: { num: 4, img: imgPath+"marble.png", side: 60, isWithdrawable: true, zOrder: 1 },
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
            white: { num: 7, color: imgPath+"shadow.png", side: 60, zOrder: 0 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Es kann nur eine  Murmel aufeinmal getragen werden:
    - `bagSize: 1`
* Anmerkung:
    - Alle Murmeln müssen für die Endbedingung in Löcher sortiert sein.


## Objects in Space
* `contextType: "objects_in_space"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/objectsinspace_withdrawObject.svg)||
|obstacleInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/objectsinspace_obstacleInFront.svg)||
|nbInBag|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/nbInBag.svg)||


**Bausteine zum Kopieren**

"withdrawObject", "obstacleInFront", "obstacleRight", "obstacleLeft", nbInBag", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/white_robot.png" height="60"/>|  |
|stars|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/stars.png" width="60"/>| num: 3  |
|objet1|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/objet1.png" width="60"/>| num: 4|
|objet2|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/objet2.png" width="60"/>|num: 5 |
|objet3|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/solar_panel.png" width="60"/>|num: 7  |
|obstacle|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/asteroide.png" width="60"/>| num: 6 |

```
         itemTypes: {
            robot: { img: imgPath+"white_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            stars: { num: 3, img: imgPath+"stars.png", side: 60, zOrder: 0},
            objet1: { num: 4, img: imgPath+"objet1.png", side: 60, isWithdrawable: true, zOrder: 1 },
            objet2: { num: 5, img: imgPath+"objet2.png", side: 60, isWithdrawable: true, zOrder: 1 },
            objet3: { num: 7, img: imgPath+"solar_panel.png", side: 60, isWithdrawable: true, zOrder: 1 },
            obstacle: { num: 6, img: imgPath+"asteroide.png", side: 60, isObstacle: true, zOrder: 0 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkPickedAllWithdrawables`
* Anmerkung:
    - Dieser Aufgabentyp ist mehr oder weniger äquivalent zu dem `gems`-Kontext. Hier werden die Objekte nur nicht automatisch aufgesammelt.

## Packages
* `contextType: "packages"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|jump|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/jump.svg)||
|dropPlatformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/bauePlattformVorne.svg)   ||
|dropPlatformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/bauePlattformOben.svg)||
|platformInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/bauePlattformVorne.svg)||
|platformAbove|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/bauePlattformOben.svg)||
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_withdrawObject.svg) ||
|withdrawNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_withdrawNum.svg) ||
|withdrawNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_withdrawNum_noShadow.svg) ||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_dropObject.svg) ||
|dropNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_dropNum.svg) ||
|dropNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_dropNum_noShadow.svg) ||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_onObject.svg) ||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_onContainer.svg) ||
|containerSize|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_ContainerSize.svg)||
|nbWithdrawables|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/packages_nbWithdrawables.svg) ||

**Bausteine zum Kopieren**

"jump", "dropPlatformInFront", "dropPlatformAbove", "withdrawObject","withdrawNum", "withdrawNum_noShadow", "dropObject", "dropNum", "dropNum_noShadow", "withdrawObject", "platformInFront", "platformAbove", "onObject", "onContainer", "containerSize", "nbWithdrawables", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/green_robot_book.png" height="60"/>|  |
|box|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/cardboard_box.png" width="60"/>|num: 2  |
|books|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/books.png" width="60"/>|num: 3  |
|books_outside|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/books.png" width="60"/>|num: 4  |
|count_books||num: 5  |
|count_needs||num: 6|
|platform|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/shelf.png" width="60"/>|num: 7|
|square_platform|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/square_shelf.png" width="60"/>|num: 8|

```
         itemTypes: {
            robot: { img: imgPath+"green_robot.png", side: 90, nbStates: 9, isRobot: true,  offsetX: -11, zOrder: 4, customDisplay: function(obj) {
            	if(context.bag.length != 0)
            		obj.img = imgPath+"green_robot_book.png";
            	else
            		obj.img = imgPath+"green_robot.png";
            } },
            box: { num: 2, img: imgPath+"cardboard_box.png", side: 60, isContainer: true, zOrder: 2, containerFilter: function(obj) { return obj.isWithdrawable === true; } },
            books: { num: 3, img: imgPath+"books.png", side: 60, isWithdrawable: true, offsetY: 12, zOrder: 1 },
            books_outside: { num: 4, img: imgPath+"books.png", side: 60, isWithdrawable: true, offsetY: 12, zOrder: 1, canBeOutside: true, customDisplay: function(obj) {
            	if(context.hasOn(obj.row, obj.col, function(item) { return item.num == 2; }))
            		obj.offsetY = -5;
            } },         
            count_books: { num: 5, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isWithdrawable === true;
               }).length;
            }, side: 60, isWritable: true, fontColor: "#752a43", fontBold: true, zOrder: 2, offsetX: -20, offsetY: -12},
            count_needs: { num: 6, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isContainer === true;
               })[0].containerSize;
            }, side: 60, isWritable: true, fontColor: "#666666", fontBold: true, zOrder: 3, offsetX: 0, offsetY: 13},
            platform: { num: 7, img: imgPath+"shelf.png", side: 60, isObstacle: true, zOrder: 0 },
            square_platform: { num: 8, img: imgPath+"square_shelf.png", side: 60, isObstacle: true, zOrder: 0 }
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Mit `bagSize:` kann bestimmt werden, wie viele Bücher getragen werden können. Falls der Roboter nur ein Buch tragen soll, schreibt man `bagSize: 1`
* Anmerkungen:
    - Für diese Aufgabe stehen Objekte und Container mit Parametern zur Verfügung. 
    - Alle Boxen müssen für die Endbedingung mit Büchern beliefert worden sein. Es dürfen noch Bücher außerhalb der Boxen liegen.

## Paint
* `contextType: "paint"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint.svg)||
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)||
|onPaint|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint_onPaint.svg)||
|paintNorth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint_paintNorth.svg)||
|paintSouth|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint_paintSouth.svg)||
|paintNorthEast|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint_paintNorthEast.svg)||
|paintNorthWest|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/paint_paintNorthWest.svg)||

**Bausteine zum Kopieren**

"dropObject", "writeNumber", "onNumber", "onWritable", "readNumber", "onPaint", "paintNorth", "paintSouth", "paintNorthEast", "paintNorthWest", "east", "west",  "north", "south", "gridEdgeNorth", "gridEdgeSouth", "gridEdgeEast", "gridEdgeWest", "obstacleEast", "obstacleWest", "obstacleNorth", "obstacleSouth"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/blue_robot.png" width="60"/>|  |
|initialPaint| |num: 3  |
|marker|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/paint_marker.png" width="60"/>|num: 2  |
|marker_white|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/dot_white.png" width="60"/>|num: 4  |
|board_background| |num: 90  |
|board||num: 91  |
|board_notwritable| |num: 92  |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall.png" width="60"/>|num: 5|

```
         itemTypes: {
            robot: { img: imgPath+"blue_robot.png", side: 90, nbStates: 1, isRobot: true, offsetX: -15, offsetY: 15, zOrder: 3 },
            initialPaint: { num: 3, color: "#146c6e", side: 60, isPaint: true, isColor: true, zOrder: 1 },
            marker: { num: 2, img: imgPath+"paint_marker.png", side: 60, isContainer: true, containerFilter: function(item) {return item.type === "paint";}, zOrder: 0 },
            marker_white: { num: 4, img: imgPath+"dot_white.png", isContainer: true, isFake: true, side: 60, zOrder: 0 },
            paint: { img: imgPath+"paint.png", side: 60, isWithdrawable: true, isColor: true, zOrder: 1 },
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 2, isNumber: true },
            wall: { num: 5, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Der Roboter trägt von Anfang an 200 Farben:
    - `bagInit: {count: 200, type: "paint"}`


## Rocket
* `contextType: "rocket"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/rocket_withdrawObject.svg)||
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg) ||
|nbInBag|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/nbInBag.svg)||
|onExit|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/rocket_onExit.svg)|Dieser Block gibt `true` zurück, sobald der Roboter auf dem Feld mit der Rakete steht.|



**Bausteine zum Kopieren**

"withdrawObject", "writeNumber", "nbInBag", "onExit", "onNumber", "onWritable", "readNumber", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/white_robot.png" height="60"/>|  |
|board_background|| num: 90  |
|board|| num: 91  |
|board_notwritable|| num: 92  |
|asteroide|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/asteroide.png" width="60"/>| num: 4 |
|rocket|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/rocket.png" width="60"/>|num: 5 |
|objet1|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/objet1.png" width="60"/>| num: 7|

```
         itemTypes: {
            robot: { img: imgPath+"white_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
            asteroide: { num: 4, img: imgPath+"asteroide.png", side: 60, isObstacle: true, zOrder: 1 },
            rocket: { num: 5, img: imgPath+"rocket.png", side: 65, offsetX: -1, offsetY: 4, isExit: true, zOrder: 1 },
            objet1: { num: 7, img: imgPath+"solar_panel.png", side: 60, isWithdrawable: true, zOrder: 1 },         
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkReachExit`

## Sokoban
* `contextType: "sokoban"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|pushObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/sokoban_push.svg)||
|onNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_on.svg)||
|writeNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_write.svg)||
|readNumber|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Number_read.svg)||
|onWritable|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/onBoard.svg)||
|pushableInFront|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/sokoban_pushableInFront.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/sokoban_onContainer.svg)||


**Bausteine zum Kopieren**

"pushObject", "writeNumber", "onNumber", "onWritable", "readNumber", "pushableInFront", "onContainer", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/orange_robot.png" height="60"/>|  |
|board_background|| num: 90  |
|board|| num: 91  |
|board_notwritable|| num: 92  |
|wall|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/grey_brick_wall.png" width="60"/>| num: 2 |
|marker|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/marker.png" width="60"/>|num: 3 |
|box|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/box.png" width="60"/>| num: 4|

```
         itemTypes: {
            board_background: { num: 90, color: "#d3d3d3", side: 60, zOrder: 0 },
            board: { num: 91, side: 60, isWritable: true, zOrder: 1, isNumber: true, isBoard: true },
            board_notwritable: { num: 92, side: 60, zOrder: 1, isNumber: true },
            robot: { img: imgPath+"orange_robot.png", side: 80, nbStates: 9, isRobot: true, offsetX: -11, zOrder: 2 },
            wall: { num: 2, img: imgPath+"grey_brick_wall.png", side: 60, isObstacle: true, zOrder: 0 },
            marker: { num: 3, img: imgPath+"marker.png", side: 60, isContainer: true, zOrder: 0 },
            box: { num: 4, img: imgPath+"box.png", side: 60, isObstacle: true, isPushable: true, isWithdrawable: true, zOrder: 1 },          
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Anmerkungen:
    - Für diese Aufgabe stehen `boards` zur Verfügung. Siehe hierfür Abschnitt [Boards](https://git.bwinf.de/bwinf-intern/jwinf-aufgaben/-/wikis/HowTo:-Erstelle-eine-(Roboter)-Aufgabe)

## Veterinary
* `contextType: "veterinary"`

### Bausteine

| Bausteinname       | Bild                                                     | Anmerkung                                                                                                                                |
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|withdrawObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_withdrawObject.svg)||
|withdrawNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_withdrawNum.svg)||
|withdrawNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_widthdrawNum_noShadow.svg)||
|dropObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_dropObject.svg)||
|dropNum|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_dropNum.svg)||
|dropNum_noShadow|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_dropNum_noShadow.svg)||
|onObject|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_onObject.svg)||
|onContainer|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_onContainer.svg)||
|containerSize|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_containerSize.svg)||
|nbWithdrawables|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/veterinary_nbWithdrawables.svg)||
|nbInBag|![](https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/nbInBag.svg)||

**Bausteine zum Kopieren**

"withdrawObject","withdrawNum", "withdrawNum_noShadow", "dropObject", "dropNum", "dropNum_noShadow", "withdrawObject", "onObject", "onContainer", "containerSize", "nbWithdrawables", "nbInBag", "forward", "backwards", "turnAround", "left", "right", "obstacleInFront", "obstacleLeft", "obstacleRight"

### itemTypes

| itemType| Bild | Anmerkung|
| ------------------ | -------------------------------------------------------- |:---------------------------------------------------------------------------------------------------------------------------------------- |
|robot|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/veterinary_robot.png" height="60"/>|  |
|beaver|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/beaver.png" width="60"/>|num: 2  |
|wood|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/wood.png" width="60"/>|num: 3  |
|wood_outside|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/wood.png" width="60"/>|num: 5  |
|tree|<img src="https://github.com/bwinf/jwinf-aufgaben-public/blob/main/Bilder/Roboter-Grafiken/tree.png" width="60"/>|num: 4  |
|count_wood||num: 6|
|count_needs||num: 7|

```
         itemTypes: {
            robot: { img: imgPath+"veterinary_robot.png", side: 90, nbStates: 9, isRobot: true,  offsetX: -11, zOrder: 2 },
            beaver: { num: 2, img: imgPath+"beaver.png", side: 70, isContainer: true, zOrder: 0, containerFilter: function(obj) { return obj.isWithdrawable === true; } },
            wood: { num: 3, img: imgPath+"wood.png", side: 60, isWithdrawable: true,  offsetY: 10, zOrder: 1 },
            wood_outside: { num: 5, img: imgPath+"wood.png", side: 60, isWithdrawable: true,  offsetY: 10, zOrder: 1, canBeOutside: true },
            tree: { num: 4, img: imgPath+"tree.png", side: 70, isObstacle: true, offsetY: 5, zOrder: 0 }, 
            count_wood: { num: 6, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isWithdrawable === true;
               }).length;
            }, side: 60, isWritable: true, fontColor: "#01a665", fontBold: true, zOrder: 1, offsetX: 20, offsetY: 17},
            count_needs: { num: 7, value: function(obj) {
               return context.getItemsOn(obj.row, obj.col, function(item) {
                  return item.isContainer === true;
               })[0].containerSize;
            }, side: 60, isWritable: true, fontColor: "#4a90e2", fontBold: true, zOrder: 1, offsetX: -20, offsetY: -17},
         },
```

* Die Endbedinung ist:
    - `checkEndCondition: robotEndConditions.checkContainersFilled`
* Mit `bagSize:` kann bestimmt werden, wie viele Bücher getragen werden können. Falls der Roboter nur ein Buch tragen soll, schreibt man `bagSize: 1`
* Anmerkungen:
    - Für diese Aufgabe stehen Objekte und Container mit Parametern zur Verfügung.
    - Alle Biber müssen für die Endbedingung mit Holz beliefert worden sein. Es darf noch Holz abseits liegen.


## Customizing
Übersetzungen können natürlich auch lokal für Aufgaben angepasst werden. Lokale Definitionen überschreiben immer die der jeweiligen Bibliothek.

1. `languageStrings:` hier können zu allen Blöcken/Messages lokal neue Strings definiert werden. Dies muss in die `task.js` eingefügt werden.
```
            languageStrings: {
                blocklyRobot_lib: {
                    label: {
                        "onObject": "auf Keks",
                        "withdrawObject": "iss Keks",
                    },
                    messages: {
                        successReachExit: "Bravo, der Roboter hat alle Kekse gegessen!",
                        failureReachExit: "Der Roboter hat einige Kekse übersehen."
                    }
                }
            }
```
### Eine Liste aller Erfolgsbedingungen
- ``checkReachExit``
- ``checkPickedAllWithdrawables``
- ``checkPlugsWired``
- ``checkContainersFilled``
- ``checkBothReachAndCollect``
- ``checkLights``
- ``allNumbersWritten``


### Für das Schreiben eigener Endbedinungen ist zu beachten:

```
    var items = context.getItemsOn(iRow, iCol, //auf diese Art können die tiles überprüft werden.
        function(obj) { return obj.isNumber === true; });
```

#### **Zwei Beispiele für Endbedingung:**
 
```
//Für Kontext cards
checkEndCondition: {
    robotEndFunctionGenerator.allFilteredPicked(function (obj) {
        return obj.isSquare === true && !(obj.isCross === true || obj.isStar === true);})
        }
 ```
                     
```
checkEndCondition: function (context, lastTurn) {
    if (lastTurn) {
        for (var iRow = 0; iRow < context.tiles.length; iRow++) {
            var row = subTask.data[subTask.level][subTask.iTestCase].tiles[iRow];
                for (var iCol = 0; iCol < row.length; iCol++) {
                    var items = context.getItemsOn(iRow, iCol, function (obj) {
                        return obj.isBoard === true; });
                    var hasNumber = (items.length != 0);
                    if (hasNumber) {
                        var item = items[0];
                        if (item.value != item.answer) {
                           context.success = false;
                           throw ("Es steht nicht überall die richtige Zahl.");
                        }
                    }
                }
        }
        if (context.isOn(function (obj) {
            return obj.isExit === true;})) {
                context.success = true;
                throw (window.languageStrings.messages.successReachExit);
        } else {
            context.success = false;
            throw (window.languageStrings.messages.failureReachExit)
        }
    }
} 
```