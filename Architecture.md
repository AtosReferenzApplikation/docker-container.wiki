## Genereller Aufbau der Anwendung
- 3 Container
- 2 Compose-Dateien
  - nginx und Spring Boot Service
  - Cassandra
    - Cassandra braucht lange zum Starten und muss bei Entwicklung nicht ständig neu
gestartet werden – die anderen Container müssen bei Änderungen neu gestartet werden und
mit Cassandra wäre das zu aufwändig
- Angular wird von nginx ausgeliefert und braucht keinen eigenen Container

![Darstellung des gesamten Aufbaus](./res/gesamtsystem_aufbau.PNG)