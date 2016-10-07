# Aufgabe 1
_Stellen Sie sich bitte gegenseitig im Team vor. Erstellen Sie eine Liste der Teammitglieder,
die alle relevanten Informationen enthält und an jedes Teammitglied (und an mich :))
verteilt wird. Abzugeben ist die Liste!_

* Alena Störmer | 01578/6881987 | alena.stoermer@haw-hamburg.de | Qualitätsbeauftragte
* Carolin Dohmen | 0178/5803011 | carolin.dohmen@haw-hamburg.de | Technisches Design (Softwarearchitektur)
* Lukas Reinkemeier | 01578/4515112 | lukas.reinkemeier@haw-hamburg.de | Fachliches Design
* Falco Winkler | 0152/57690878 | falco.winkler@haw-hamburg.de | Projektleiter
* Florian Nehmer | 01515/8417565 | florian.nehmer@haw-hamburg.de | Infrastrukturbeauftragter
* Philipp Goemann | 01511/2149561 | philipp.goemann@haw-hamburg.de | Testleiter

# Aufgabe 2
_Erstellen Sie einen Projektplan. Was muss noch gemacht werden, wer macht es bis
wann? Beschreiben Sie ihr Vorgehensmodell. Beschreiben Sie die vergebenen Rollen
(mindestens Projektleiter, Chefdesigner (fachlich, technisch), Qualitätsbeauftragter,
Infrastrukturverantwortlicher).
Abzugeben ist der Plan und eine Beschreibung des Vorgehensmodells (Bezeichnung
eines Standardmodells oder sonst detaillierte Beschreibung)._

##Projektplan
* Unser Vorgehensmodell ist Scrum als Standardmodell mit der Abwandlung, dass unsere Daily Scrums stattdessen wöchentlich stattfinden, und dafür zu jedem Zeitpunkt Probleme über Slack und Trello kommuniziert werden. Dies hat den Grund, dass wir nicht Vollzeit an der Aufgabenstellung arbeiten, wie sonst bei Scrum üblich.
* Scrum Master: Falco Winkler, Aufgaben ist die Kontrolle des Scrum Ablaufs (Rolle
kann im Verlauf auch an jemand anderes gehen)
* Product Owner: Carolin Dohmen, Aufgaben unter anderem der Kontakt zu
Professor Zukunft (Rolle kann im Verlauf auch an jemand anderes gehen)
* Scrum Development Team: Alle, die nicht Scrum Master sind
* Agiles Board: Trello
* Kommunikation: Slack
* 3-wöchige Sprints, jeweils zwischen den Praktikumsterminen:

###1. Sprint: Semesterstart - 11.10.2016
* Server konfigurieren
* Kommunikation zwischen Client und Server, Websockets müssen funktionieren
* Grober Front-End Rahmen: Wie funktioniert das Zeichnen; Framework/Bibliotheken
* Git Benutzung für alle klären
* Wie werden Daten in einer Session gehalten? (mittels Hazelcast?)
* Spring als Framework
* Klassendiagramme erstellen können
* Syntax für zu speichernde Dateien festlegen
* Ziel: Alles ist so eingerichtet, dass wir damit weiterarbeiten können

###2. Sprint: 12.10.2016 - 01.11.2016
* Build-and-Deploy-Tool auswählen
* Menüs darstellen
* Testumgebung entwickeln
* Datenverwaltung auf dem Server

###3. Sprint: 02.11.2016 - 22.11.2016
* Speicherung, Hochladen von Dateien
* Synchronisation
* Tests verfeinern

###4. Sprint 23.11.2016 - 13.12.2016
* Content Pflege
* Bugfixing
* Testing

##Rollen
* Qualitätsbeauftragte: Alena Störmer: Der Qualitätsbeauftragte ist verantwortlich für die Durchführung der verschiedenen Maßnahmen zur Qualitätssicherung. Umfang und Art dieser Maßnahmen werden zu Anfang im Team abgestimmt. Dies sind üblicherweise Reviews aller wichtigen Projektdokumente (z.B. Lastenheft, Entwurfsdokumente, Sourcecode) sowie verschiedene Teststufen (Entwicklertest, Integrationstest, Systemtest). Zur Durchführung dieser Maßnahmen gehört zwingend die Vorbereitung und nachvollziehbare Dokumentation der Ergebnisse. Sämtliche Q-Aktivitäten sind im Projektplan vorzusehen und deren gewissenhafte Ausführung zu überwachen. In unserem Projekt orientieren wir uns für die Aufgabenverteilung an dieser Definition. [Quelle](https://wiki.rz.hochschule-trier.de/index.php/Durchführung_eines_Softwareprojekts#Qualit.C3.A4tsbeauftragter)

* Softwarearchitekt (Technisches Design): Carolin Dohmen: Ein Softwarearchitekt entwirft den Aufbau von Softwaresystemen und trifft grundlegende Entscheidungen über das Zusammenspiel ihrer diversen Komponenten.
Ein Softwarearchitekt betrachtet das Softwaresystem von einer abstrakteren Ebene als ein Programmierer, welcher mit der Implementation des vom Architekten erstellten Entwurfs betraut ist. Je nach Team können die Rollen des Softwarearchitekten und des Programmierers von verschiedenen oder auch von denselben Personen wahrgenommen werden. In unserem Projekt orientieren wir uns für die Aufgabenverteilung an dieser Definition, wobei das technische Design sich hier auf die technische Architektur bezieht. [Quelle](https://de.wikipedia.org/wiki/Softwarearchitekt)

* Softwarearchitekt (Fachliches Design): Lukas Reinkemeier: Ein Softwarearchitekt entwirft den Aufbau von Softwaresystemen und trifft grundlegende Entscheidungen über das Zusammenspiel ihrer diversen Komponenten.
Ein Softwarearchitekt betrachtet das Softwaresystem von einer abstrakteren Ebene als ein Programmierer, welcher mit der Implementation des vom Architekten erstellten Entwurfs betraut ist. Je nach Team können die Rollen des Softwarearchitekten und des Programmierers von verschiedenen oder auch von denselben Personen wahrgenommen werden. In unserem Projekt orientieren wir uns für die Aufgabenverteilung an dieser Definition, wobei das fachliche Design sich hier auf die Funktionalität der Software bezieht. [Quelle](https://de.wikipedia.org/wiki/Softwarearchitekt)

* Projektleiter: Falco Winkler: Der Projektleiter ist für die operative Planung und Steuerung des Projektes verantwortlich. Er ist in diesem Zusammenhang für das Erreichen von Sach- und Terminzielen im Rahmen des Projekts zuständig. Im Bereich der Planung legt er Ziele sowie benötigte Ressourcen für deren Erreichung fest.
Weil es sich hier um eine hierarchiefreie Projektgruppe handelt sind alle Gruppenmitglieder gleichberechtigt, sie tragen gemeinsam die Verantwortung für das Projektergebnis. Dem Projektleiter kommt hier die Rolle eines Moderators, oft auch die des Initiators zu. Eine der Hauptaufgaben des Projektleiters ist außerdem der Umgang mit den Gruppenmitgliedern. [Quelle](https://de.wikipedia.org/wiki/Projektleiter)

* Infrastrukturbeauftragter: Florian Nehmer: Überwachung und Zusammenfügen der Einzelteile des Projekts

* Testleiter : Philipp Goemann: Beaufsichtigung der Implementierung und Durchführung der Tests


# Aufgabe 3
_Erstellen Sie (sofern noch nicht vorliegend) einen ersten Prototypen Ihres Systems.
Abzugeben ist ein elektronischer Zugriff auf das System (URL für ein apk oder so)_

# Aufgabe 4
_Erstellen Sie bitte einen Statusberichts Ihres Projekts. Er sollte folgende Informationen enthalten:_
* _„SEP2“, Projektname, aktuelles Datum und Version_
* _Ampel als Statusdarstellung des Gesamtprojektzustands (Rot oder Gelb oder Grün)_
* _Alle Auslieferungsgegenstände (was geben sie am Ende ab?) und jeweils einen Status_
 _(z.B. "Nicht begonnen", "Fertig", "Begonnen")_
* _Qualitätsdarstellung: Wie sieht es mit der Qualität aus (Zustand)?_
* _Probleme (sofern vorhanden):Teamprobleme, Planverzögerungen, sonstiges_
* _Risiken des Projekts_

##SEP2, "CommUML", 07.10.2016, Ver. 0.1.0 

##Ampel
* Grün

##Auslieferungsgegenstände
* Quelltext (Begonnen)
* URL (Nicht begonnen)
* Anleitung (Nicht begonnen)
* Dokumentation (Begonnen)

##Qualitätsdarstellung
* Top!

##Probleme
* Keine: Aufgaben des ersten Sprints erledigt

##Risiken
* Aufwand falsch eingeschätzt
* Nicht rechtzeitig fertig
* Schlechte Kommunikation