## Begriffe
**repo** - git repository, der Git-Eintrag in dem Unsere Arbeiten gespeichert werden

**branch** - Verzweigung des source codes. Änderungen die auf einem Branch gemacht werden, haben zunächst nur auf diesem "Zweig" Auswirkungen

**master branch** - Der Hauptzweig des repos. Hier sollten nur lauffähige Stände reinkommen.

**merge** - das zusammenführen zweier zweige

**pull request** - die Anfrage zum merge in den master branch

**code review** - das prüfen auf Sauberkeit, Verbesserungsmöglichkeiten und Korrektheit des codes durch ein Teammitglied

**commit** - Der Aktuelle arbeitsstand wird als "Wiederherstellungspunkt" markiert. Zu dem könnt ihr jederzeit zurück springen, und man kann genau sehen, was bei jedem commit gemacht wurde.


Um eine Kopie des repos zu erhalten:

`git clone https://github.com/team-commUML/commUML.git`
# Arbeitsablauf
Wir haben uns für **feature based branching** entschieden.

Ein Arbeitsablauf sollte demnach wie folgt aussehen:

1. Ziehen der Tasks in trello in die Spalte "Doing" (**wichtig**, damit nicht doppelt an irgendwas gearbeitet wird)
2. Erstellen eines branches mit einem deskriptiven namen
`git branch <branchname>`
zum Beispiel `git branch glitzerne-klassendiagramme` für ein neues feature
oder
`git branch issue-#1` wenn ihr ein issue aus git hub behebt
oder auch `git branch neue-bibliothek-test` wenn eine Bibliothek getestet wird oder so.
Wichtig ist dass durch den Namen deutlich wird woran gearbeitet wird
3. wechseln auf den neu erstellten branch
`git checkout <branchname>`
4. Bearbeiten des sourcecodes, hinzufügen der Dateien...
5. Hinzufügen der Änderungen zu git
`git add <filename>`
6. Commiten der Änderungen
`git commit -m "<commit-nachricht>"`
Die Commit - Nachricht sollte ein kurzer Text sein, in dem Ihr kurz erklärt was ihr gemacht habt.
7. `git push origin <branchname>` 
Dies lädt eure Änderungen in Github hoch, erstmal nur in den von euch erstellten branch.
Nun müssen die Änderungen in den Hauptzweig eingewebt, "gemerged" werden.
8. Ziehen der Trello - Karten in "Review"
9. Erstellen eines pull requests


- in der git-Weboberfläche auf den von euch erstellten Branch klicken
- auf "pull request" klicken
- Titel und Beschreibung für den pull request eingeben
- "Create pull request" anklicken
10. die Änderungen können nun von einem anderen team-member geprüft und in den master branch gemerged werden. ("Merge Pull request")

# Issues / Bugs

Wird ein Fehler oder ein Problem entdeckt, sollte er unter dem Reiter "Issues" der Github Oberfläche eingetragen werden. Dies erzeugt automatisch eine Karte im Trello - Board.