
[Gaussche Mischverteilung (GMM)](https://spark.apache.org/docs/2.2.0/ml-clustering.html#gaussian-mixture-model-gmm) handelt von der Wahrscheinlichkeitsverteilung der Mischung von Zufallsgrößen aus mehreren verschiedenen Grundgesamtheiten. 

Dabei verwendet Spark den Expectation- Maximization Algorithmus der mathematischen Statistik. 
Die Kernidee des EM-Algorithmus ist es, mit einem zufällig gewählten Modell zu starten, und abwechselnd die Zuordnung der Daten zu den einzelnen Teilen des Modells (Expectation-Schritt) und die Parameter des Modells an die neueste Zuordnung (Maximization-Schritt) zu verbessern.



` from spark.ml.clustering import GaussianMixture `

`gmm = GaussianMixture().setK(2).setSeed(538009335)`

`model.gmm.fit(dataset)`

`print("Gaussians shown as a DataFrame: ")`

`model.gaussiansDF.show(truncate=False)`



_**Vorteile von GMM:**_

– Probabilitischer Rahmen

– Zugehörigkeit zu Clustern angebbar (Posterior)

– Ausgeprägtheit von Clustern bestimmbar

– Modellauswahl möglich (anhand der Likelihood); k-means: optimale Anzahl der Clusters nicht leicht bestimmbar

