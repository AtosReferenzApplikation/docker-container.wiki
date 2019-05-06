Es werden Dokumente in Form von Vektoren mit _n_ Dimensionen benötigt. K-Means erstellt _k_ Cluster mit _k_ zufälligen Mittelpunkten (Centroiden) und ordnet jedes Dokument dem nächsten zu. Anschließend werden die Centroide so ausgerichtet, dass sie den Mittelpunkt der dazugehörigen Dokumente darstellen. Dieser Schritt wird wiederholt, sprich die Dokumente werden dem nächsten Centroid zugeordnet und diese werden neu ausgerichtet. Der Vorgang endet nach einer bestimmten Anzahl an Iterationen oder sobald kein Dokument mehr Cluster wechselt.

## Centroide und Predictions
`kmeans = KMeans(featuresCol="features", predictionCol="predictions", k = Zahl)`

featuresCol ist die Spalte mit den TFIDF Vektoren (bei unserer TF-IDF-Variante die letzte), predictionCol ist die Spalte, die neu erstellt wird, k ist die Anzahl der Cluster (default: 2)

_Weitere Parameter möglich, [hier](https://spark.apache.org/docs/2.3.2/api/python/pyspark.ml.html#pyspark.ml.clustering.KMeans) die offizielle Doku_

`model = kmeans.fit(rescaledData)`

`predictions = model.transform(rescaledData)`

`predictions` ist der neue DataFrame mit der Nummer des Clusters, zu dem das jeweilige Dokument zugeordnet ist.

`centers = model.clusterCenters()`

`centers` ist ein Array mit den Koordinaten der einzelnen Centroide

## Gütemessung
### Silhouette
Die Silhouette berechnet, wie ähnlich ein Objekt dem eigenen Cluster ist, verglichen mit den anderen Clustern. Gemessen an metrischen Distanzen, wie euklidischer oder Manhatten-Distanz.

`evaluator = ClusteringEvaluator()`

`silhouette = evaluator.evaluate(predictions)`

Der Wert ist zwischen `-1` und `1`. Je höher der Wert, desto besser.

_Wenn viele Werte negativ sind, kann es an einer zu hohen oder einer zu niedrigen Cluster-Anzahl liegen_