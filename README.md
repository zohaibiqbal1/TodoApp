# Todo App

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
