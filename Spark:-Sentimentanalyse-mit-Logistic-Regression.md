Aufbauend auf [diesem](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark%3A-Sentimentanalyse-mit-Dictionaries) Wiki-Eintrag.

[Dieser](https://towardsdatascience.com/sentiment-analysis-with-pyspark-bc8e83f80c35) Towards DataScience Artikel ist eine gute Ressource.

---
Ein weiterer Ansatz für die Sentimentanalyse ist, ein Model anzutrainieren, dass selbstständig entscheiden kann, ob ganze Dokumente positiv oder negativ sind. Dieser Ansatz funktioniert auch ohne neuronales Netz. 

Um diesen Ansatz umsetzten zu können braucht man bereits vorannotierte Daten. Diese liest man in Spark ein. Der daraus resultierende DataFrame sollte so aussehen:

value | label
--- | ---
doc1 | label1
doc2 | label2 

Die Label müssen dabei Zahlen sein, da der Logistic Regression Algorithmus nur mit Zahlen arbeitet.

Ein Beispiel, wie man dies fertigstellt findet man [hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/blob/lea/SentimentAnalysis/SentimentAnalysisML.py) von _**Txt Dateien einlesen**_ bis _**aus vereinter Liste DataFrame erstellen**_.

---
Die Dokumente werden kann der bekannten Vorverarbeitung (**Tokenizen --> Lemmatizen --> StopWordsRemover --> CountVectorizer --> IDF**) unterzogen.

Man muss die Wörter nicht Stemmen, kann man aber. Will man Stemmen, dann tut man dies vor dem StopWordsRemover.

---
Danach beginnt man ein Logistic Regression Model zu trainieren und es auf die Daten anzuwenden:

_Es gibt noch weitere anpassbare Parameter zur LogisticRegression, mit denen ich mich bis jetzt nicht weiter beschäftigt habe._

`lr=LogisticRegression(maxIter=100)`

`lrmodel=lr.fit(data9)`

`data10=lrmodel.transform(data9)`

`Data10` enthält die Spalten **rawPrediction**, **probability** und **prediction**.

Das Gütemaß der Genauigkeit lässt sich folgendermaßen herausfinden:

`accuracy = df10.filter(df10.label == df10.prediction).count() / float(df10.count())`