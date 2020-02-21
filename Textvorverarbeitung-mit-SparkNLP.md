Diese Dokumentation bezieht sich auf die Vorverarbeitung eines Datensatzes mit SparkNLP 1.7.3 für Apache Spark 2.3.2 mit Python 3.6.7.

SparkNLP 1.8.2 und höher funktionieren nur für Spark 2.4.0.

[Hier](https://nlp.johnsnowlabs.com/components.html) ist die Dokumentation von SparkNLP, wobei auch die einzelnen Funktionen, die im Folgenden verwendet werden, detaillierter beschrieben werden.

# Pyspark starten
Um SparkNLP hinzuzufügen muss pyspark so gestarted werden:

`pyspark --packages JohnSnowLabs:spark-nlp:1.7.3`

Tipp: Das Downloaden dauert wenige Sekunden und am Ende erscheint das Logo von Spark, falls zuvor die Installation auch richtig gemacht wurde.
Tipp: Bitte nicht in AtosGP Wlan ausführen, sondern im Gäste Wlan.

# Einlesen der Daten, die vorverarbeitet werden sollen:
`data=spark.read.text(r"Dateipfad_zu_Textdateien")`

Tipp: Spark kann Exceptions auswerfen, die nicht relevant sind (Überprüfung, ob es geklappt hat, anhand folgender Funktion: data.show())

# SparkNLP

## DocumentAssembler: Daten in SparkNLP einlesen

_Der DocumentAssembler wandelt eine DataFrame-Spalte vom Typ string in eine SparkNLP-Spalte von Typ Document um. Es wird eine neue Spalte erstellt._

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

_In der Dokumentation für den DocumentAssembler steht zwar, dass als Input sowohl strings als auch Arrays aus strings genutzt werden können, aber wenn man versucht einen bereits mit SparkML getokenizten Array einzulesen, bekommt man eine Fehlermeldung. Da SparkNLP sowieso nur mit ihrem eigenen Spaltentyp Token arbeitet, macht es mehr Sinn vorher keine Verarbeitung mit SparkML vorzunehmen._

## Tokenizer
_Der Tokenizer wandelt eine Spalte vom Typ Document in eine Spalte vom Typ Token um. Eine SparkNLP-Token_Spalte ist nicht das selbe wie eine Spalte mit dem Output des SparkML Tokenizers. Es wird eine neue Spalte erstellt._
_Der Tokenizer funktioniert nur, wenn er eine Spalte vom Typ Document bekommt._

`tokenizer = Tokenizer() \`

`.setInputCols(["document"]) \`

`.setOutputCol("token") \`

`.addInfixPattern("(\p{L}+)(n't\b)")`

`data3=tokenizer.transform(data2)`

_Der DocumentAssembler und der Tokenizer von SparkNLP müssen eingesetzt werden, da SparkNLP mit speziellen Formaten arbeitet. Der normale Tokenizer aus SparkML kann nicht zu diesem Zweck eingesetzt werden._

_Das Pattern, dass in `.addInfixPattern` verwendet wird, ist noch nicht optimal. Es sorgt dafür, dass Wörter, die nur durch ein Satzzeichen und kein Leerzeichen getrennt werden zu einem Wort vereint werden. (Bsp.: "list,but" wird zu "listbut" antelle zu "list" "but" und "list""(br)" wird zu "listbr" anstelle von "list" "br".)_



## Normalizer zum Entfernen von Satzzeichen, etc.:

_Removes all dirty characters from text following a regex pattern and transforms words based on a provided dictionary._

`normalizer = Normalizer() \`

`.setInputCols(["token"]) \`

`.setOutputCol("normalized")`

_Der Normalizer muss zuerst trainiert werden:_

`norm=normalizer.fit(data3)`

`data4=norm.transform(data3)`

## Lemmatizer:

_Die lexikographische Reduktion der Flexionsformen eines Wortes auf eine Grundform._

`lemmatizer = Lemmatizer() \`

`.setInputCols(["normalized"]) \`

`.setOutputCol("lemma") \`

`.setDictionary(r"Pfad_zum_Dictionary", key_delimiter="\t", value_delimiter="\n")`

_[Hier](https://github.com/michmech/lemmatization-lists) können verschiedensprachige lemmatizing dictionaries runter geladen werden._

`lem=lemmatizer.fit(data4)`

`data5=lem.transform(data4)`

## Stemmer:
_Stemming usually refers to a crude heuristic process that chops off the ends of words in the hope of achieving this goal correctly most of the time, and often includes the removal of derivational affixes._

_Lemmatisierung ist eng mit Stemming verwandt. Der Unterschied besteht darin, dass ein Stemmer mit einem einzigen Wort ohne Kenntnis des Kontexts arbeitet und daher nicht zwischen Wörtern unterscheiden kann, die je nach Wortart unterschiedliche Bedeutungen haben. Stemmer sind jedoch in der Regel einfacher zu implementieren und schneller zu laufen, und die reduzierte Genauigkeit spielt für einige Anwendungen keine Rolle._

_Lemmatization usually refers to doing things properly with the use of a vocabulary and morphological analysis of words, normally aiming to remove inflectional endings only and to return the base or dictionary form of a word, which is known as the lemma._

_Example: If confronted with the token saw, stemming might return just s, whereas lemmatization would attempt to return either see or saw depending on whether the use of the token was as a verb or a noun._

`stemmer = Stemmer() \`

`.setInputCols(["lemma"]) \`

`.setOutputCol("stem")`
	
`data6=stemmer.transform(data5)`

## Normalizer Nr. 2:
_Nach dem selben Muster wie oben._

_Da der Stemmer manche Token leert, müssen diese leeren Klammern entfernt werden. Dafür kann der Normalizer genutzt werden._

## Finisher zum auslesen der Daten aus SparkNLP:
_Der Finisher wandelt eine Spalte vom Typ Token in eine SparkML-DataFrame-Spalte um. `.setOutputAsArray(True)` sorgt dafür, dass die einzelnen Wörter in einem Array gespeichert werden._

_Nach dieser Funktion kann der anfängliche Dataframe mit dem neuen verglichen werden._

`finisher = Finisher() \`

`.setInputCols(["stem"]) \`

`.setIncludeMetadata(False)\`

`.setOutputAsArray(True)`
	
`data7=finisher.transform(data6)`

_`.setOutputAsArray(True)` ist für die weitere Nutzung der Daten wichtig._

## StopWordsRemover aus Spark:

_Stopp-Words sind Wörter, die bei einer Volltextindexierung nicht beachtet werden, da sie sehr häufig auftreten und gewöhnlich keine Relevanz für die Erfassung des Dokumentinhalts besitzen._

_Beispiel: And, or ..._

`from pyspark.ml.feature import StopWordsRemover`

`remover = StopWordsRemover(inputCol="finished_stem", outputCol="filtered")`

`data8=remover.transform(data7)`

## Custom Stopwordsremover:

_Da man den StopWordsRemover von SparkML nur nach den Vorverarbeitungsschritten von SparkNLP durchführen kann, erkennt der StopWordsRemover die gestemmten Tokens nicht mehr als StopWords (Bsp.: "his" wurde zu "hi"). Diese können einfach in einer Liste dem StopWordsRemover übergeben werden, um diese zu entfernen._

`stoplist=["br", "movi", "film", "thi", "hi"]`

`remov=StopWordsRemover(inputCol="filtered", outputCol="filtered2", stopWords=stoplist)`

`data10=remov.transform(data9)`