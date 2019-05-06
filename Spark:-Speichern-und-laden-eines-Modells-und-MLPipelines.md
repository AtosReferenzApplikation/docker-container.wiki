# Speichern eines Modells
## Bsp anhand des SparkNLP Normalizers
`normalizer = Normalizer().setInputCols(["token"]).setOutputCol("normalized")`

### Das Normalizer-Model wird trainiert:
`norm=normalizer.fit(data3)`

### Speichern des Modells:
Da man das trainierte Model auch auf andere, neue Datensätze anwenden möchte, muss man das Model speichern.

`norm.write().overwrite().save(r"Pfad")`

Sollte ein Ordner auf dem angegebenen Pfand nicht existieren, wird dieser erstellt. Es demnach sinnvoll die Schreibweise zu überprüfen.

_`.write().overwrite()`_ ist wichtig, da man ansonsten eine Fehlermeldung erhält, sollte der letzte Ordner bereits vorhanden sein. Bei einem erneuten ausführen wird das alte Model überschrieben.

# Laden eines Modells

`idfModel=IDFModel.load(r"Pfad")`

Modelle werden mit dem `.load(_path_)`-Befehl geladen. _path_ ist dabei der selbe Pfad, den man beim Speichern angegeben hat. Er muss als _raw string_ angegeben werden. Um ein SparkNLP-Model zu laden muss der relative Dateipfad angegeben werden. Gibt man den kompletten Dateipfad an, erhält man eine Fehlermeldung.

Des Weiteren ist zu beachten, dass man ein IDFModel lädt und nicht IDF. `IDFModel` muss dem import-Befehl hinzugefügt werden.

# SparkML Pipelines
MLPipelines kombinieren mehrere SparkML Transformer und Estimators zu einem Workflow. Man trainiert sie wie einen Estimator mit .fit() zu einem Transformer und kann sie abspeichern und laden. Sie sind vor allem sinnvoll, wenn man die selben trainierten Transformer in der selben Reihenfolge auf unterschiedliche Daten anwenden möchte.

Für SparkNLP-Pipeline gilt das selbe wie für SparkNLP-Modelle.

`from pyspark.ml import Pipeline`

`data=spark.createDataFrame(mergedlist,["value","label"])`

    `documentAssembler = DocumentAssembler().setInputCol("value").setOutputCol("document")`

    `tokenizer = Tokenizer().setInputCols(["document"]).setOutputCol("token").addInfixPattern("(\p{L}+)(n't\b)")`

    `normalizer = Normalizer().setInputCols(["token"]).setOutputCol("normalized")`

    `lemmatizer = Lemmatizer().setInputCols(["normalized"]).setOutputCol("lemma").setDictionary(r"Pfad\zu\dict", key_delimiter="\t", value_delimiter="\n")`

    `finisher = Finisher().setInputCols(["lemma"]).setIncludeMetadata(False).setOutputAsArray(True)`

`NLPpipeline=Pipeline().setStages([documentAssembler, tokenizer, normalizer, lemmatizer, finisher])`

`NLPpipelineModel=NLPpipeline.fit(data)`