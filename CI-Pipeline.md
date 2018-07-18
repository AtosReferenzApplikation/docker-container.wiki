# Bestandteile einer CI Pipeline

## Kernelemente

Die Kernelemente einer CI bestehen hauptsächlich aus einer build, bundling, testing und pushing Phase.
In der build Phase wird der Branch, der versucht wird mit dem Masterbranch zu mergen, pseudo mäßig gemerged.
Das hat zur Folge dass man testen kann, ob der entwickelte Branch auch wirklich in die komplette Entwicklungsumgebung passt, ohne ihn direkt zu implementieren.
In der bundling Phase wird dann ein fertiges Paket geschnürt, welches dann in der testing Phase auf Funktionalität geprüft wird.
Wenn diese Tests dann nicht erfolgreich durchlaufen wurden wird eine Fehlermeldung ausgegeben und nicht gemerged.
Wenn die Tests erfolgreich sind, gibt es zwei Möglichkeiten:
Entweder man schließt die CI Pipeline ab, indem man den Branch merged und dann auf einer Staging Umgebung deployt (continuous deployment), oder aber man testet schon vor dem Mergen in einer staging Umgebung und ist dann, wenn der Test ebenfalls erfolgreich durchlaufen wurde, direkt bereit das Produkt auszuliefern, was unter continuous delivery fallen würde.

## Testinhalte

In den oben genannten Tests soll vor allem die Funktionalität des Produktes getestet werden im Hinblick auf eine Integration mit dem Masterbranch. Sprich man will in der CI Pipeline testen, ob sich der entwickelte Branch auch in den Matserbranch fehlerfrei integrieren lässt.
Die Tests in der Staging Umgebung sind dann vor allem dafür gedacht, um zu prüfen ob die Software auch auslieferbar ist und auf einer anderen, neutralen Umgebung
läuft.
Sind diese Tests abgeschlossen kann das Produkt ausgeliefert werden und funktioniert auf jeder Maschine.


# Tools

## Travis CI

### Vorteile

Als CI Tool wird Travis CI verwendet. Travis hat die Vorteile gegenüber
anderen Tools, dass es zum einem gehostet ist, was die Installation und Konfiguration 
erleichtert und in gewissem Maße abnimmt. Zum anderen wird Travis durch eine YAML Datei 
konfiguriert, was eine einfache Konfiguration ermöglicht. Des Weiteren ist es für Open Source Projekte 
kostenlos und speziell für GitHub ausgelegt.

### Nachteile

Nachteile ergeben sich nur dann, wenn man keine Open Source Projekte starten möchte, da dann Travis
nicht mehr kostenlos ist. Außerdem kann es sein, dass man für manche Konfigurationen auch 
Drittanbieter Software benötigt.

## Alternativen

### Jenkins

Weitere Tools die ebenfalls in Betracht gezogen werden müssen, aber aus unterschiedlichen Gründen nicht benutzt werden sind Jenkins und Cricle CI. Jenkins hat den Nachteil, dass des nicht gehostet wird, und demnach komplett installiert, konfiguriert und auf dedizierten Servern laufen muss. Außerdem erfolgt die Konfiguration nicht über eine YAML Datei und kann sehr aufwendig werden.
Man hat zwar den Vorteil, dass Jenkins immer kostenfrei nutzbar ist, man ein umfangreiches Plugin System hat und viele Konfigurationsmöglichkeiten, was es zu einem sehr empfehlenswerten Tool macht für größere Projekte, aber zum Kennenlernen einer CI/CD Pipeline ist hier Travis die bessere Wahl.

### Circle CI

Circle CI auf der anderen Seite ist wie Travis gehostet und über eine YAML Datei konfigurierbar, kostenlos, so wie einfach und schnell zu starten.
Allerdings unterstützt es nur die Ubuntu Versionen 12.04 und 14.04, so wie MacOS. Außerdem ist die Anzahl an Sprachen die supportet werden sehr begrenzt (Go (Golang), Haskell, Java, PHP, Python, Ruby/Rails, Scala).
