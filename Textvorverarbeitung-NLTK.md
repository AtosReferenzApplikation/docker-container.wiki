Die anschließende Dokumentation bezieht sich auf Spark 2.3.2 und Python 3.6.7

## Tokenizing
### Dataframe erstellen
Tokenizing ist eine Überarbeitung eines Dataframes, bei der ein String in Wörter gesplittet wird und alles klein geschrieben wird.

Dies funktioniert durch Eingeben eines Texts oder durch Einfügen einer Datei:

1. `dataframe = spark.createDataFrame([("Beispieltext",)], ["Spaltenname"])`
Für ein Dataframe mit einer Spalte und einer Zeile

2. `dataframe = spark.createDataFrame([("Bsptext1",),("Bsptext2",)], ["Spaltenname"])`
Für ein Dataframe mit einer Spalte und mehreren Zeilen

3. `dataframe = spark.createDataFrame([("Inhalt11", "Inhalt12",),("Inhalt21", "Inhalt22",)],["Spaltenname1","Spaltenname2"])`
Für einen Dataframe mit zwei Spalten und zwei Zeilen

4. `dataframe = spark.read.text(r"C:\...")`
(Zum Einfügen einer Datei, Pfad als _Raw String_ angeben!)
Wichtig: Dabei wird ein DF mit einer Spalte erstellt, die den Namen _value_ hat

### Tokenizen
`tokenizer = Tokenizer(inputCol="Spaltenname", outputCol="Woerter")`

`tok = tokenizer.transform(dataframe)`

tok hat das Format eines neuen Dataframes mit den Spalten "Spaltenname" und "Woerter".
`tok.show()` zeigt das DataFrame an

## Stop Words entfernen
Die zu verwendenen Funktionen importieren:

`from pyspark.ml.feature import StopWordsRemover`

Der StopWordsRemover kann auf DataFrames mit einer Spalte aus einzelnen Wörtern angewendet werden:

`remover=StopWordsRemover(inputCol="Name_der_Spalte_mit_den_einzelnen_Worten", outputCol="gewünschter_Name_der_Outputspalte")`

`df2=remover.transform(Name_des_DataFrames`)