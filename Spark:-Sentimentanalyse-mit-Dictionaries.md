# Überblick
Bei dieser Variante der Sentimentanalyse wird ein Dictionary auf Basis einer Liste mit negativen und positiven Wörtern erstellt. Dieses Dictionary enthält als `value` das jeweilige Wort und als `key` den zugeordneten Wert. Dieser Wert ist zwischen `-1` und `1` und gibt Auskunft darüber, ob das Wort mit etwas Positiven oder Negativen asoziiert wird. Das könnte zum Beispiel so aussehen:

`{"gut": 0.5, "super": 0.8, "schlecht": -0.5}`.

Anschließend wird jedes einzelne Wort mit dem Dictionary abgeglichen und ein Zähler, der bei null startet, wird um den jeweils zugeordneten Wert hoch- oder runtergezählt.

**Ergebnis:** Wenn der Zähler am Ende positiv ist, ist das Dokument im Großen und Ganzen auch positiv, wenn der Zähler negativ ist, ist das Dokument auch negativ. Da hier weniger Dokumente richtig zugeordnet wurden als bei der Logistic Regression, ist diese Variante weniger zu empfehlen.

# Code
Unter _Opinion Lexicon_ findet man [hier](https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html#lexicon) eine Liste der positiven und negativen Wörter im Englischen.

Als deutsche Beispieldaten werden [diese](https://github.com/uds-lsv/GermEval-2018-Data) benutzt.

Den kompletten Code findet man im jeweiligen Repository. [Hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/tree/lea/SentimentAnalysis) die Version mit NLP oder [hier](https://github.com/AtosReferenzApplikation/feedback-data-analyzer/tree/miriam/Sentiment_Analyse/SA_Dictionary) die Version mit NLTK. Der Ansatz ist jeweils der gleiche, wichtig ist, ob der Code mit oder ohne Wertung ist. Ohne Wertung bedeutet, jedes negative Wort hat den zugeordneten Wert `-1` und jedes positive den Wert `1`. Diese Variante ist noch weniger zu empfehlen als die Dictionaries mit Wertung.
