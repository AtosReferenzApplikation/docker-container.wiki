## Genereller Aufbau der Anwendung
- 6 Container
- 3 Compose-Dateien
  - nginx und Spring Boot Service
  - Cassandra
    - Cassandra braucht lange zum Starten und muss bei Entwicklung nicht ständig neu
gestartet werden – die anderen Container müssen bei Änderungen neu gestartet werden und
mit Cassandra wäre das zu aufwändig
  - Kafka
    - Kafka
    - Zookeeper
    - Kafka Manager
- Angular wird von nginx ausgeliefert und braucht keinen eigenen Container

![Darstellung des gesamten Aufbaus](./res/gesamtsystem_aufbau.PNG)