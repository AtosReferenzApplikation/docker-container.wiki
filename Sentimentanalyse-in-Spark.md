
# Allgemein

- Ziel der Sentimentanalyse ist es, die Haltung, Stimmung, Meinung und generelle Einstellung von Personen zu verschiedenen Entitäten, wie zum Beispiel Produkten, anderen Personen, Dienstleistungen und aktuellen Themen zu analysieren.

- Sentiment Analyse bezieht sich für gewöhnlich auf subjektive Haltungen von Personen oder Meinungen.

-  Es wird untersucht, ob insgesamt ein positives oder negatives Sentiment vorliegt.

# Vorgehensweise 

- Die Vorverarbeitung (Topic Extraction) ist für die Sentimentanalyse wichtig (bis zum Erstellen der Vektoren)

# Code
`from pyspark.ml.classification import LogisticRegression`
`lr = LogisticRegression(maxIter=100)`

`lrModel = lr.fit(data)`

`predictions = lrModel.transform(data)`

`from pyspark.ml.evaluation import BinaryClassificationEvaluator`

`evaluator = BinaryClassificationEvaluator(rawPredictionCol="rawPrediction")`

`evaluator.evaluate(predictions)`