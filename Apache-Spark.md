# Installation
Zur Installation von Apache Spark [diesem](https://www.youtube.com/watch?v=IQfG0faDrzE) Tutorial folgen.

**Tipp:** Sollte nach erfolgreicher Installation pyspark aufgrund des Fehlers "_Could not reserve enough space for object heap_" nicht gestartet werden können, dann einfach _exit()_ eingeben und noch mal probieren zu starten.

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