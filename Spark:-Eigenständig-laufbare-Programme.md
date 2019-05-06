Ziel ist es, dafür zu sorgen, dass der Code nicht mehr in die pyspark-shell kopiert werden muss.

---
# Code anpassen
Dies lässt sich durch eine kleine Anpassung im Code erreichen:

`from pyspark.sql import SparkSession`

`spark = SparkSession.builder.master("local").appName("SentimentAnalysis").getOrCreate()`

Diese zwei Zeilen werden am Anfang des Scriptes eingefügt. `.appName` ist der Name unter dem die App im Spark WebUI zu finden ist. `.master` legt  eine URL für den Spark master fest.

Der SparkSession kann noch mehr übergeben werden.

# Script starten
Man kann die Datei ausführen, indem man in der Command Line in Sparks bin-Ordner wechselt und folgendes aufruft:

`spark-submit C:\Dateipfad\zu\Programm\datei.py`

Müssen vorher Packages hinzugefügt werden (wie bei Spark NLP), kann man dies so tun:

`spark-submit --packages hierPackageEinfügen C:\Dateipfad\zu\Programm\datei.py`

# Nützliche Informationen
Im Spark Installationsvideo, das [in diesem](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark:-Einf%C3%BChrung) Eintrag verlinkt ist, wird ab ca. Minute 23 beschrieben, wie man dafür sorgt, dass Spark einem nur noch ERROR Meldungen anzeigt und nicht mehr alle INFO Nachrichten. **Dieser Schritt ist wichtig**, da Spark so viele Meldungen anzeigt, dass man seinen eigentlichen Output nicht mehr findet.

Dadurch kann man aber in der Konsole nicht mehr sehen, an welcher Stelle des Programmes sich Spark gerade befindet. Dafür sollte man die Spark WebUI im Browser öffnen. 

**Tipp:** _Nachdem das Programm abgeschlossen ist, kann man auf dieser nichts mehr sehen. Keine Sorge, dass ist normal._