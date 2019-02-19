# Erste Schritte zum Einarbeiten
 - Sichten der Dokumentation im GitHub Wiki
 - Einarbeitung durch die aufgeführten [[Tutorials | Basic-Tutorials]]
 - Einrichten einer [[IDE | IDEs]]
  
# Erste Schritte zum Starten
  - Alle [[Voraussetzungen | Requirements]] sind erfüllt
  - Initiales kompilieren und bauen aller Sourcen, damit dies im Anschluss in den Containern verwendet werden können
    - Für Angular (im Angular-Ordner) einmal initial ``npm install`` ausführen, um alle Abhängigkeiten zu installieren
    - Im Anschluss für Angular ``npm run build`` zum Bauen der Sourcen ausführen
    - Für die Spring-Applikation im Spring-Ordner einmal ``gradle build`` ausführen
    - Weiterführende Informationen siehe beim [[Vorgehen bei Änderungen | Changes]]
  - Cassandra-Container starten (muss erst vollständig laufen, bevor die anderen Container
  gestartet werden)
    - wechseln ins Verzeichnis cassandra
    - ``docker-compose up``
  - Nginx/Angular und Spring Boot starten
    - Wechseln ins root-Verzeichnis des Projektes
    - ``docker-compose build``
    - ``docker-compose up``
  - Aufrufen des Kafka-Managers auf Port 9000
    - Add Cluster mit Zookeeperhost ``zookeeper:2181``
  - Aufrufen der Angular Applikation im Browser unter localhost oder der IP-Adresse der Docker-Machine
