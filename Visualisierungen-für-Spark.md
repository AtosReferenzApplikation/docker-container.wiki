# Visualisierungen
## WordCloud
Am Beispiel von einer WordCloud für ein LDA Topic.

Die WordCloud nimmt nur Dictionaries entgegen. Versucht man einen Array aus Token zu übergeben, werden nur die ersten Wörter eines Dokumentes für die WordCloud gewählt.

`from wordcloud import WordCloud`

`import matplotlib.pyplot as plt`

### TermIndices=Zahlen der Wörter, termWeights=Gewichtung innerhalt des Topics:
`term=topics.select("termIndices").take(topics.count())`

`weight=topics.select("termWeights").take(topics.count())`

### Erstellung eines Dictionaries Wort:Gewichtung für 1 Topic
`topicdict={vocablist[i]:weight[0][0][i] for i in range(len(term[0][0]))}`

### WordCloud:		
`wordcloud = WordCloud(width = 3000,height = 2000,background_color = 'black').fit_words(topicdict)`
	
`fig = plt.figure(figsize = (40, 30), facecolor = 'k', edgecolor = 'k')`
	
`plt.imshow(wordcloud, interpolation = 'bilinear')`

`plt.axis('off')`

`plt.tight_layout(pad=0)`

`plt.show()`

## LDA Topic Distribution in Säulendiagramm mit matplotlib
[Playlist zu matplotlib Tutorials](https://www.youtube.com/playlist?list=PLQVvvaa0QuDfefDfXb9Yf0la1fPDKluPF) Part 1, 2, 3 und nach Bedarf für die Grundlagen
 
[Säulendiagramm mit gruppierten Säulen](https://www.youtube.com/watch?v=lGF134qNOeM)

`import matplotlib.pyplot as plt`

`import matplotlib.patches as mpatches`

`import numpy`

`top=topics.select("topic").take(topics.count())`

### Distribution aus DataFrame in Listen: _Bilden der y-Werte_
`distri=data14.select("topicDistribution").take(data14.count())`

`y0=[distri[0][0][i] for i in range(len(distri[0][0]))]`

`y1=[distri[1][0][i] for i in range(len(distri[1][0]))]`

`y2=[distri[2][0][i] for i in range(len(distri[2][0]))]`

`y3=[distri[3][0][i] for i in range(len(distri[3][0]))]`

`y4=[distri[4][0][i] for i in range(len(distri[4][0]))]`

### Bilden der x-Werte:
`x=numpy.arange(len(y0))`

### Balken zeichnen lassen, passiert nur im Hintergrund:
_zorder=2 bedeutet, dass das grid nicht über die Balken geht_

`w = 0.15`

`plt.bar(x, y0, width=w, color='red', zorder=2)`

`plt.bar(x+ w, y1, width=w, color='blue', zorder=2)`

`plt.bar(x+ w*2, y2, width=w, color='orange', zorder=2)`

`plt.bar(x+ w*3, y3, width=w, color='green', zorder=2)`

`plt.bar(x+ w*4, y4, width=w, color='yellow', zorder=2)`

### Achsen, etc. beschriften:
`plt.xticks(x+w*2,['Topic0','Topic1','Topic2','Topic3','Topic4'])`

`plt.title('Topic Distribution')`

`plt.xlabel('Topics')`

`plt.ylabel('Distribution')`

### Legende:
`red=mpatches.Patch(color='red',label='Document0')`

`blue=mpatches.Patch(color='blue',label='Document1')`

`orange=mpatches.Patch(color='orange',label='Document2')`

`green=mpatches.Patch(color='green',label='Document3')`

`yellow=mpatches.Patch(color='yellow',label='Document4')`

`plt.legend(handles=[red,blue,orange,green,yellow])`

### Anzeigen lassen:
`plt.grid(axis='y')`

`plt.show()`