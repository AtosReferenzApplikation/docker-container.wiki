# Was ist Topic Extraction?
Topic Extraction bezeichnet das Herausfinden des Themas eines Dokuments. Oft werden Machine Learning Algorithmen verwendet. Topic Extraction wird im ML Bereich Topic Modeling genannt.

# Was für Schritte müssen unternommen werden, damit man die Topic Extraction durchführen kann?
### Übersicht:
1. Daten als DataFrame einlesen
2. Vorverarbeitung
* 2.1. Tokenizen
* 2.2. Lemmatizen
* 2.3. Stemmen
* 2.4. StopWords entfernen
3. Term Frequency (TF) und Inverse Document Frequency (IDF)
4. Clustering (wahlweise)
* 4.1. K-means
* 4.2. Latent Dirichlet Allocation (LDA)
* 4.3. Gaussian Mixture Model (GMM)

---
## Daten als DataFrame einlesen:
Apache Spark arbeitet nur mit sogenannten DataFrames. Man kann sie sich wie Tabellen vorstellen. Eine Zeile entspricht dabei einem Dokument. Spark hat ebenfalls die Formate RDD und Dataset. RDDs sind langsamer in der Verarbeitung als DataFrames, sind aber _type safe_. Aktuell wird die Unterstützung für RDDs für neuere Spark Versionen entfernt. Datasets sind der neuste Datentyp in Spark. Sie sollen die Geschwindigkeit von DataFrames mit der _typesafety_ von RDDs verbinden. Datasets werden aktuell nicht in pyspark unterstützt.

Eine Reihe von Textdateien kann man so einlesen:

`df=spark.read.text(r"Dateipfad")`

df ist die Variable, in der der DataFrame abgespeichert wird. Der Dateipfad muss als _raw string_ eingelesen werden.

Unter [Tokenizing](https://github.com/AtosReferenzApplikation/docker-container/wiki/Textvorverarbeitung-NLTK) andere Möglichkeiten zum Erstellen eines Dataframes.

## Vorverarbeitung:
Für die Vorverarbeitung werden zwei separate Dokus geführt. In einer wird Python's [nltk](https://github.com/AtosReferenzApplikation/docker-container/wiki/Textvorverarbeitung-NLTK) und in der anderen [SparkNLP](https://github.com/AtosReferenzApplikation/docker-container/wiki/Textvorverarbeitung-mit-SparkNLP) genutzt.

### Tokenizen
Tokenizen bezeichnet das Aufspalten des strings in Satzform zu einem Array aus strings, bei dem die einzelnen strings die Wörter sind. Satz- und Sonderzeichen werden entfernt.

### Lemmatizen:
Zum Lemmatizen gehört u.a. das Umwandeln von Verben in der Vergangenheit in die Gegenwart und bei Nomen von Plural zu Singular.

### Stemmen:
Beim Stemmen wird jedes Wort auf seinen Wortstamm gebracht. (Bsp.: study (Studie), study (studieren), student (Schüler) → studi)

### StopWords entfernen:
StopWords sind Wörter, die für die Auswertung eines Datensatzes unwichtig sind. (Bsp.: und, aber, an, in, etc.)

Je nach use case könnten andere Wörter unrelevant sein. (Bsp.: Film in Filmreviews) Es könnte sein, dass man seine eigene Liste an StopWords für seinen use case definieren muss.

## Term Frequency und Inverse Document Frequency
**TF** = Wie oft ist ein Wort in einem Dokument vorhanden?

Wir verwenden für TF den CountVectorizer aus Spark und nicht HashingTF, da Spark den Wörtern Zahlen zuordnet. Bei HashingTF kann man sich keine Zuordnung von Wort zu Zahl anzeigen lassen. Das CountVectorizer-Model hat die Funktion .vocabulary. Diese gibt eine Liste des Vocabularys in der Reihenfolge aus, in der die Zahlen den Wörtern zugeordnet sind. (D.h. Wort 8 entspricht vocabulary[8])

`from pyspark.ml.feature import CountVectorizer`

`cv = CountVectorizer(inputCol="Name_der_Spalte", outputCol="Name_der_Spalte", vocabSize=50, minDF=2)`

_vocabSize ist die Anzahl der Wörter, die höchstens ins Vocabulary aufgenommen werden, minDF ist die Anzahl der Dokumente in denen ein Wort mindestens vorkommen muss. Man kann auch z.B. 0,2 angeben, dann muss es in mindestens 20% der Dokumente enthalten sein._

`model = cv.fit(df)`

`vocablist=model.vocabulary`

`df2 = model.transform(df)`

_Das Ergebnis des CountVectorizers ist ein Sparse Vektor._

**IDF** = Wörter, die in vielen Dokumenten vorkommen haben eine geringere Bedeutung, als solche, die nur in wenigen Dokumenten vorkommen.

**TFIDF = TF * IDF**, verbindet beides.

_Da das IDF-Model auf die TF-Vektoren angewendet wird, wendet man TFIDF an._

`from pyspark.ml.feature import IDF`

`idf = IDF(inputCol="Name_der_Spalte", outputCol="Name_der_Spalte")`

`idfModel = idf.fit(df2)`

`df3 = idfModel.transform(df2)`

## Clustering
Um Vorhersagen zu den Dokumenten treffen zu können, muss man sie clustern. Dafür haben wir verschiedene Algorithmen verwendet:

### K-Means
[Hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Clustering:-K-Means) wird K-Means beschrieben.

[Hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark:-Visualisierungen) die dazu gehörige Visualisierung.

### Latent Dirichlet Allocation (LDA)
[Hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Clustering:-LDA) wird die LDA beschrieben.

[Hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark:-Visualisierungen) die dazu gehörige Visualisierung.

### Gaussian Mixture Model (GMM)
[A Gaussian Mixture Model](https://www.geeksforgeeks.org/gaussian-mixture-model/) represents a composite distribution whereby points are drawn from one of k Gaussian sub-distributions, each with its own probability. The spark.ml implementation uses the expectation-maximization algorithm to induce the maximum-likelihood model given a set of samples.

The Apache Spark implementation for that algorithm utilizes an expectation maximization algorithm.

Es handelt sich dabei um die Wahrscheinlichkeitsverteilung der Mischung von Zufallsgrößen aus mehreren verschiedenen Grundgesamtheiten.


_setK(2): Anzahl der Cluster wird selber festgelegt_:


`from pyspark.ml.clustering import GaussianMixture`

`from pyspark.sql import SparkSession`




`gmm = GaussianMixture().setK(2).setSeed(538009335)`

`model = gmm.fit(data12)`

`print("Gaussians shown as a DataFrame: ")`

`model.gaussiansDF.show(truncate=False)`

