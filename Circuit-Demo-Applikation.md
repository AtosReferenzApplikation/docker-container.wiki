Eines der tollen Features an Circuit ist die offene API, mit der die Circuit-Funktionalität in eigene Anwendungen integriert werden können. Wir möchten dem potentiellen Kunden BA dieses Feature nicht nur versprechen, sondern gleich in echt zeigen. Dazu gibt es diese Demo App, mit der mögliche BA-Szenarien gezeigt werden können.


## Development

### Getting started

1. Repository klonen: `git clone https://github.com/AtosReferenzApplikation/docker-container.git`
2. Navigiere in den Projektordner und installiere Abhängigkeiten: `cd ./docker-container/angular && npm install`
3. Starte den Development-Server und öffne `localhost:4200` im Browser: `npm start`

### CLI Kommandos

Kommando                        | Beschreibung
--------------------------------|--------------------------------------------------------------------------------------
`npm start`                     | Startet einen development server auf `http://localhost:4200/`
`ng build [--prod]`             | Baut die App für im `dist/` Ordner. Benutze die `--prod` flag für einen production build
`ng test [--watch]`             | Führt unit tests via [Karma](https://karma-runner.github.io) aus. Benutze die `--watch` flag um einen Build <br/>auszuführen, wenn sich die Dateien ändern.
`ng e2e`                        | Führt e2e tests mithilfe von [Protractor](http://www.protractortest.org) durch
`ng lint`                       | Lint code


### Angular Komponenten, Module, etc. generieren

Führe `ng generate component <component-name>` um eine neue Komponente zu generieren. Man kann auch `ng generate directive|pipe|service|class|guard|interface|enum|module` benutzen.
  

### Weitere Hilfe

Für mehr Informationen/Hilfe benutze das Kommando `ng help` oder scha in die [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).

## Circuit API

### Guides zur Entwicklung
- [Getting started](https://circuit.github.io/)
- [Authentifizierung](https://circuit.github.io/oauth.html)
- [Circuit Javascript SDK](https://github.com/circuit/circuit-sdk#circuit-javascript-and-nodejs-sdk)
- [Circuit REST API](https://circuitsandbox.net/rest/v2/swagger/ui/index.html)
- [Beispiele JS SDK](https://circuit.github.io/jssdk.html)
- [Circuit Ionic Starter](https://github.com/circuit/circuit-ionic-starter)

### Benutzer
Folgende Benutzer sind bereits in der [Circuit Sandbox](https://circuitsandbox.net/#/) registriert:  

E-Mail                          | Passwort
--------------------------------|-----------------------------
peter.meier99@gmx.de            | Dr.Mack45
sabine.blau26@mailinator.com    | Dr.Mack45
huber.schmidt45@mailinator.com  | Dr.Mack45
alexa.bezos02@mailinator.com    | Dr.Mack45

- um sich mit der mobile app an der Circuit Sandbox anzumelden muss hinter dem Benutzernamen/E-Mail `#circuitsandbox.net` angehängt werden