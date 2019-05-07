# Installation
Zur Installation von Apache Spark [diesem](https://www.youtube.com/watch?v=IQfG0faDrzE) Tutorial folgen.

**Wichtig:** Spark 2.4.0 funktioniert nicht auf Windows! Bitte Spark 2.3.2 oder 2.3.3 installieren. (Stand: Mai 2019)
Außerdem wird hierbei Python nicht mit installiert, das muss separat gemacht werden. Python 3.7 funktioniert nicht mit Spark, deshalb 3.6 installieren.

**Tipp:** Sollte nach erfolgreicher Installation pyspark aufgrund des Fehlers "_Could not reserve enough space for object heap_" nicht gestartet werden können, dann einfach _exit()_ eingeben und noch mal probieren zu starten.

**Tipp:** Nach der Einrichtung der Umgebungsvariablen Abspeicherung durchführen, cmd.exe schließen und neustarten, damit die Updates der Umgebungsvariablen auch gemacht werden.

**Daten:** Unsere englischen Test- und Trainingsdaten findet man [hier](https://www.kaggle.com/iarunava/imdb-movie-reviews-dataset). Diese bestehen jeweils aus einer Zeile Filmrezension und eignen sich gut zum Ausprobieren und Testen.

# Use cases
[Quelle](https://www.qubole.com/blog/apache-spark-use-cases/)
## 1. Streaming Data
 - Streaming ETL (exctract, transform, load)
 - Data enrichment
 - Trigger event detection
 - Complex session analysis
## 2. Machine Learing
 - Run repeated queries on data
 - Process machine learning algorithms
 - Clustering
 - Classification
 - Dimensionality reduction
 - Predictive intelligence
 - Customer segmentation
 - Sentiment analysis
## 3. Interactive analysis
 - Structured Streaming gives the ability to use interactive queries against live data
## 4. Fog Computing
 - Key stack component (Spark Streaming)
 - Interactive real-time query tool (Shark)
 - Machine learning library (MLlib)
 - Graph analysis engine (GraphX)
### Downsides of Spark
Spark was not designed as a multi-user environment

# Alternativen zu Apache Spark
[Quelle](https://www.whizlabs.com/blog/apache-spark-alternatives/)

**1. Apache Storm:**
- open source framework for stream processing created by Twitter
- contains open source parts like Zookeeper, Kafka, ZeroQM
- used with any programming language
- fault-tolerant, scalable, easy to operate

**2. Apache Flink:**
- open source platform for stream and batch processing at huge scale
- fault tolerant operator based instead of micro-batch model (Spark)

**3. SAS:**
- big data solutions for managing data sets effectively
- for distributed and in-memory data manipulation
- data exploration, text analytics, classification or predictions, filtering, matrix factorization

**4. TIBCO StreamBase:**
- has LiveView data mart
- creates in-memory warehouse

**5. IBM InfoSphere:**
- has Eclipse-based IDE
- better performance than Storm
- fraud detection ability, network management features
- stream applications written in SPL

**6. Apama:**
- by Software AG
- Applications authored in EPL
- stteaming analysis for IoT devices, financial exchanges, fraud detection, social media, etc

**7. Upsolver**

# Wichtige Komponenten Sparks
Spark besteht aus vier Hauptlibraries:
- Spark SQL and DataFrames
- MLlib
- GraphX
- Spark Streaming

# Quickstart durcharbeiten
[Quickstart](https://spark.apache.org/docs/latest/quick-start.html)

**Tipp:** Wenn im Quickstart aufgefordert wird einen Dateipfad anzugeben, so muss dieser als _raw string_ (r"Datei\Pfad\Bla") angegeben werden.

# Welche Analysen kann man mit Spark durchführen?
- [Spark SQL](https://spark.apache.org/sql/)
- [Spark Streaming](https://spark.apache.org/streaming/) zur Analyse von Streamingdaten.
- Machine Learning [MLlib](https://spark.apache.org/mllib/)
- [GraphX](https://spark.apache.org/graphx/)

# Wie kommt Spark an Daten?
- Spark SQL hat Zugriff auf die Datenquellen Hive, Avro, Parquet, ORC, JSON und JDBC.
- Spark Streaming kann Daten von HDFS, Flume, Kafka, Twitter und ZeroMQ lesen. Es lassen sich auch eigene Datenquellen definieren.
- MLlib hat Zugriff auf Daten in  HDFS, Apache Cassandra, Apache HBase und Apache Hive.

# CheatSheet
[Hier](https://www.qubole.com/resources/pyspark-cheatsheet/) findet man ein CheatSheet mit den wichtigsten Spark Befehlen.