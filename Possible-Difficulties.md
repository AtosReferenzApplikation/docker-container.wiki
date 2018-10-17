## Atos-Netzwerk
Das Atos-Netzwerk blockt beim ersten ausführen den Download des boot2docker files. Wenn möglich sollte beim ersten Aufsetzen der Umgebung auf der eigenen Maschiene ein anderes Netzwerk ohne Restriktionen gewählt werden, da das Netzwerk auch noch weitere Funktionen wie das Docker-Hub, git und npm blockt. Das heißt also, dass bei jeder Aktualisierung des Codes eine unrestrektierte Verbindung benötigt wird.
Problemlösung siehe unten unter "Problemlösung Atosnetz"

## Probleme beim Arbeiten mit GitHub
Wenn man sich ein Repository klonen will, oder generell Arbeiten verrichten will bei denen eine git bash gebraucht wird, 
kann es passieren, dass der benutzte Befehl einen Timeout zieht. Das liegt wie oben beschrieben am Atos Netz. Das heißt, man sollte auch beim generellen Arbeiten mit GitHub darauf achten möglichst eine unrestrektierte Verbindung zu benutzen.
Problemlösung siehe unten unter "Problemlösung Atosnetz"

## Installationsprobleme

Wie oben beschrieben kann es bei der Installation von Docker zu Fehlern mit dem Proxyserver kommen.Es kann sein, dass Docker die ISO Datei nicht downloaden kann, dafür gibt es einen Workaround:

Die ISO Datei ist nämlich im Installationspfad von Docker vorhanden. Diese muss dann in das Verzeichnis
C:\Users\<UserName>\AppData\.docker\machine\cache 
abgelegt werden. Dies ist das Verzeichnis, in dem Docker nachsieht, wenn es keine Daten online beziehen kann. Die Installation sollte danach normal weiter gehen. Falls die Installation trotzdem nicht funktioniert den Download über ein unrestrektierte erneut starten (siehe unten, "Problemlösung Atosnetz") 

## gradle-build
Wenn gradle build failed, muss entweder die PATH Systemvariable auf eine installierte Version von Java JDK upgedatet werden, oder eine neue Variable namens JAVA_HOME angelegt werden, wo ebenfalls der Pfad eines installierten Java JDK Ordners hinterlegt werden muss.

## pull command eines Images ist stuck
Wenn man einen neuen Container aufsetzen möchte und sich dafür ein image aus dem Docker-Hub ziehen möchte, kann es passieren, dass ein bis 2 Downloadprozesse stehen bleiben und einfach nicht weiterlaufen. Das läasst sich leider nur durch wiederholtes neustarten des DockerDeamons bzw des Docker Quickstart Terminals beheben. Irgendwann klappt es dann. Es ist nicht die eleganteste aber leider die einzige Lösung.  

## Kafka-Container exited mit Code 1
Beim Starten der docker-compose.yml kann es passieren, dass der Kafka-Container nicht hochfährt. In der Regel liegt es daran, dass die VM nicht genügend RAM zur Verfügung hat, um die JRE laufen zu lassen. Es muss also der VM mehr RAM in den Settings der entsprechenden VirtualBox Instanz zugeteilt werden, dann läuft der Kafka-Container.

## Travis checks have failed
Wenn man die .travis.yaml Datei ändert und im Anschluss in der pull Request die Checks fehlschlagen kann dies mehrere Ursachen haben. Deshalb empfiehlt es sich zuerst anzuschauen was schiefgelaufen ist beid en checks, indem man in GitHub auf pull request klickt, und dann neben den Check der failt auf details. Sollte sich dann noch nicht in dem neuen Menü darauf schließen lassen warum es failt klickt man auf ``resolve``. Man gelangt dann auf die Travis-ci Webpage und kann sich ausführlich den Logeintrag ansehen.

## Parsen der .travis.yaml
Es passiert oft, dass bei Änderungen an der Datei .travis.yaml Fehler passieren. Man erkennt dies daran, dass in gitHub bei der Pullrequest im Abschnitt checks, direkt über dem merge Button, nicht das Travis Symbol vor den einzelnen checks auftaucht, sondern die ganze Zeit ein gelber Punkt davor steht. Um dies vorzubeugen muss man akribisch auf die Syntax achten. Es empfiehlt sich daher einen yaml Editor wie [diesen](https://editor.swagger.io/) zu verwenden um solche Fehler vorzubeugen.

## Starten der Container in travis
Das Starten der Container stellt sich als etwas schwierig heraus. Auch nach mehreren Checks und Tests konnte dies leider nicht behoben werden. Das Problem ist, dass der Cassandra Container nicht richtig startet, und der Spring Container einen laufenden Cassandra Container benötigt um richtig zu funktionieren. Cassandra kann man zwar so starten lassen,dass es im Hintergrund läuft, und es stürzt auch nicht ab oder liefert einen expliziten Fehler, allerdings sind wohl Konfigurationen fehlerhaft, oder aber es könnte daran liegen, dass die Container mit der docker-toolbox erstellt wurden, aber Travis mit nativem Docker arbeitet und es daher zu Kompatibilitätsproblemen kommen kann.

## Problemlösung Atosnetz
Um eine unrestrektierte Verbindung herstellen zu können, ist es notwendig sich in das Guest-WLAN von Atos einzuwählen. Um dies zu ermöglichen wird ein WLAN-Voucher benötigt der im IT-Selfservice zubekommen ist. (Home -> Aufträge und Bestellungen -> Leistungen bestellen & verwalten -> Weitere Services -> Netzzugang -> Gast-Internet-Zugang) Weiterhin ist zu beachten, dass der Proxy in den Internetoption deaktiviert sein muss, um sich mit seinen Guest-WLAN Zugangsdaten einloggen zu können.