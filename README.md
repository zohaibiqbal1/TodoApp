# Todo App - Aufgabenverwaltung (Feature Layout)
Eine einfache Anwendung zur Verwaltung von Aufgaben.

## Funktionen
- Aufgaben erstellen
- Aufgaben anzeigen
- Aufgaben verwalten

## Szenario 1 - Theoriefragen

### 1. Working Directory, Staging Area und Repository
Das Working Directory ist das Arbeitsverzeichnis, in dem Dateinen bearbeitet werden.
Die Staging Area enthält Änderungen, die für den nächsten Commit vorgemerkt wurden.
Im Respository werden die Commits und die Versionsgeschichte gespeichert.

### 2. Warum müssen Dateien mit git add vorgemerkt werden?
Mit git add bestimmt man, welche Änderungen in den nächsten Commit passieren sollen.

### 3. Welche Informationen werden in einem Commit gespeichert?
Ein Commit enthält den Projektstand, Autor, Datum und Uhrzeit, eine Commit-ID, eine Commit-Nachricht und eine Referenz auf den vorherigen Commit.

## Szenario 2 - Theoriefragen

### 1. Was zeigt git diff an?
git diff zeigt die Unterschiede zwischen dem aktuellen Stand und dem letzten Commit (im Working Directory)

### 2. Unterschied zwischen git diff und git diff --staged
git diff zeigt noch nicht vorgemerkte Änderungen. git diff --staged zeigt Änderungen, die bereits in der Staging Area liegen.

### 3. Warum sind aussagekräftige Commit-Nachrichten wichtig?
Sie helfen dabei, Änderungen in der Verionsgeschichte zu verstehen.

## Szenario 3 -Theoriefragen

### 1. Unterschied zwischen git restore und git restore --staged
git restore verwirft Änderungen im Working Directory und stellt den Stand des letzten Commit wieder her.
git restore --staged entfernt Änderungen aus der Staging Area, behält sie aber im Working Dorectory.

### 2. Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?
Bei git restore gehen alle nicht comitteten Änderungen an der betroffenden Datei verloren.

## Szenario 4 - Theoriefragen

### 1. Warum arbeitet man mit Branches?
Branches ermöglichen, neue Funktionen oder Änderungen unabhängig von Hauptprojekt zu entwickel. Dadurch bleibt der Hauptbrach (main) unverändert, bis die Änderungen ferig sind.

### 2. Was passiert mit den Dateien, wenn man zwischen Branches wechelt?
Git passt die Dateien im Working Directory an den ausgewählten Branch an. Man sieht dann den Dateistand, der in diesem Branch gespeichert ist.

### 3. Welche Vorteile bietet die Arbeit mit Branches?
- Neue Funktionen können unabhängig entwickelt werden
- Hauptbranch bleit stabil
- Änderungen können getestet werden, bevor sie übernommen werden
- Mehrere Personen können parallel an unterschiedlichen Finktionen arbeiten

## Szenario 5 - Theoriefragen

### 1. Was macht ein git merge?
git merge führt Änderungen eines anderen Branches mit dem aktuellen Branch zusammen.

### 2. Was ist ein Fast-Forward-Merge?
Wenn der aktuelle Branch keine eigenen neuen Commits seit der Abzweigung erhalten hat, ist FFM möglich. Git verschiebt den Branch-Zeiger auf den neuesten Commit.

### 3. Warum sollte man einen Branch nach dem Merge löschen?
Da ein abgeschlossener Feature-Branch nicht mehr benötigt wird. Dadurch bleibt die Brach-Übersicht übersichtlich.

## Szenario 6 - Theoriefragen

### 1. Wann entsteht ein Merge-Konflikt?
Wenn zwei Branches dieselbe Stelle einer Datei unterschiedlich verändern und Git diese Änderungen nicht automatisch zusammenführen kann.

### 2. Kennzeichnung - Git widersprüchliche Änderung
- < HEAD: Beginn der Änderung des aktuellen Branches
- = Trennt die unterschiedlichen Versionen
-   brach-name: Ende der Änderungen des anderen Branches

### 3. Wie löst man einen Merge-Konflikt?
Man öffnet die Datei, entscheidet welche Änderung übernommen werden soll und entfert die Markierungen. Danach speichert man die Datei, führt git add aus und schließt den Merge mit git commit ab.

## Szenario 7 - Theoriefragen

### 1. Was macht git revert?
git revert macht die Änderungen eines früheren Commits rückgängig, indem ein neuer Commit erstellt wird.

### 2. Warum wird dabei ein neuer Commit erstellt?
Man sieht sowohl die ursprüngliche Änderung als auch deren Rückgängigmachung.

### 3. Was ist der Unterschied zwischen revert und reset?
revert erstellt einen neuen Commit, der Änderungen rückgängig macht. reset verschiebt den aktuellen Branch-Zeiger auf einem früheren Commit. Dadurch können Commits aus der aktuellen Historie entfert werden.

## Szenario 8 - Theoriefragen

### 1. Wofür wird git stash verwendet?
Mit git stash kann man uncommittete Änderungen vorübergehend speicher, ohen ein Commit erstellen zu müssen. Dadruch kann man beispielsweise den Branch wechseln und später an der Arbeit weiterarbeiten.

### 2. Wann ist Stashing sinnvoll?
Wenn man gerade an einer Änderung arbeitet, diese aber noch nicht fertig ist und kurzfristig an einem anderen Branch weiterarbeiten muss.

### 3. Unterschied zwischen git stash apply und git stash pop?
git stash apply stellt die gespeicherten Änderungen wieder her, behält den Stah-Eintrag aber bei. git stash pop stellt die Änderungen wieder her und entfernt den Eintrag, wenn die Wiederherstellung erfolgreich war.

# Remote Änderung: Diese Zeile wurde direkt auf GitHub hinzugefügt.

## Szenario 9 - Theoriefragen

### 1. Unterschied zwischen einem lokalen und einen Remote-Repository?
Ein lokales Repository befindet sich auf dem eigenen Computer und speichert die Datein und die Commit-Historie. Ein Remote-Repository liegt auf einem Server und ermöglicht die Zusammenarbeit zwischen mehreren Geräten/Personen.

### 2. Unterschied zwischen git fetch und git pull?
git fetch lädt neue Commits und Informationen vom Remote-Repository herunter, integriert sie aber nicht automatisch in den aktuellen Branch. git pull lädt die Änderungen herunter und integriert sie anschließend in den aktuellen Branch.

### 3. Wofür wird git push verwendet?
Mit git push werden lokale Commits zum Remote-Repository hochgeladen, sodass die Änderungen auch auf GitHub verfügbar sind.

## Szenario 10 - Theoriefragen

### 1. Herausforderungen, bei mehrere Personen an einem Projekt?
Es kann zu Merge-Konflikten kommen, wemm mehrere Personen an dieselben Stellen einer Datei verändern. Änderungen müssen auch regelmäßig synchronisiert werden und die Zusammenarbeit zwischen den Branches koordiniert werden.

### 2. Wozu dienen Pull Requests bzw. Merge Requests?
Pull ermöglicht es, Änderungen vor dem Zusammenführen in einen anderen Branch zu überprüfen. Andere Mitglieder können den Code kontrollieren, Kommentare hinterlassen und Verbesserungsvorschläge machen.

### 3. Warum sollte der main-Branch möglichst stabil bleiben?
Der main-Branch soll einen funktionierenden und überprüften Projektstand enthalten. Neue Funktionen werden deshalb zuerst in separaten Feature-Branches entwickelt und überprüft, bevor sie in der main integriert werden.