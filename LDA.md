[Latent Dirichlet allocation (LDA)](https://spark.apache.org/docs/2.2.0/ml-clustering.html#latent-dirichlet-allocation-lda)  ist ein generatives Wahrscheinlichkeitsmodell für „Dokumente“.
In den meisten Fällen werden Textdokumente verarbeitet, in denen Wörter gruppiert werden, wobei die Wortreihenfolge keine Rolle spielt.
LDA nimmt TFIDF-Vektoren entgegen. Aus diesen generiert der Algorithmus eine Anzahl an Topics. Diese Topics bestehen aus einer Anzahl an Wörtern und ihren zugehörigen Gewichtungen innerhalb des Topics.

Wendet man das Model auf die Daten an bekommt man einen Vektor mit der Übereinstimmung des Dokumentes mit jedem der Topics als Ergebnis.

_k=Anzahl der Themen, maxIter=Anzahl der Wörter im Topic:_

`lda = LDA(k=5, maxIter=5)`

`LDAmodel = lda.fit(data12)`

`ll = LDAmodel.logLikelihood(data12)`

`lp = LDAmodel.logPerplexity(data12)`

`print("The lower bound on the log likelihood of the entire corpus: " + str(ll))`

`print("The upper bound on perplexity: " + str(lp))`

_Die Zahl hinter describeTopics ist die Anzahl der Wörter, die angezeigt werden soll, maximal maxIter von oben:_

_**Man beachte, dass die Wörter hier als die Ihnen zugeordnete Zahl dargestellt werden und somit vor jeglichen Interpretationsversuchen eine Zuordnung stattfinden muss.**_

`topics = LDAmodel.describeTopics(5)`

`print("The topics described by their top-weighted terms:")`

`topics.show(truncate=False)`

`data13 = LDAmodel.transform(data12)`