Diese Dokumentation bezieht sich auf die Vorverarbeitung eines Datensatzes mit SparkNLP 1.7.3 für Apache Spark 2.3.2 mit Python 3.6.7.

SparkNLP 1.8.2 funktioniert nur für Spark 2.4.0.

[Hier](https://nlp.johnsnowlabs.com/components.html) ist die Dokumentation von SparkNLP.

# Pyspark starten
Um SparkNLP hinzuzufügen muss pyspark so gestarted werden:

`pyspark --packages JohnSnowLabs:spark-nlp:1.7.3`

# Einlesen der Daten, die vorverarbeitet werden sollen:
`data=spark.read.text(r"Dateipfad_zu_Textdateien")`

# SparkNLP
`from sparknlp.base import *`

`from sparknlp.annotator import *`

## DocumentAssembler: Daten in SparkNLP einlesen
`from sparknlp.annotator import *`

`from sparknlp.common import *`

`from sparknlp.base import *`

`from pyspark.ml import Pipeline`

_die Spark NLP Dokumentation zeigt hier nur die Scala Variante:_

`documentAssembler = DocumentAssembler() \	`

`.setInputCol("value") \`

`.setOutputCol("document")`

_**value** ist die Spalte, in der Ganze Sätze eingelesen werden_

`data2=documentAssembler.transform(data)`

## Tokenizer

`tokenizer = Tokenizer() \`

`.setInputCols(["document"]) \`

`.setOutputCol("token") \`

`.addInfixPattern("(\p{L}+)(n't\b)")`

`data3=tokenizer.transform(data2)`

_Der DocumentAssembler und der Tokenizer von SparkNLP müssen eingesetzt werden, da SparkNLP mit speziellen Formaten arbeitet. Der normale Tokenizer aus SparkML kann nicht zu diesem Zweck eingesetzt werden._

## Normalizer zum entfernen von Satzzeichen, etc.:

`normalizer = Normalizer() \`

`.setInputCols(["token"]) \`

`.setOutputCol("normalized")`

_Der Normalizer muss zuerst trainiert werden:_

`norm=normalizer.fit(data3)`

`data4=norm.transform(data3)`

## Lemmatizer:
`lemmatizer = Lemmatizer() \`

`.setInputCols(["normalized"]) \`

`.setOutputCol("lemma") \`

`.setDictionary(r"Pfad_zum_Dictionary", key_delimiter="\t", value_delimiter="\n")`

_[Hier](https://github.com/michmech/lemmatization-lists) können verschiedensprachige lemmatizing dictionaries runter geladen werden._

`lem=lemmatizer.fit(data4)`

`data5=lem.transform(data4)`

## Stemmer:
`stemmer = Stemmer() \`

`.setInputCols(["lemma"]) \`

`.setOutputCol("stem")`
	
`data6=stemmer.transform(data5)`

## Finisher zum auslesen der Daten aus SparkNLP:
`finisher = Finisher() \`

`.setInputCols(["stem"]) \`

`.setIncludeMetadata(False)\`

`.setOutputAsArray(True)`
	
`data7=finisher.transform(data6)`

_`.setOutputAsArray(True)` ist für die weitere Nutzung der Daten wichtig._
## StopWordsRemover aus Spark:
`from pyspark.ml.feature import StopWordsRemover`

`remover = StopWordsRemover(inputCol="finished_stem", outputCol="filtered")`

`data8=remover.transform(data7)`