# Speichern
## Mit NLP
`data3.write.save("TEdata3.parquet",format="parquet")`

`data3.write.save("TEdata3.json",format="json")`

Anders als beim Speichern von Modellen verwendet man beim Speichern von DataFrames nach `.write` **keine** Klammern. Man kann in verschiedenen Formaten speichern. Nach meinen Erfahrungen funktioniert das Speichern im parquet-Format an besten, da die Formatierungen der Spalten nicht ,anders als bei csv-Dateien, verloren gehen. Allerdings ist mir beim Laden von parquet-Dateien der Fehler untergekommen, dass Spark die Metadaten, die ebenfalls abgespeichert werden, nicht lesen kann und dann den DataFrame nicht liest.

# Laden
`df=spark.read.load(r"C:\Users\A704081\projects\feedback-data-analyzer\TE\TEdata3.parquet")`

`topics=spark.read.load(r"C:\Users\A704081\projects\feedback-data-analyzer\TE\TEtopics.json",format="json")`

Beim Laden von json-Dateien verändert sich die Formatierung der Spalten etwas. Bis jetzt ist mir nicht bekannt, wie ich dies beheben kann.