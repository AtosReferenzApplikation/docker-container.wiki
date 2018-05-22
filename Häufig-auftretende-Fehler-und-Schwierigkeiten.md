## Atos-Netzwerk
Das Atos-Netzwerk blockt beim ersten ausführen den Download des boot2docker files. Wenn möglich sollte beim ersten Aufsetzen der Umgebung auf der eigenen Maschiene ein anderes Netzwerk ohne Restriktionen gewählt werden, da das Netzwerk auch noch weitere Funktionen wie das Docker-Hub, git und npm blockt. Das heißt also, dass bei jeder Aktualisierung des Codes eine unrestrektierte Verbindung benötigt wird.

## gradle-build
Wenn gradle build failed, muss entweder die PATH Systemvariable auf eine installierte Version von Java JDK upgedatet werden, oder eine neue Variable namens JAVA_HOME angelegt werden, wo ebenfalls der Pfad eines installierten Java JDK Ordners hinterlegt werden muss.