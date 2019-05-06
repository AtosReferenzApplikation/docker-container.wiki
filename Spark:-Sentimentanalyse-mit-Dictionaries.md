
# Allgemein

- Ziel der Sentimentanalyse ist es, die Haltung und Stimmung zu verschiedenen Entitäten, wie zum Beispiel Produkten, anderen Personen, Dienstleistungen und aktuellen Themen zu analysieren.

- Sentiment Analyse bezieht sich für gewöhnlich auf subjektive Haltungen von Personen oder Meinungen.

-  Es wird untersucht, ob insgesamt ein positives oder negatives Sentiment vorliegt.

# Vorgehensweise 
Es gibt zwei Möglichkeiten, wie eine Sentimentanalyse durchgeführt werden kann.
1. Erstellen von Dictionaries
2. Durch Logistic Regression

## Dictionaries
Diese Variante wird [hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark%3A-Sentimentanalyse-mit-Dictionaries) erklärt

## Logistic Regression
Diese Variante wird [hier](https://github.com/AtosReferenzApplikation/docker-container/wiki/Spark%3A-Sentimentanalyse-mit-Logistic-Regression) erklärt

## Fazit
Die Dictionaries beziehen sich jeweils auf eine externe Liste, welche aus dem Internet runtergeladen werden kann. Da es jedoch je nach Anwendungsfall auf spezifisches Vokabular ankommt und bei den Listen viele syntaktische und semantische Fehler auftreten können, ist die Logistic Regression zu bevorzugen. Des Weiteren ist die Sentiment Analyse mit Modellen schneller und trainierbar.

