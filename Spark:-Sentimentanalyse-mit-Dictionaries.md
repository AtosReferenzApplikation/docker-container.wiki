# Überblick
Bei dieser Variante der Sentimentanalyse wird ein Dictionary auf Basis einer Liste erstellt. Dieses Dictionary enthält als `value` das jeweilige Wort und als `key` den zugeordneten Wert. Dieser Wert ist zwischen -1 und 1, das könnte zum Beispiel so aussehen: {"gut": 0.5, "super": 0.8, "schlecht": -0.5}

Anschließend wird jedes einzelne Wort mit dem Dictionary abgeglichen und ein Zähler, der bei null startet, wird um den jeweils zugeordneten Wert hoch- oder runtergezählt.

**Ergebnis:** Wenn der Zähler am Ende positiv ist, ist das Dokument im Großen und Ganzen auch positiv, wenn der Zähler negativ ist, ist das Dokument auch negativ. Da hier weniger Dokumente richtig zugeordnet wurden als bei der Logistic Regression, ist diese Variante weniger zu empfehlen.

# Code
Unter _Opinion Lexicon_ findet man [hier](https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html#lexicon) eine Liste der positiven und negativen Wörter im Englischen.

Als deutsche Beispieldaten werden [diese](https://github.com/uds-lsv/GermEval-2018-Data) benutzt.

Den kompletten Code findet man im jeweiligen Repository [hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/tree/lea/SentimentAnalysis) die Version mit NLP oder [hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/tree/miriam/Sentiment_Analyse/SA_Dictionary) die Version mit NLTK. Der Ansatz ist jeweils der gleiche, wichtig ist, ob der Code mit oder ohne Wertung ist. Ohne Wertung bedeutet, jedes negative Wort hat den zugeordneten Wert -1 und jedes positive den Wert 1. Diese Variante ist noch weniger zu empfehlen als die Dictionaries mit Wertung.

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

