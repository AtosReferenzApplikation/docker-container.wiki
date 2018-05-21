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