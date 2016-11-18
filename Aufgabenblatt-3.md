#Aufgabe 9:
_Aktualisieren Sie bitte den Statusberichts Ihres Projekts. Er sollte alle Informationen aus
Aufgabe 6 umfassen. Bei der Qualität bräuchte ich mehr Informationen über ihre
projektspezifische Qualitätsdefinition, geplante Maßnahmen, den Stand der Umsetzung
der Maßnahmen und die prognostizierte Qualität am Projektende._

###SEP2, "CommUML", 21.11.2016, Ver. 0.1.2 

###Ampel
* Grün

###Auslieferungsgegenstände
- Quelltext der Anwendung inklusive Anleitung zum Kompilieren und ausführen des Codes (Begonnen)
- Test - Suite als Teil der Codebase inklusive Anleitung zum Durchführen der Tests & Testergebnisse (Begonnen)
- Ressourcen, wie z.B. Icons etc. (Begonnen)
- Server - URL, mit lauffähiger Version auf dem Server, inklusive Deployment Guide und Zugangsdaten für den Server (Begonnen)
- Anleitung zur Nutzung der Software, mit Beschreibung aller Funktionalitäten (Nicht begonnen)
- Troubleshooting Guide, Bug Reports (falls vorhanden), Kontaktdaten zum Einreichen von Bug Reports und Feature requests (Support) (Nicht begonnen)

###Qualitätsdarstellung
Die derzeitige Qualität unseres Produkts entspricht unseren eigenen hohen Maßstäben an funktionale und nicht-funktionale Eigenschaften unserer Software. Dabei legen wir bei den funktionalen Eigenschaften besonderen Wert auf Wartbarkeit und Erweiterbarkeit; bei den nicht-funktionalen Eigenschaften stehen für uns Zuverlässigkeit, Benutzbarkeit und Effizienz im Vordergrund. Auf diese Anforderungen achten wir seit Beginn des Projekts. Da wir in jedem Schritt unsere eigenen Anforderungen überprüfen, erwarten wir, dass das unser fertiges Produkt all diese Punkte erfüllen kann.

**Projektspezifische Qualitätsdefinition**
Nicht-funktionale Eigenschaften
* Codequalität: Funktionalität, Lesbarkeit, Wartbarkeit, Erweiterbarkeit durch: 
 * Einhaltung von Architektur- und Stilkonventionen
 * Ausführliche Kommentierung
 * Verwendung geeigneter Bibliotheken/Frameworks
 * Kohäsion, Kopplung
 * Code Reviews
 * Testing
* Sicherheit
 * Standard Sicherheits-Best-Practices (Input Überprüfung, Sicherheitsstandards auf Codeebene)

Funktionale Eigenschaften
* Erfüllung der geforderten Funktionalität 
 * Ein einfach zu bedienendes, leichtgewichtiges Multiuser-UML-Tool für Klassendiagramme
* Benutzbarkeit
 * Ausführliche Dokumentation/Anleitung durch Guides (siehe Auslieferungsgegenstände)
 * Einsteigerfreundlichkeit durch klare, übersichtliche Benutzeroberfläche
* Effizienz
 * Latenzzeiten unter 50ms (Schätzwert)
 * Ladezeiten für hochgeladene Diagramme: 2s (Schätzwert)
 * Dauer der Konviertierung eines Diagramms in eine downloadbare Datei: 2s (Schätzwert)
* Erweiterbarkeit
 * Mittels geringfügiger Änderungen lassen sich weitere Funktionalitäten für UML-Diagramme hinzufügen
  

**Geplante Maßnahmen**
Die geplanten Maßnahmen ergeben sich aus unserer Qualitätsdefinition: Wir beachten und überprüfen in jedem Schritt der Implementierung unsere eigenen Anforderungen, damit jeder Teil des Produkts die Qualitätsstandards einhält.

**Stand der Umsetzung der Maßnahmen**
Zu diesem Zeitpunkt sind einige der Funktionalitäten noch nicht implementiert, deshalb sind z.B. die Latenzzeiten für den Up- und Download der Diagramme als Dateien nur Schätzwerte. Inwiefern wir diese Werte einhalten können, lässt sich noch nicht mit Sicherheit sagen.
Für alle bereits implementierten Teile des Produkts haben wir uns an unserer Qualitätsdefinition orientiert und sie eingehalten. 

**Prognostizierte Qualität am Projektende**
Unser Ziel ist es, all diese Qualitätsstandards zu erreichen, um ein hochqualitatives Endprodukt ausliefern zu können.

###Probleme
* Kurzzeitige Verzögerung dadurch, dass einige Aufgaben mehr Zeit erforderten als erwartet, dies konnte aber zum Ende des Sprints wieder aufgeholt werden

###Risiken
Siehe Dokument "Risikobetrachtung"

###Projektplan
* Unser Vorgehensmodell ist Scrum als Standardmodell mit der Abwandlung, dass unsere Daily Scrums stattdessen wöchentlich stattfinden, und dafür zu jedem Zeitpunkt Probleme über Slack und Trello kommuniziert werden. Dies hat den Grund, dass wir nicht Vollzeit an der Aufgabenstellung arbeiten, wie sonst bei Scrum üblich.
* Scrum Master: Falco Winkler, Aufgaben ist die Kontrolle des Scrum Ablaufs (Rolle
kann im Verlauf auch an jemand anderes gehen)
* Product Owner: Alena Störmer, Aufgaben unter anderem der Kontakt zu
Professor Zukunft (Rolle kann im Verlauf auch an jemand anderes gehen)
* Scrum Development Team: Alle, die nicht Scrum Master sind
* Agiles Board: Trello
* Kommunikation: Slack
* 3-wöchige Sprints, jeweils zwischen den Praktikumsterminen:

####1. Sprint: Semesterstart - 11.10.2016
* Server konfigurieren (Florian Nehmer) _(Erledigt)_
* Grober Front-End Rahmen: Wie funktioniert das Zeichnen; Framework/Bibliotheken (Alena Störmer) _(Erledigt)_
* Git Benutzung für alle klären (Falco Winkler) _(Erledigt)_
* Wie werden Daten in einer Session gehalten? (mittels Hazelcast?) (Philipp Goemann) _(Erledigt)_
* Spring als Framework (Carolin Dohmen) _(Erledigt)_
* Klassendiagramme erstellen können (Falco Winkler) _(Erledigt)_
* UML-Entitäten festlegen (Lukas Reinkemeier) _(Erledigt)_
* Ziel: Alles ist so eingerichtet, dass wir damit weiterarbeiten können _(Erreicht)_

####2. Sprint: 12.10.2016 - 01.11.2016
* Build-and-Deploy-Tool auswählen (Florian Nehmer) _(Erledigt)_
* Menüs darstellen (Carolin Dohmen) _(Erledigt)_
* Darstellungslogik entwickeln (Falco Winkler, Alena Störmer) _(Erledigt)_
* Testumgebung entwickeln (Philipp Goemann) _(Erledigt)_
* Datenverwaltung auf dem Server (Lukas Reinkemeier) _(Erledigt)_

####3. Sprint: 02.11.2016 - 22.11.2016
* Speicherung, Hochladen von Dateien (Carolin Dohmen) _(Begonnen)_
* Klassen im Diagramm bearbeitbar machen (Lukas Reinkemeier) _(Erledigt)_
* Synchronisation (Falco Winkler) _(Erledigt)_
* Tests verfeinern (Florian Nehmer, Alena Störmer) _(Begonnen)_
* Dokumentation (Philipp Goemann) _(Begonnen)_

####4. Sprint 23.11.2016 - 13.12.2016
* Content Pflege (Lukas Reinkemeier, Florian Nehmer) _(Nicht begonnen)_
* Bugfixing (Alena Störmer, Carolin Dohmen) _(Nicht begonnen)_
* Testing (Philipp Goemann, Falco Winkler) _(Nicht begonnen)_


#Aufgabe 10:
_Fügen sie allen Dokumenten (auch Plänen etc.) Konfigurationsinformationen hinzu. Autor,
Status und Version sind hier mindestens gefordert._

#Aufgabe 11:
_Aktualisieren Sie den Prototypen Ihres Systems. Abzugeben ist ein elektronischer Zugriff
auf das System (URL o.ä)._

http://141.22.29.140/draw
