# Voraussetzung
- Docker Toolbox (für Windows < Windows 10 Professional Anleitungen auf [Docker Toolbox](https://docs.docker.com/toolbox/overview/) folgen)
 oder Docker installiert
  - Docker bzw. Virtualbox erfordert VT-x Funktionen, welche im BIOS aktiviert werden müssen. Zum aktivieren das BIOS 
    aufrufen, danach "Security" -> "Virtualization" -> "Virtualization Technology"  
  - Optional kann es sein, dass noch docker-compose installiert werden muss, in der Toolbock ist es allerdings vorhanden
- Oracle VM VirtualBox auf neuestem Stand updaten (Oracle VM Virtualbox öffnen und direkt updaten)
- Virtual Machine mehr RAM zuweisen:
  - Virtual Machine stoppen ``docker-machine stop``
  - Oracle VM VirtualBox öffnen
  - Default-Machine auswählen und -> ändern
  - System -> Hauptplatine -> Hauptspeicher erhöhen (2048MB)
- Node.js und npm installiert: [Link](https://nodejs.org/en/download/)
- Java-JDK installieren und den Pfad in der Umgebungsvariable JAVA_HOME hinterlegen
  - Kontrolle, ob das Einrichten erfolgreich war (Beispielhaft):
  ````
    $ echo $JAVA_HOME
    C:\Program Files\Java\jdk1.8.0_151
  ````
  - Nach dem Einrichten der Umgebungsvariable ist es notwendig die bereits geöffneten CMDs zu schließen und danach erneut zu öffnen
- Gradle installiert [Link](https://gradle.org/install/)
  - Den Pfad zu Gradle ebenfalls in der PATH Umgebungsvariable hinterlegen
- Git installieren [Link](https://git-scm.com/downloads)
  - [Dieses](https://github.com/AtosReferenzApplikation/docker-container) Repository auf den lokalen Rechner clonen mittels
  ````
    git clone https://github.com/AtosReferenzApplikation/docker-container.git
  ````
