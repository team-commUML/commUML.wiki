24.05.2016

Anwesend: Finn Meyer, Falco Winkler, Philipp Goemann, Lukas Reinkemeier, Alena Störmer

Projektname: CommUML

###Fachlich/inhaltlich
-  UMLTool nach Vorgaben der Aufgabenstellung: Klassendiagramme, leicht erweiterbar
-  Projekte werden nicht von uns gespeichert, können aber vom Nutzer runtergeladen oder als
PNG gespeichert werden
-  Lokal gespeicherte Dateien können hochgeladen und der Link geteilt werden, alle können
dann daran arbeiten (Vorlage: TitanPad)
- Keine Registrierung, keine langfristige Speicherung/Persistierung, nur
neu/laden/speichern(lokal)/als PNG
-  Zusammenarbeit angelehnt an Google Docs: paralleles Arbeiten mehrerer Nutzer an
gleichem Dokument
-  Bei jeder Änderung wird das Dokument für alle sichtbar geändert
-  Benutzeroberfläche angelehnt an Visual Paradigm
-  Keine Exportfunktion für andere Dateitypen (z.B. Visual Paradigm)

###Technisch
-  Eigene Syntax entwickeln, um Dateien einlesen und ausgeben zu können (analog zu print() in
GKA)
-  Einschränkungen für Zusammenarbeit (z.B.: Es darf immer nur eine Person zur Zeit eine
Klasse bearbeiten)
-  Nicht jede Funktionalität selbst schreiben
-  UML als einfache Datenobjekte die verschoben werden
-  Als Browsertool/Website
-  Front-End: HTML, CSS
-  Editor: JavaScript
-  Java Server
-  WebSockets damit Server und Client Dokument aktualisieren ohne jedes Mal neu zu laden
etc.
-  Tomcat Server schon vorhanden. Dort die UML-Objekte als Datenobjekte erzeugen, die vom
Nutzer bewegt werden können

###Projektplanerisch
-  Optionen für Projektplan werden am Donnerstag in der Vorlesung vorgestellt, deshalb auf
später verschoben
-  Grobe/vorläufige Unterteilung der Aufgaben:
-  Applikation für Server muss programmiert werden
-  Webanwendung: Logik (JavaScript für Darstellungslogik: Wenn Server was schickt muss es
dargestellt werden, und Frontend)
-  Benutzerfreundlichkeit/User experience

###Bis nächstes Mal
* Aufgabenteilung, Projektplan überlegen