Die anschließende Dokumentation bezieht sich auf Spark 2.3.2 und Python 3.6.7

Benötigt wird das Package `nltk`. Dazu cmd öffnen und `pip install nltk` eingeben. Wichtig: Das funktioniert nicht im Atos-Netz, hierzu ins Gast-WLAN gehen.

## Tokenizing
### Dataframe erstellen
Dies funktioniert durch Eingeben eines Texts oder durch Einfügen einer Datei:

1. `dataframe = spark.createDataFrame([("Beispieltext",)], ["Spaltenname"])`
Für ein Dataframe mit einer Spalte und einer Zeile

2. `dataframe = spark.createDataFrame([("Bsptext1",),("Bsptext2",)], ["Spaltenname"])`
Für ein Dataframe mit einer Spalte und mehreren Zeilen

3. `dataframe = spark.createDataFrame([("Inhalt11", "Inhalt12",),("Inhalt21", "Inhalt22",)],["Spaltenname1","Spaltenname2"])`
Für einen Dataframe mit zwei Spalten und zwei Zeilen

4. `dataframe = spark.read.text(r"C:\...")`
(Zum Einfügen einer Datei, Pfad als _Raw String_ angeben!)
Wichtig: Dabei wird ein DF mit einer Spalte erstellt, die den Namen _value_ hat, der Spaltenname kann also nicht festgelegt werden.
Durch `df2 = dataframe.selectExpr("value as Spaltenname")` wird er von _value_ zu _Spaltenname_ geändert.

### RegexTokenizer
Tokenizing ist eine Überarbeitung eines Dataframes, bei der ein String in Wörter gesplittet wird und alles klein geschrieben wird.
Der RegexTokenizer berücksichtigt im Gegensatz zum normalen Tokenizer auch Satzzeichen.

`from pyspark.ml.feature import Tokenizer, RegexTokenizer`

`regexTokenizer = RegexTokenizer(inputCol="Spaltenname", outputCol="words", pattern="\\W")`

`regtok = regexTokenizer.transform(dataframe)`

regtok hat das Format eines neuen Dataframes mit den Spalten "Spaltenname" und "words".
`regtok.show()` zeigt das DataFrame an

## Stop Words entfernen
Die zu verwendenen Funktionen importieren:
`from pyspark.ml.feature import StopWordsRemover`

Man gibt die Spalte an, aus der die Stop Words entfernt werden sollen:

`remover = StopWordsRemover(inputCol="words", outputCol = "gewünschter_Outputname", z.B. "filtered")`

`rem = remover.transform(regtok)`

Tipp: Man kann eine Liste mit Wörtern erstellen und diese Liste beim StopWordsRemover mit dem Parameter `stopWords = listenname` angeben, um individuell Wörter zu entfernen. Dabei wird allerdings die Standard-Liste ersetzt, sprich wenn man die Liste erstellt, um Wörter zusätzlich zu entfernen und nicht **nur** diese, sollte man den StopWordsRemover zwei mal benutzen, einmal mit Standard-Liste und einmal mit eigener.

## Lemmatizer
`from nltk.stem import WordNetLemmatizer`

`lemmatizer = WordNetLemmatizer()`

`lemmatizer.lemmatize("cats")` gibt das Wort `cat` aus.

Ich habe hier eine Liste aus meinen Wörtern erstellt und mit Hilfe einer _for-Schleife_ jedes Wort nacheinander gelemmatized. Danach habe ich dieses Wort einer neuen Liste hinzugefügt.

Tipp: Für bessere Ergebnisse kann man den Lemmatizer zwei mal durchführen, einmal mit `lemmatize("word", "v")` und einmal ohne `"v"`, so werden sowohl Verben als auch Nomen erkannt.
[Hier](https://stackoverflow.com/questions/25534214/nltk-wordnet-lemmatizer-shouldnt-it-lemmatize-all-inflections-of-a-word) die Erklärung dazu.

Wichtig: Der WordNetLemmatizer funktioniert nur für englische Wörter, für deutsche Daten muss ein anderer benutzt werden.

## Stemmer
`from nltk.stem import SnowballStemmer`

`sno = SnowballStemmer("english")`
Auch hier habe ich die Funktion in eine _for-Schleife_ gepackt um jedes Wort nacheinander zu stemmen und einer neuen Liste hinzuzufügen.

Tipp: Ich habe mehrere Stemmer ausprobiert und habe mich für den SnowballStemmer entschieden, da dieser für mehrere Sprachen eingesetzt werden kann und auf meinen Trainingsdaten die besten Ergebnisse geliefert hat. Alternativen sind die Stemmer Porter, Hunspell oder Lancaster.
* Porter ist der Vorgänger des SnowballStemmers (welcher auch Porter2 genannt wird) und veraltet
* Lancaster ist sehr grob und schneidet viele Endungen pauschal ab
* Hunspell basiert auf einem Dictionary und hat den Vorteil, dass man zusätzliche Dictionaries runterladen und bearbeiten kann. Nachteil ist, dass er durch hohe Laufzeit nicht performant ist.