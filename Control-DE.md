# Steuerung
Ipponboard kann mit den folgenden Eingabegeräten bedient werden:

- Maus
- Tastatur
- Gamepad

Auch wenn die Steuerung mittels Maus sehr intuitiv und eingängig ist, haben 
unsere Erfahrungen gezeigt, dass mit dem Gamepad ein wesentlich 
entspannteres Bedienen möglich ist. Daher möchten wir euch die Steuerung mit dem Gamepad mit folgenden Gründen besonders ans Herz legen:

**Vorteile der Gampad-Steuerung** 
 
1.	*Alles im Griff*

    Mit einem handelsüblichen USB-Gamepad kann auf alle wesentlichen
    Funktionen per Knopfdruck zugegriffen werden - egal ob
    Haltegriffanzeige, Kampfzeit, Wertungen oder Strafen. Dabei ist die
    linke Hand für den linken Kämpfer und die rechte für den rechten
    zuständig.

2.	*Volle Konzentration auf das Kampfgeschehen*

    Der Blick muss nicht ständig zwischen Anzeigetafel und Matte hin-
    und herwechseln. Punkte können direkt eingegeben werden und es muss
    nicht ständig der Mauszeiger gesucht und umständlich auf das
    Wertungssymbol geschoben werden. Ein Knopfdruck und ein
    gelegentlicher flüchtiger Kontrollblick reichen völlig aus.

3.  *Entspannt zurücklehnen*

    Das Beste daran: man kann sich ganz entspannt auf dem Stuhl
    zurücklehnen, anstatt konzentriert und angespannt vor der Maus zu
    sitzen.

4. 	*Coolness-Faktor*

    Für den Einsatz bei der Jugend sollte man den “Coolness-Faktor”
    nicht unterschätzen - so bedienen will wirklich jeder!

## Aufbau der Steuerung

### Maus-Steuerung

Das Programm kann komplett mit der Maus gesteuert werden. Hierfür muss 
lediglich auf die jeweiligen Felder in der primären (eingebetteten) Anzeige 
oder auf die entsprechenden Knöpfe in der Oberfläche geklickt werden.

#### Punkte vergeben und zurücknehmen
Um Punkte zu vergeben bzw. diese wieder zurückzunehmen muss lediglich in das 
jeweilige Feld geklickt werden. Dabei gilt Folgendes:

Maustaste | Aktion
----- | ------
links | Wertung geben
rechts | Wertung zurücknehmen

#### Zeit starten/stoppen (Hajime/Matte)
Die Kampfzeit kann mit Linksklick gestartet (gelb) und gestoppt (rot) werden. 

#### Haltegriffzeit starten/stoppen (Osaekomi / Toketa)
Zum Starten der Haltezeit muss auf das „00“-Feld neben der Sanduhr geklickt 
werden. Der Haltegriff wird hierbei zunächst automatisch für Blau angezeigt. 
Über das Kontextmenü dieses Feldes (Rechtsklick) kann der Haltegriff dann 
Weiß zugeordnet werden, falls nötig.

Erneutes Anklicken des Feldes mit links stoppt die Haltegriffzeit.

Die Zeit wird jetzt so lange angezeigt, bis entweder erneut ein Haltegriff ausgelöst wird, oder die Hauptzeit nach Anhalten wieder läuft (=Hajime).

### Gamepad-Steuerung

#### Tasten einstellen
![](images/p380.jpg)

#### Punkte vergeben und zurücknehmen
Die Punkte werden über die beiden Analog-Sticks vergeben. Dabei entsprechen 
beim blauen Kämpfer folgende Richtungen den jeweiligen Punkten:

![](images/Analogstick.png)

 Wertung         | Taste 
---------------- | ----- 
 + Ippon         | nach oben 
 - Ippon         | nach unten 
 + Waza-ari      | rechts oben
 - Waza-ari      | links unten
 + Yuko          | rechts                                
 - Yuko          | links                        
 + Shido         | links oben
 - Shido         | rechts unten
 +/-Hansokumake  | Stick drücken

Für den weißen Kämpfer sind die Richtungen einfach spiegelverkehrt.

> *Vorsicht:* Bitte beachten Sie, wie die jeweiligen Achsen des Gamepads 
> konfiguriert sind. Eventuell müssen diese in den Einstellungen invertiert 
> werden.
> 
> *Tipp:* Um herauszufinden, wie das jeweilige Gampad ausgerichtet ist, kann
> man das mitgelieferte Programm `GamepadDemo.exe` verwenden. Dort sieht man, 
> wie die jeweiligen Achsen ausgerichtet sind und wie die Knöpfe intern
> nummeriert sind.

#### Zeit starten/stoppen (Hajime/Matte)
Die Hauptzeit wird mittels der `Nach-Unten`-Taste des Drehkreuzes des 
Gamepads gestartet oder gestoppt.

#### Haltegriffzeit starten/stoppen (Osaekomi / Toketa)
Die Haltegriffzeit wird in der Standardeinstellung durch Drücken der 
hinteren oberen Feuertaste (`Knopf 7` und `Knopf 8`) gesetzt. Dabei ist die 
linke für den blauen und die rechte für den weißen Kämpfer.
Durch nochmaliges Drücken der Haltegrifftaste wird der Haltegriff angehalten 
(Toketa). 

Wird die Taste des anderen Kämpfers gedrückt, kann umgeschaltet werden und der Haltegriff gilt dann für diesen.

#### Haltegriffzeit zurücksetzen
Die erste Version konnte die Zeit automatisch bei Hajime oder erneutem 
Osaekomi zurücksetzen. Da dies aber nicht unbedingt dem gewohnten 
Bedienverhalten einer Anzeige entspricht, wurde das Verhalten dahingehend 
geändert, dass die Haltegriffzeit nun manuell zurückgesetzt werden kann und 
muss. Dies erfolgt mit den hinteren unteren Feuertasten.

#### Komplette Anzeige zurücksetzen
Um alle Werte zurückzusetzen, müssen die dafür definierten Knöpfe 
gleichzeitig gedrückt werden.

## Besonderheiten

### Sono-mama / Yoshi
Für *Sono-mama* muss man während eines Haltegriffs Matte drücken. Die 
Haltegriffzeit wird dann grau markiert (angehalten). Durch Drücken der
jeweiligen Haltegrifftaste kann der Haltegriff wieder aufgenommen werden 
(*Yoshi*).

![](images/Ablaufdiagramm.jpg)