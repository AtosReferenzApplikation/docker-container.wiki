[Dieser](https://towardsdatascience.com/sentiment-analysis-with-pyspark-bc8e83f80c35) Towards DataScience Artikel ist eine gute Ressource.

---
Ein Ansatz für die Sentimentanalyse ist, ein Model anzutrainieren, dass selbstständig entscheiden kann, ob ganze Dokumente positiv oder negativ sind. Dieser Ansatz funktioniert auch ohne neuronales Netz und ist eine Art **supervised Learning**. Voraussetzung sind annotierte Daten, auf deren Basis ein Modell erstellt wird, das den Zusammenhang zwischen der Lage im Koordinatensystem und dem Label (= wie das Dokument annotiert ist) herstellt. Wenn ein neuer Datensatz eingelesen wird, wird der Vektor mit den im Modell vorhandenen Vektoren verglichen und dann das wahrscheinlichste Label ermittelt.

Die annotierten Daten liest man in Spark ein. Der daraus resultierende DataFrame sollte so aussehen:

value | label
--- | ---
doc1 | label1
doc2 | label2 

Die Label müssen dabei Zahlen sein, da der Logistic Regression Algorithmus nur mit Zahlen arbeitet. Als Beispiel 0 für ngativ und 1 für positiv.

Ein Beispiel, wie man dies fertigstellt findet man [hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/blob/lea/SentimentAnalysis/SentimentAnalysisML.py) von _**Txt Dateien einlesen**_ bis _**aus vereinter Liste DataFrame erstellen**_.

---
Ob man die Daten der bekannten Vorverarbeitung durchzieht ist zu prüfen. Wir haben teilweise genauere Ergebnisse erhalten, wenn wird nur **Tokenizer** --> **CountVectorizer** --> **IDF** --> **LogisticRegression** angewendet haben. Je nach Datensatz und Code sind auch **Lemmatizer** oder **n-Grams** sinnvoll.

---
### n-Grams
N-Grams sind Aneinanderreihungen von _n_ aufeinander folgenden Tokens. [Hier](https://blog.xrds.acm.org/2017/10/introduction-n-grams-need/) eine kurze Erklärung.

`from pyspark.ml.feature import NGram`

`ngram = NGram(n=2, inputCol="tokens", outputCol="ngrams")`
_In diesem Fall ein  Bigram (2-Gram), da n=2_

`ngramDataFrame = ngram.transform(data)`

---
Danach beginnt man ein Logistic Regression Model zu trainieren und es auf die Daten anzuwenden:

_Es gibt noch weitere Parameter zur Anpassung der LogisticRegression, die in der Spark-Doku nachschlagbar sind._

`lr=LogisticRegression(maxIter=100)`

`lrmodel=lr.fit(data9)`

`data10=lrmodel.transform(data9)`

`Data10` enthält die Spalten **rawPrediction**, **probability** und **prediction**.

Das Gütemaß der Genauigkeit lässt sich folgendermaßen herausfinden:

`accuracy = df10.filter(df10.label == df10.prediction).count() / float(df10.count())`