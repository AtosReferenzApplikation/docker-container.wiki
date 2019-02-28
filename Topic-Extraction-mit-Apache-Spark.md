# Was ist Topic Extraction?
Topic Extraction bezeichnet das Herausfinden des Themas eines Dokuments. Oft werden Machine Learning Algorithmen verwendet. Topic Extraction wird im ML Berecih Topic Modeling genannt.

# Was für Schritte müssen unternommen werden, damit man die Topic Extraction durchführen kann?
### Übersicht:
1. Daten als DataFrame einlesen
2. Vorverarbeitung:
* 2.1. Tokenizen
* 2.2. Lemmatizen
* 2.3. Stemmen
* 2.4. StopWords entfernen
3. Term Frequency (TF) und Inverse Document Frequency (IDF)
4. Clustering
* 4.1. K-means
* 4.2. Latent Dirichlet Allocation (LDA)

---
## Daten als DataFrame einlesen:
Apache Spark arbeitet nur mit sogenannten DataFrames. Man kann sie sich wie Tabellen vorstellen. Eine Zeile entspricht dabei einem Dokument. Spark hat ebenfalls die Formate RDD und Dataset. RDDs sind langsamen in der Verarbeitung als DataFrames, sind aber _type safe_. Aktuell wird die Unterstützung für RDDs für neuere Spark Versionen entfernt. Datasets sind der neuste Datentyp in Spark. Sie sollen die Geschwindigkeit von DataFrames mit der _typesafety_ von RDDs verbinden. Datasets werden nicht in pyspark unterstützt.

Eine Reihe von Textdateien kann man so einlesen:

`df=spark.read.text(r"Dateipfad")`

Df ist die Variable, in der der DataFrame abgespeichert wird. Der Dateipfad muss als _raw string_

