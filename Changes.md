# Vorgehen bei Änderungen
## Angular:
- Das Frontend ohne Anbindung an Spring Boot oder Cassandra kann auch mit ``npm start``
entwickelt werden
- Wenn Änderungen im Zusammenhang mit den anderen Containern getestet werden sollen:
  - Wechsel in angular-Verzeichnis
  - Sourcen kompilieren: ``npm run build``
  - Webseite neu laden (dist-Ordner wird als html-root des nginx verwendet bzw.
gemountet)

## Nginx:
- Wechsel in root-Verzeichnis des Projektes
- Herunterfahren (wenn Container schon laufen): ``docker-compose`` down
- Neu bauen: ``docker-compose build``
- Neu starten: ``docker-compose up``

## Spring Boot:
- Bauen der Spring Boot Applikation im Ordner springCass: ``gradle build``
- Wechsel in root-Verzeichnis des Projektes
- Herunterfahren (wenn Container schon laufen): ``docker-compose down``
- Neu bauen: ``docker-compose build``
- Neu starten: ``docker-compose up``

## Cassandra:
- Im Ordner cassandra sind nur die docker-compose-Datei und die Daten der Datenbank
gespeichert
- Wenn z.B. ein cassandra-node hinzugefügt werden soll:
  - Herunterfahren (wenn Container schon laufen): ``docker-compose down``
  - Neu starten: ``docker-compose up``
- Wenn Änderungen in der Datenbank gemacht werden sollen (z.B. neuer Keyspace oder neue
Tabelle), geht das auch über die Docker-Kommandozeile:
  - ``docker exec -ti cassandra-seed-node cqlsh``
  - cql-Kommandos können durchgeführt werden

## Compose-Dateien:
- Herunterfahren (wenn Compose schon läuft): ``docker-compose down``
- Neu starten: ``docker-compose up``
- Neu bauen ist nicht notwendig, da an den Grundbausteinen und Definition der Images nichts
verändert wurde

## CI-Pipeline
Um an der CI-Pipeline etwas zu ändern muss lediglich die ``.travis.yml``oder eines der Skripte im scripts Ordner angepasst bzw. hinzugefügt werden. Generell bietet es sich an die eigentlichen Tasks zum testen, oder zum Builden der Applikation in Skripts auszulagern und diese dann in der ``.travis.yaml`` aufzurufen. Dies fördert die Lesbarkeit und Verständlichkeit des Codes.
Man sollte die wichtigsten tags für die ``.travis.yaml`` kennen. Die einzigen immer notwendigen sind dabei ``install ``und ``script``
weitere wichtige steps können der [Travis Dokumentation](https://docs.travis-ci.com/user/customizing-the-build/) Entnommen werden.
Um nun Tests hinzuzufügen bzw zu ändern müssen folgende Schritte eingehalten werden:
- Bei Bedarf Programmiersprache im ``language`` step hinzufügen. Eine Anleitung kann [hier](https://docs.travis-ci.com/user/language-specific/) gefunden werden
- Wenn das Programm Dependencies benötigt werden diese im ``before_install`` step hinzugefügt (Bei Containern ist 
        dies nicht nötig) oder eben in den jeweiligen Skripts für Angular und Spring
- Im ``install`` Step muss das Programm/Container gestartet und gebuildet bzw. kompiliert werden, dies wird ebenfalls von den Skripts übernommen.
- Im ``script`` Step muss der auszuführende Test eingefügt werden, bzw in den Testskripts im scripts Ordner.
- Bei Bedarf können noch weitere steps wie ``after_scrript``, ``deploy``, oder ähnliche hinzugefügt werden, und ebenfalls
wie die anderen steps in Skripten ausgelagert werden.
