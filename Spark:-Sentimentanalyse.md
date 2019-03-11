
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

# Sentimentanalyse mit Zähler:
Als Alternative zur Sentimentanalyse mit Machine Learning, kann man einen einfachen Zähler verwenden. Dafür braucht man ein Dokument in dem Wörtern einem Sentiment zugeordnet sind. Am besten sollte dieses ebenfalls eine Gewichtung innerhalb des Sentiments beinhalten. (Z.B. gut = 0,5 , fantastisch = 1 , o.ä.)

Wenn man die zu bewertenden Dokumente in Listen aus Tokens umgewandelt und diese in verschachtelte Listen übertragen hat, geht man die Listen und Tokens durch. Sollte ein Token in den Sentiment-Listen vorkommen lässt man den Zähler um die Gewichtung hochzählen. Ist der Zähler positiv, ist das Dokument positiv, ist er negativ ist es negativ.

[Hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/tree/lea/SentimentAnalysis) lassen sich komplette Code Beispiele finden.

Unter _Opinion Lexicon_ findet man [hier](https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html#lexicon) eine Liste der positiven und negativen Wörter im Englischen.

Als deutsche Beispieldaten verwende ich [diese](https://github.com/uds-lsv/GermEval-2018-Data).
