# Probleme bei der Verbindung zwischen Cassandra und Spring

## Einleitung
Im Zuge der Entwicklung der CI sollten auch die Container gestartet werden von Cassandra und Spring, die dann für
das Build der Applikation wichtig sind. Dabei haben sich allerdings einige Probleme herauskristallisiert. Und zwar kann der Spring Container nicht richtig starten, da er sich nicht richtig mit dem Cassandra Container verbinden kann. Gründe dafür und Lösungsansätze sollen nun dargestellt werden.

## Gründe/Ansätze

### Annahme 1: Der Cassandra Container startet nicht richtig
- Ansatz 1: Beim Starten des Cassandra Containers kommen zwar keine Fehlermeldungen, aber es sit durchaus möglich, dass, wenn die Container gestartet werden, Cassandra auf die Travis internen Konfigurationen zurückgreift, anstatt auf die angegebenen.
Deshalb wurde die Cassandra.yaml Datei, die Travis selber bereitstellt, ausgetauscht durch eine leicht geänderte, selbst konfigurierte, die die listen IP-Adress ändert, auf die in der Springapplikation definierte (192.168.99.100)
  - Dies hatte leider keine Auswirkung auf das Starten von Cassandra,bzw auf die IP-Adresse unter der Cassandra erreichbar sein sollte.

- Ansatz 2: Man benutzt nicht den eigenen Cassandra Container, sondern man benutzt die von Travis zur Verfügung gestellte Cassandra Version und Konfiguration. Dies sollte sicherstellen, dass Cassandra verfügbar ist. (Per default unter 127.0.0.1)
  - Auch nach dem Ändern der IP-Adresse in der Spring Applikation konnte sich Spring nicht richtig mit Cassandra verbinden, was auf ein Spring internes Problem schließen lassen könnte.  
### Annahme 2: Der Cassandra Container startet richtig, Spring findet ihn aber nicht
- Ansatz 1: Nach dieser Annahme müsste es einen Fehler in der Konfiguration von Spring geben, z.B. in der angegeben IP-Adresse, mit der sich mit Cassandra verbunden werden sollte. Per default ist diese auf 192.168.99.100 gestellt.
  - Da allerdings auch nach dem Ändern der Adresse Spring sich nicht verbinden konnte, sollte es nicht daran liegen.
- Ansatz 2: Spring hat kein Problem sich mit Cassandra zu verbinden, aber etwas anderes blockiert die Verbindung
  - Da dafür kein Lösungsansatz gefunden wurde, soll hier einfach die Fehlermeldung (zumindest der caused by part) eingestellt werden:

>   Caused by: org.springframework.beans.factory.BeanCreationException:
> Error creating bean with name 'postsRepository': Cannot resolve reference to bean 'cassandraTemplate' while setting bean property 'cassandraTemplate'; 
> nested exception is org.springframework.beans.factory.UnsatisfiedDependencyException:
> Error creating bean with name 'org.springframework.boot.autoconfigure.data.cassandra.CassandraDataAutoConfiguration': Unsatisfied dependency expressed through constructor parameter 2;
> nested exception is org.springframework.beans.factory.BeanCreationException: 
> Error creating bean with name 'cluster' defined in class path resource [hello/CassandraConfig.class]: Invocation of init method failed; 
> nested exception is com.datastax.driver.core.exceptions.NoHostAvailableException: All host(s) tried for query failed (tried: /192.168.99.100:9042 (com.datastax.driver.core.exceptions.TransportException: [/192.168.99.100:9042] Cannot connect))