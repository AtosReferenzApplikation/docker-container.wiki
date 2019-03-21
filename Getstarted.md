# Erste Schritte zum Einarbeiten
 - Sichten der Dokumentation im GitHub Wiki
 - Einarbeitung durch die aufgeführten [[Tutorials | Basic-Tutorials]]
 - Einrichten einer [[IDE | IDEs]]
  
# Erste Schritte zum Starten
  - Alle [[Voraussetzungen | Requirements]] sind erfüllt
 - Cassandra-Container starten (muss erst vollständig laufen, bevor die anderen Container
  gestartet werden)
    - Neues Terminalfenster starten (Prompt kommt nicht zurück)
    - wechseln ins Verzeichnis cassandra
    - ``docker-compose up``
    - Erfolgreich gestartet, wenn folgende Meldung erscheint:
  ````
    cassandra-seed-node |   at java.lang.Thread.run(Thread.java:748) ~[na:1.8.0_181]
  ````
  - Initiales kompilieren und bauen aller Sourcen, damit dies im Anschluss in den Containern verwendet werden können
    - Für Angular (im Ordner "angular") einmal initial ``npm install`` ausführen, um alle Abhängigkeiten zu installieren
    - Im Anschluss für Angular ``npm run build`` zum Bauen der Sourcen ausführen
    - Für die Spring-Applikation im Ordner "springCass" einmal ``gradle build`` ausführen
    - Weiterführende Informationen siehe beim [[Vorgehen bei Änderungen | Changes]]
  - Nginx/Angular und Spring Boot starten
    - Neues Terminalfenster starten (Prompt kommt nicht zurück)
    - Wechseln ins root-Verzeichnis des Projektes
    - ``docker-compose build``
    - ``docker-compose up``
  - Aufrufen des Kafka-Managers auf Port 9000
    - [http://192.168.99.100:9000/addCluster](http://192.168.99.100:9000/addCluster)
    - Cluster Name beliebig wählen
    - Zookeeperhost: ``zookeeper:2181``
    - Folgende Parameter auf '2' erhöhen:
  ````
    brokerViewThreadPoolSize
    offsetCacheThreadPoolSize
    kafkaAdminClientThreadPoolSize
  ````
  - Aufrufen der Angular Applikation im Browser: [http://192.168.99.100/](http://192.168.99.100/)
