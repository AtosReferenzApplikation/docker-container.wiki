# Erste Schritte zum Starten
  - Alle [[Voraussetzungen | Requirements]] sind erfüllt
  - Alle Sourcen wurden erfolgreich kompiliert (siehe [[Vorgehen bei Änderungen | Changes]])
  - Cassandra-Container starten (muss erst vollständig laufen, bevor die anderen Container
  gestartet werden)
    - wechseln ins Verzeichnis cassandra
    - ``docker-compose up``
  - Nginx/Angular und Spring Boot starten
    - Wechseln ins root-Verzeichnis des Projektes
    - ``docker-compose build``
    - ``docker-compose up``
  - Aufrufen der Angular Applikation im Browser unter localhost oder der IP-Adresse der Docker-Machine
