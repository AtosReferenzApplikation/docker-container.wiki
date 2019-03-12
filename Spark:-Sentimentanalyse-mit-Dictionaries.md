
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

## Sentimentanalyse auf Englisch

Englische Sentiment- Listen werden eingelesen:

1. Liste mit negativen Wörtern:

`neg=spark.read.text(r"Dateipfad")`

`Neg=neg.take(neg.count())`

`neglist=[Neg[x][0] for x in range(len(Neg))]`

2. Liste mit positiven Wörtern:

`pos=spark.read.text(r"C:\Users\A704081\Downloads\opinion-lexicon-English\positive-words.txt")`

`Pos=pos.take(pos.count())`

`poslist=[Pos[x][0] for x in range(len(Pos))]`

3. Daten, die analysiert werden, werden eingelesen + Vorverarbeitung

4. DataFrame zu nested list:

`words=data7.select("filtered").take(data7.count())`

`docWordsList=[[words[y][0][x] for x in range(len(words[y][0]))] for y in range(len(words))]`

5. Counter wird in die Liste eingebaut (manuell):

`CounterList=[0 for x in range(data7.count())]`

`for x in range(data7.count()):`

    for y in docWordsList[x]:

        if y in poslist:

            CounterList[x]+=1

        if y in neglist:

            CounterList[x]-=1

6. Manuelle Bearbeitung des Counters:

 Liste wird in negativ und positiv unterteilt (Separated Counter/ nested list [pos,neg]):

`CounterList2=[[0,0] for x in range(data7.count())]`

- Falls das Wort in positiver Liste ist: Counter +1

  `if y in poslist:`

            CounterList2[x][0]+=1

- Falls das Wort in negativer Liste ist: Counter -1

  `if y in neglist:`

            CounterList2[x][1]-=1 



