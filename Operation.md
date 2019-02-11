## Generelle Arbeitsweise in dem Projekt

Die Arbeitsweise basiert grundsätzlich auf den Tickets in GitHub
und der Organisation dieser in Projekte.
Dabei soll nach Möglichkeit für eine Praxisphase auch ein eigenes Projekt existieren.

Die Projekte lassen sich dabei im Tab "Projects" finden, wie in der nachfolgenden Grafik zu erkennen ist.
![Navigation zu den Boards](./res/uebersicht-projekte.PNG)

In diesen Boards soll immer der aktuelle Stand der Arbeit dargestellt werden.
Aufgrund des großen Remote-Anteils ist es wichtig,
den aktuellen Stand in diesen digitalen darzustellen, um von allen Seiten einen Einblick zu erhalten.

Konkret kann ein Board wie folgt aussehen:
![Navigation zu den Boards](./res/projekt-beispiel.PNG)

Dabei kann das Board sowohl nach Kanban als auch nach Scrum organisiert werden.

## Die verschiedenen Ebenen
Die Granularität unterteilt sich dabei in drei unterschiedliche Ebenen unterteilt:
 - Epics
 - Stories
 - Tasks

Die Epics beschreiben ein übergreifendes Thema, welches die Umsetzung von mehreren unterschiedlichen Themen zusammenfassen.
Eine Ebene detaillierter sind dabei die Stories, welche dann innerhalb einer Iteration abgearbeitet werden können.
Die Tasks sind dann die einzelnen Aufgaben, welche innerhalb einer Story anfallen und im optimalen Fall auch innerhalb von einem Tag umgesetzt werden können.

Genauere Informationen zu diesem Vorgehen sind aus der agilen Vorgehensweise zu entnehmen.
Zum Beispiel hier [hier](https://scrumandkanban.co.uk/theme-epic-story-task/).

Die Organisation dieser einzelnen Elemente ist ein wenig herausfordernd, da alle Tickets in einem gemeinsamen Bereich landen.
Daher ist die Organisation in den Boards besonders wichtig.
Darüber hinaus können die Tickets auch mittels Labels gefiltert werden.
 - [Epics](https://github.com/AtosReferenzApplikation/docker-container/issues?q=is%3Aissue+is%3Aopen+label%3A%22user+story%22)
 - [Stories](https://github.com/AtosReferenzApplikation/docker-container/issues?q=is%3Aissue+is%3Aopen+label%3Aepic)
 
## Anlegen von neuen Themen
Für die Organisation von neuen Themen für anstehende Praxisphasen steht ein eigenes Board bereit, welches in der oberen Ebene der AtosReferenzapplikation angehängt ist
([Orga Board](https://github.com/orgs/AtosReferenzApplikation/projects/1)). Dieses Board kann nur mit entsprechenden Rechten bearbeitet werden.

Für neue Epics/Themen steht auch ein Template in dem Repo zur Verfügung, welche eine grundlegende Struktur enthält (Projektbeschreibung für eine Praxisphase).

