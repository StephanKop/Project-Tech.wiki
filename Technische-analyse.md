# Technische analyse
In dit hoofdstuk leest u over mijn research naar de verschillende gebruikte technieken binnen mijn project. Ik leg de gebruikte technieken uit en beschrijf ik de gemaakte keuzes voor dit project.

## Inhoudsopgave
* [Local](#Local)
* [Terminal](#Terminal)
* [Editors](#Editors)
* [Linters](#Linters)
* [Node.JS](#NodeJS)
* [NPM](#NPM)
* [Express](#Express)
* [MongoDB](#MongoDB)

# Local 

Als beginnende developer is het belangrijk om eerst een fijne enviroment voor jezelf in te stellen. Dit is vaak een heel persoonlijk proces, De ene persoon vind bepaalde shortcuts fijn en de ander houd van extreem veel kleur in zijn text editor. 

## Terminal

Je zult tijdens het developen hoogst waarschijnlijk veel tijd doorbrengen in de cli (command line interface). Dit is in het begin nogal een uitdagende omgeving. Weinig visuele feedback en geen vensters om doorheen te klikken. Het is dus belangrijk dat je jezelf goed thuisvoelt binnen deze terminal. Je kunt hier een hoop aan customizen. je kunt bijvoorbeeld aliassen maken voor commands, kleuren aanpassen etc. Persoonlijk houd ik het liever zo "stock" als mogelijk. Wanneer ik met een issue bezig ben en ik gebruik het internet voor oplossingen wil ik direct die tips kunnen volgen zonder rekening te houden met de aanpassingen die ik heb gemaakt. 
![custom terminal](https://i.stack.imgur.com/jAigj.png)

Bovenstaande afbeelding is niet mijn terminal aangezien ik hem zo stock mogelijk houd.

## Editors

Een text editor is ook een belangrijke overweging om te maken. Je schrijft hier namelijk je code in en zal hier dus ook de meeste tijd doorbrengen. Hieronder zie je een vergelijking tussen de bekendste text editors.

### Visual studio code <img src="https://code.visualstudio.com/assets/updates/1_35/logo-stable.png" width="20" />
* Built-in Git commands
* IntelliSense, which goes beyond highlighting and autocompletion with smart completions
* Debugging directly from the editor
* Build in terminal

### Atom <img src="https://cdn1.iconfinder.com/data/icons/social-media-2106/24/social_media_social_media_logo_atom-512.png" width="20" />
* Highly customizable
* Build in tool to create own plugin

### Brackets <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Brackets_Icon.svg/1200px-Brackets_Icon.svg.png" width="20" />
* Simple UI
* Many shortcuts and addons
* Live preview build in

### VIM
* Build in terminal
* Good documentation because of the release in 1991
* Learning curve higher than other text editors

## Mijn keuze: Visual studio code
Ik maak gebruik van visual studio code. Dit komt voornamelijk door de goede ondersteuning in de dev community. Persoonlijk vind ik de ingebouwde terminal erg fijn. Hierdoor hoef je niet steeds van schermen te switchen. 

<img src="https://i.imgur.com/sxcCms8.png"  />

## Linters 

Code linten is een manier om je code aan een kwaliteits standaard te laten voldoen. Er zijn veel verschillende linters die elk ook nog voor verschillende talen werken. Hieronder zie je een vergelijking tussen verschillende JS linters. 

### JS Lint

#### Pro's
* It comes pre-configured and is ready to go

#### Con's

* It is not user configurable
* It is not extensible — we cannot add custom rules
* It does not very good documentation
* Difficult to identify the rule which is failing
* No support for ES6 or React

### JS Hint

#### Pro's
* It has very good community support
* Configurable — we can easily configure, enable/disable rules
* Has support for many libraries out of the box, like jQuery, QUnit, NodeJS, Mocha
* Supports basic ES6

#### Con's

* Difficult to know which rule is failing
* Not extensible — we cannot create custom rules
* Does not support React

### ES lint

#### Pro's
* Completely configurable — we can configure/enable/disable any rule
* Extensible — We can create our own rules
* Has a rich set of existing rules as per best practices
* Completely supports ES6 and React
* Easy to understand output with rule names
* Rules are very well documented with examples
* Configured through a configuration file (json/yaml/js) — Easy to share configuration across team members
* Easy integration with IDE

#### Con's

* Needs initial configuration to get started
* A bit slow

## Mijn keuze: ES Lint

Ik heb besloten om gebruik te maken van ES Lint omdat dit de meest geaccepteerde linter is. Ook sprak mij de configureerbaarheid van ES Lint aan. Hieronder ziet u mijn configuratie:

```module.exports = {
    "env": {
        "browser": true,
        "es6": true,
        "node": true,
    },
    "extends": "eslint:recommended",
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "rules": {
        "semi": ["error", "always"],
        // "quotes": ["error", "double"],
        // "indent": ["error", "tab"],
        "linebreak-style": ["error", "unix"],
    }
}; 
```

Pro's en con's zijn geciteerd van onderstaande website:

source: https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49

# NodeJS

Node.JS is een javascript runtime enviroment. Node.JS draait op de V8 javascript runtime engine. Deze engine vertaald de javascript code naar machine code. Deze code kan door de cpu direct worden uitgevoerd zonder eerst geïnterpreteerd te worden. 

## Blocking I/O vs Non-Blocking I/O
Node.Js is gebaseerd op event gedreven non-blocking i/o. i/o operaties zijn het schrijven naar of lezen van een externe bron. De term blocking komt van het "operating system process model". Een multitasking operating system geeft elke taak een label voordat deze aan de cpu worden doorgegeven. Een event wordt gelabeld als blocked als het nog moet wachten op een I/O operatie. Dit heeft als gevolg dat heel het programma moet wachten op het event wanneer het als blocked wordt gelabeld. Een non-blocking systeem wacht niet op deze I/O operaties. Dit zorgt er dus voor dat het systeem niet opgehouden wordt wanneer er een I/O operatie uitgevoerd wordt. 

## Waarom gebruiken wij Node.JS?
Wij gebruiken Node.JS omdat deze gebruikt maakt van een non-blocking i/o systeem. Dit heeft als voordeel dat de code server side sneller uitgevoerd kan worden, omdat er verschillende i/o operaties kunnen plaats vinden zonder het systeem op te houden. 

Source: https://nodejs.org/de/docs/guides/blocking-vs-non-blocking/

# NPM
NPM oftwel **N**ode **P**ackage **M**anager is de grootste organisatie op het gebied van open-source packages. NPM is een platform waar developers hun packages kunnen sharen en gebruiken. 

## Dependencies
Package uit de naam Node package manager stamt af van het package.json bestand wat je in een node project gebruikt. In dit bestand staat de basis informatie over jouw project. De naam, link naar je github repo, startup scripts etc. In de package.json staan echter ook dependencies. Dit zijn packages waar je project "dependant" van is. Deze packages zijn dus noodzakelijk om jouw app goed te kunnen runnen. Dit is dus een goede manier om het samenwerken tussen developers aan 1 project te stimuleren. Dependencies kunnen geinstalleerd worden op via de commandline `npm install dependency --save` of door ze handmatig in de package.json te zetten en dan een `npm install` uit te voeren.

## Waarom NPM?
NPM is er vooral om het leven van developers makkelijker te maken. Door als developer packages te gebruiken hoef je niet steeds opnieuw het wiel uit te vinden. Er is namelijk grote kans dat iemand ooit al hetzelfde probleemstuk heeft gehad en het al opgelost heeft. 

source: https://docs.npmjs.com/about-npm/

# Express
Express.js is een web applicatie framework voor Node.JS. Door middel van express kan je gemakkelijk een simpele server opzetten. Express maakt gebruik van middleware. Dit zorgt voor de connectie tussen de client en de server. 

## Wat doen wij met Express.js?
* Routes naar verschillende pagina's aanmaken.
* Dynamisch pagina's renderen.
* Communicatie tussen client en server.

Voorbeeld express route:
```
app.get('/interests', function(req, res){
    if (!req.session.name) {
        res.redirect('/notLoggedIn')
    }
    res.render('interests.ejs');
});
```

# MongoDB 

MongoDB is een organisatie die alle diensten levert op het gebied van databases. Zo bieden zei DBaaS(Database as a service) tools zoals MongoDB atlas en monitoring tools zoals MongoDB Compas.

## SQL vs NOSQL
SQL databases gebruiken structured query language voor het plaatsen en aanpassen van data. Dit is een veilige optie die gestructureerd data kan plaatsen. Dit kan echter ook restrictief zijn aangezien je gebonden bent aan database modellen. NOSQL is echter zeer dynamisch, data kan opgeslagen worden in zeer veel verschillende vormen.
Met een NOSQL database kan je dus documenten aanmaken zonder eerst het model te definiëren. MongoDB maakt gebruik van NOSQL, dit heeft voor ons dus als voordeel dat het zeer flexibel met onze data omgaat.

Source: https://medium.com/xplenty-blog/the-sql-vs-nosql-difference-mysql-vs-mongodb-32c9980e67b2

## Mijn structuur
<img src="https://github.com/superstephan1/Project-Tech/blob/master/projectFiles/database.png" width="600" />
