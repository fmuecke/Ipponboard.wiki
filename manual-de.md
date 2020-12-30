% *Ipponboard* Wettkampfanzeige
% **Version 1.6**

# Allgemeines zu *Ipponboard*

## Lizenzbedingungen
  
> Ipponboard Copyright © 2009-2018 Florian Mücke.
>   
> **Ipponboard darf frei auf beliebig vielen Rechnern verwenden und das
> Programm in unveränderter Form unentgeltlich an Dritte weitergeben werden.** 
>
> [Creative Commons Lizenz: Namensnennung-Keine Bearbeitung 3.0 Unported](license.html)  
>
> Die Lizenzen für die Drittanbieterkomponenten sind im 
> [Anhang](#Anhang_3rdParty) angegeben und zudem im Ordner `Licenses` 
> des Ipponboard-Installationspfades abgelegt.

## Danksagung
Mein besonderer Dank gilt folgenden Leuten, die maßgeblich zur Entstehung beigetragen haben:

- Heini Schäfer – für die Idee, den Ansporn, die Kritik und das Know-How
- Meiner Frau Anja für ihre Geduld
- Christophe Henry – für `boost::msm`
- sowie folgenden Vereinen für Vertrauen und Feedback: 
 TSV Königsbrunn, Post SV Telekom Augsburg, TSV Peiting, TSV München-Grosshadern, 
 DJK Ingolstadt, PSV München, TSV Mainburg, uvm.

## Systemvoraussetzungen
Um die Wettkampfanzeige nutzen zu können gelten folgende Hard- und Softwareanforderungen:

- Computer mit mind. Windows 7 mit externem Monitoranschluss (vorzugsweise
 ein Laptop)
- Fernseher oder großen Computerbildschirm für die sekundäre Anzeige
- Verbindungskabel Computer $\leftrightarrow$ Zweitbildschirm
- optional: 
	- USB-Gamepad zur Steuerung der Anzeige (z.B.Saitek P380)
	- Lautsprecher für das Mattensignal (kann aber auch per Audiokabel 
		über den Fernseher wiedergegeben werden)

## Änderungshistorie
Informationen über die Inhalte (Änderungen, Bugfixes) der letzten Versionen finden sich auf folgender Seite: [Changes](Changes.html)

## Feedback
> *Eure Meinung zählt!*

Wir finden zwar, dass das Anzeigesystem schon ziemlich toll ist,
trotzdem ist es sicher nicht fehlerlos und an der einen oder anderen
Ecke bestimmt noch nicht perfekt. *Bitte helft mit es zu verbessern!*

- Bringt eure Ideen und Vorschläge ein
- Probiert es in eurem Verein aus
- Sagt euren Freunden Bescheid
- Informiert uns über Fehler und Probleme mit der Bedienung

## Kontakt

Fragen oder Verbesserungsvorschläge können an die folgenden Stellen gerichtet werden:

> Homepage: <http://www.ipponboard.info>  
> Bugtracking: [https://bitbucket.org/fmuecke/ipponboard/issues](https://bitbucket.org/fmuecke/ipponboard/issues)  
> E-Mail: [ipponboardinfo ât gmail.com](mailto:ipponboardinfo@gmail.com)  


# Funktionsweise & Einstellungen
Ipponboard ist ein fortschrittliches Anzeigesystem für die Verwaltung von 
Kampfzeit und  -punkten, das speziell für den Judowettkampf entwickelt 
wurde. Bei der Entwicklung wurde und wird auf die folgenden Punkte 
besonderes Augenmerk gelegt:
  
- ausgezeichnete Lesbarkeit
- einfache Bedienung
- unkomplizierter Einsatz
 
Das Programm wird prinzipiell von einem PC (Laptop) aus bedient und mit Maus 
oder Gamepad gesteuert. Ipponboard verwaltet zwei Anzeigen, eine externe für 
die Kämpfer/Betreuer/Publikum und eine für die Zeitnehmer. Die Anzeige der 
Zeitnehmer ist dabei gespiegelt, damit sie besser zu den Kämpfern zugeordnet 
werden kann.


## Anzeigen
Ipponboard verwendet zwei angepasste Anzeigen um den Bedienern auf der einen und den Kämpfern/Kampfrichtern und Zuschauern auf der anderen Seite den bestmöglichen Komfort zu bieten.

Jede Anzeige besteht im Wesentlichen aus fünf Bereichen: 

- Kampfzeit: Diese befindet sich am unteren Rand der Anzeige. Ist der Kampf 
  unterbrochen wird die Kampfzeit rot dargestellt, ansonsten gelb.
- Wertungen: Die Wertungen sind auf der Seite des jeweiligen Kämpfers 
  gruppiert und in der jeweiligen Farbkombination gehalten (Weiß auf Blau 
  bzw. Schwarz auf Weiß). Die Strafen sind durch rote Punkte symbolisiert.
- Haltegriffzeit 
- Kampfinformationen (Mattennummer, aktuelle Gewichtsklasse)
- Namen der Kämpfer


### Primäre Anzeige

Die primäre Anzeige dient als zentrale Steuereinheit für den 
Ipponboard-Bediener. Auf ihr sind alle Informationen verfügbar und 
einstellbar:

- Kampf- und Haltegriffzeit starten/stoppen/(zurück-)setzen
- Kampf zurücksetzen
- Namen der Kämpfer ändern
- Wertungen setzen/zurücknehmen
- Kampfinformationen (Mattennummer, aktuelle Gewichtsklasse) ändern

![](images/primary_view-DE.jpg)

### Sekundäre (externe) Anzeige

Im Unterschied zur primären Anzeige werden auf der sekundären nur die für 
das Kampfgeschehen wesentlichen Details angezeigt:

- nur die Wertungen bis Waza-ari (Ippon wird blinkend darübergelegt)
- nur die aktiven Strafen
- nur die aktive Haltegriffzeit

Zudem reagiert die sekundäre Anzeige nicht auf Eingaben mit der Maus.

> *Tipp:* (De-)Aktivieren lässt sich die sekundäre Anzeige über den Hotkey 
`F2`.

Ob die zweite Anzeige beim Programmstart gleich angezeigt werden soll, oder 
auf welchem Bildschirm diese ausgegeben wird, lässt sich in den 
Programmeinstellungen festlegen.

Wie man den Rechner für den Zweischirmbetrieb („Dual-View“) konfigurieren 
kann, ist im Anhang [Computer für Zweischirmbetrieb 
vorbereiten](#Anhang_DualView) nachzulesen.

![](images/secondary_view-2-DE.jpg)


## Programmeinstellungen

Die Programmeinstellungen finden Sie im Anwendungsmenü unter Einstellungen. 
Sie bieten den Zugriff auf verschiedene allgemeine Optionen zur Anpassung 
des Programms:

- Sekundäre Anzeige konfigurieren
- Farben und Schriftart für den Info-Bereich ändern
- Farben für Kämpfer/Wertungen ändern
- TODO:Schriftart für die Kampfzeit ändern
- Sounddatei für das Signal des Zeitnehmertisches auswählen
- TODO: Standardeinstellungen wiederherstellen

![](images/Einstellungen_Allgemein.png)

Neben den allgemeinen Optionen lassen sich im Einstellungsmenü auch die 
Knöpfe des Gamepads neu belegen.

![](images/Einstellungen_Eingabe.png)


# Anhang

## Hilfestellung zu gängigen Problemen (Troubleshooting)
### Computer für Zweischirmbetrieb vorbereiten {#Anhang_DualView}

Beim der Konfiguration des zweiten Bildschirms am Computer sind folgende
Punkte unbedingt zu beachten:

-   *Desktop erweitern*

    Damit der zweite Bildschirm im Programm verwendet werden kann, muss
    er als erweiterter Desktop konfiguriert werden. Die eingestellte
    Auflösung spielt dabei keine Rolle, diese wird vom Programm
    automatisch erkannt und der Inhalt entsprechend skaliert. Falls die
    Darstellung auf dem Zweitmonitor nicht korrekt ist, kann sie in den
    Programmeinstellungen auch händisch eingestellt werden. Dies
    erfordert jedoch einen Neustart des Programms.

-   *Störungen abschalten*

    Bitte darauf achten, dass sich der Computer während der Benutzung
    nicht automatisch Schlafen legt (Standby) oder sich der
    Bildschirmschoner einschaltet. Dies kann bei neueren
    Computermodellen vermieden werden, indem man diese in den
    Präsentationsmodus schaltet.
	
## Drittanbieterkomponenten {#Anhang_3rdParty}
Ipponboard verwendet folgende Drittanbieterkomponenten, die unter den 
angegebenen Arten lizensiert sind.

- Qt Framework, [www.qtproject.org](http://www.qtproject.org)   
	[LGPL](licenses/Qt/LICENSE.LGPL), 
	[LGPL Exception](licenses/Qt/LGPL_EXCEPTION.txt), 
	[Qt License Agreement](licenses/Qt/.LICENSE-DESKTOP)

- Boost C++ libraries, [www.boost.org](http://www.boost.org)  
	[Boost Software License](licenses/boost/LICENSE_1_0.txt)

- Microsoft Visual C++ CRT  
	[Visual Studio 2013 Redistributables License](licenses/MSVC/redist.txt)

- JsonCpp, [github.com](https://github.com/open-source-parsers/jsoncpp)    
	[MIT License](licenses/jasoncpp/LICENSE)

- Sounddateien: Public Domain 2003

- FamFam Flag icons, [www.famfamfam.com](http://www.famfamfam.com/archive/flag-icons-released/)  
	[by Mark JamesPublic Domain](licenses/flags/readme.txt)

- Fugue Icons, [Yusuke Kamiyamane](http://p.yusukekamiyamane.com/)    
	[Creative Commons Attribution 3.0 license](http://creativecommons.org/licenses/by/3.0/), 
	[copyright.txt](licenses/Fugue-iconset/copyright_fugue.txt),
	[README.txt](licenses/Fugue-iconset/README.txt)

- Tinytoml, [tinytoml](https://github.com/mayah/tinytoml)  
	[BSD 2-clause](licenses/tinytoml/LICENSE)