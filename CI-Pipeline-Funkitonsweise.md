# Artefakte

Die CI-Pipeline mit Travis wird über die ``.travis.yaml`` konfiguriert. Wie man dort sehen kann, werden dort fast ausschließlich Skripte aufgerufen. das erste Skript ``CheckChanges`` erkennt, welche Änderungen in der Pullrequest generell gemacht wurden, bzw. an welchen Dateien, und setzt daraufhin eine FLAG. Mit dieser FLAG wird weiter gearbeitet, indem anhand ihr die anderen Skripte erkennen, welche Tests, oder aber Buildprozesse notwendig sind und ausgeführt werden müssen. Das spart vor allem Zeit, wenn man nur etwas an Dateien wie der ReadMe z.B. ändern möchte, da dann keine Checks durchlaufen werden. Näheres dazu, wie die Skripte funktionieren, ist den jeweiligen Skripten im ``scripts`` Ordner zu entnehmen.

## Skripte

Einige Skripte wie z.B. ``CheckChanges`` oder ``runInstall`` haben noch Unterskripte, die ausgeführt werden. Im Folgenden eine kleine Übersicht:
- ``CheckChanges.sh``
- ``runInstall.sh``
  - ``angularPresets.sh``
  - ``springCassPresets.sh``
- ``beforeScript.sh``
  - ``angularBeforeScript.sh``
- ``script.sh``
  - ``angularScript.sh``
  - ``springCassScript.sh``

Je nachdem welche FLAG gesetzt wurde werden dann entweder keins, eins, oder alle Unterskripte ausgeführt. 
Alle Unterskripte werden aber nur dann ausgeführt, wenn entweder Änderungen in beiden Teilen der Applikation gemacht wurden, oder aber Änderungen, die beide Teile beeinflussen können, z.B. Änderungen der Skripte, oder ``.travis.yaml``

# Quality Gates
Je nachdem welche FLAG gesetzt wurde werden mehr oder weniger Checks ausgeführt, weshalb auch die Quality Gates nicht immer alle getestet werden. 
Deshalb soll im Folgenden für Angular und Spring getrennte Quality Gates aufgeführt werden. Wenn eines der Quality Gates nicht erfüllt wird, wirft travis einen Fehler und es kann nicht gemerged werden.

## Angular
- Das erste Quality Gate für Angular ist, dass alle Dependencies richtig installiert werden in dem Unterskript ``angularPresets.sh``.
- Das nächste wäre, dass im ``angularBeforeScript.sh`` die Variablen für Chrome richtig gesetzt werden, der xFrameBuffer richtig gestartet wird, und das Verzeichnis ``/usr/lib/chromium-browser/chrome-sandbox`` auf den Besitzer ``root`` mit
4755 Zugriffsrechten versehen wird.
- Das letzte Gate ist im ``angularScript.sh```. Dort wird die Angular Applikation und deren Bestandteile zunächst auf Syntaktische Fehler untersucht, danach, vulnerabilities in den Dependencies ausgebessert, und schließlich ein Test ausgeführt. Diesen muss die Applikation überstehen, sonst wird auch hier ein Fehler geworfen.

## Spring
- Das erste Quality Gate ist definiert durch das Skript ``springCassPresets.sh``. Dort werden die Container von Cassandra und Spring gestartet und mit dem command ``gradle build`` ein Check ausgeführt auf der Spring app, der nach Syntaxfehlern sucht, und auch nach vulnerabilities in der Applikation.
- Das nächste Gate stellt ``springCassScript.sh`` dar. Dort werden dann die eigentlichen Tests ausgeführt, im Moment bestehen diese jedoch nur aus gradle test, was nochmal einen kurzen Syntaxcheck auf der Applikation aufruft. Das kann aber leicht geändert werden, siehe [hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Changes).
