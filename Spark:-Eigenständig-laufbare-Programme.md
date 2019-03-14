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

müssen vorher packages hinzugefügt werden, kann man dies so tun:

`spark-submit --packages hierPackageEinfügen C:\Dateipfad\zu\Programm\datei.py`
