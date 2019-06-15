# Technische analyse
In dit hoofdstuk leest u over mijn research naar de verschillende gebruikte technieken binnen mijn project. Ik leg de gebruikte technieken uit en beschrijf ik de gemaakte keuzes voor dit project.

## Inhoudsopgave
* [Local](#Local)
* [Terminal](#Terminal)
* [Editors](#Editors)
* [Github](#Github)
* [Linters](#Linters)
* [Node.JS](#NodeJS)
* [NPM](#NPM)
* [Express](#Express)
* [MongoDB](#MongoDB)
* [Templating](#Templating)
* [Deployment](#Deployment)

# Local 

Als beginnende developer is het belangrijk om eerst een fijne enviroment voor jezelf in te stellen. Dit is vaak een heel persoonlijk proces, De ene persoon vind bepaalde shortcuts fijn en de ander houd van extreem veel kleur in zijn text editor. 

## Terminal

Je zult tijdens het developen hoogst waarschijnlijk veel tijd doorbrengen in de cli (command line interface). Dit is in het begin nogal een uitdagende omgeving. Weinig visuele feedback en geen vensters om doorheen te klikken. Het is dus belangrijk dat je jezelf goed thuisvoelt binnen deze terminal. Je kunt hier een hoop aan customizen. je kunt bijvoorbeeld aliassen maken voor commands, kleuren aanpassen etc. Persoonlijk houd ik het liever zo "stock" als mogelijk. Wanneer ik met een issue bezig ben en ik gebruik het internet voor oplossingen wil ik direct die tips kunnen volgen zonder rekening te houden met de aanpassingen die ik zelf heb gemaakt (denk aan aliasses). De enige aanpassing die ik heb gemaakt is de kleur van de tekst. 

<img src="https://i.imgur.com/ryqKZx3.png" width="600" />

Zoals u kunt zien is mijn bovenstaande terminal zeer basic met alleen kleur aanpassingen om voor wat meer contrast te zorgen. Om dit te verwezelijken heb ik deze lijn in mijn .bash_profiles gezet `export PS1="\[\e[38;5;051;48;5;233m\]\u@\h \W $ \[\e[0m\]"`

### Waar heb ik de terminal voor gebruikt?
Ik heb de terminal vooral gebruikt om mijn project te starten (nodemon) en voor git interactie. Denk hierbij vooral aan het commiten van mijn code, switchen van branch en de status van mijn repo gebruiken. Hieronder ziet u mijn meest gebruikte commands.
`nodemon`, `git status`, `git add .`, `git commit -m "commit message"`, `git checkout branch`. Uiteraard is de shell voor nog veel meer te gebruiken dan deze functies. Zo zit er in de terminal ook een ingebouwde text editor genaamd VIM. Hieronder leest u daar meer over.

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


source: https://medium.com/@m_ko/comparison-of-the-best-text-editors-for-web-developers-8562cc948a85

## Mijn keuze: Visual studio code
Ik maak gebruik van visual studio code. Dit komt voornamelijk door de goede ondersteuning in de dev community. Persoonlijk vind ik de ingebouwde terminal erg fijn. Hierdoor hoef je niet steeds van schermen te switchen. Binnen visual studio code maak ik gebruik van een aantal extensions. Dit zijn onder andere HTML5-Boilerplate, om gemakkelijk snel html5 bestanden op te zetten. Beautify, om code na een avond hard werken weer even netjes te krijgen. Markdown preview, om markdown bestanden te bekijken zonder ze in de browser te openen en StyleLint, een linter voor mijn css. Hieronder leest u meer over linters.

<img src="https://i.imgur.com/sxcCms8.png"  />

# Github
Binnen mijn project maak ik gebruik van Github. Github is een populaire website waar open source code kan worden gedeeld. Github maakt ook gebruik van code history in de vorm van commits. Door middel van deze commits kan je precies zien wat er gedaan is binnen een project. Deze commits kan je ook zien als een vorm van backup. Als je een fout constateert kan je terug gaan naar een commit waar het nog werkte. 

## Github flow
Op de afbeelding hieronder ziet u een github flow. Door een feature branch te maken van de master kan je zorgeloos werken aan een feature zonder dat een project in productie veranderd wordt. Wanneer de feature af is kan de gebruiker een pull request aanmaken die de feature branch in de master branch pulled. Deze request wordt gereviewd door andere personen, en besproken. Wanneer de feature goedgekeurd is kan deze gemerged worden in de master branch.

<img src="https://cdn-images-1.medium.com/max/1600/1*iHPPa72N11sBI_JSDEGxEA.png"  />

## Hoe gebruik ik Github binnen mijn eigen project?
Binnen mijn eigen project heb ik eigenlijk alleen gebruik gemaakt van de commits. Ik heb constant gewerkt in de master branch en ik heb geen gebruik gemaakt van issues of pull requests. Dit heeft als reden dat ik de enige ben die aan dit project heeft gewerkt. Ik had gebruik kunnen maken van verschillende branches om verschillende onderdelen van mijn applicatie te ontwikkelen, ik vond het echter makkelijker om in 1 branch te werken om beter het overzicht te kunnen houden.

## Hoe gebruik ik Github binnen het team project?
Het team project was echter wel anders. Hier maakte we wel degelijk beter gebruik van de github flow. We hebben per feature een branch aangemaakt. Wanneer de feature klaar was kon de gene die aan de feature heeft gewerkt een pull request aanmaken om de branch te laten pullen in de master branch. Issues werden vooral gebruikt om probleemstukken te bespreken of informatie te delen. 

# Linters 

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

Pro's en con's zijn geciteerd van onderstaande website:

source: https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49

## Mijn keuze: ES Lint

Ik heb besloten om gebruik te maken van ES Lint omdat dit de meest geaccepteerde linter is. De configureerbaarheid van ES Lint sprak mij aan. Ook sprak mij de error weergave van ES Lint mij meer aan dan die van JS Hint. JS Hint gaf namelijk de error weer maar niet het bijbehorende lijnnummer. Hieronder ziet u mijn ES Lint configuratie:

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

## CSS Linter
Voor mijn css maak ik gebruik van de stylelint plugin in visual studio code. Dit is een relatief basic linter met een default rule set. Deze kunnen echter zoals ES lint aangepast worden binnen de settings van VScode.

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

## MongoDB atlas (DBaaS)
MongoDB atlas is een service die het mogelijk maakt om een cluster te maken waar je jouw database kan draaien. Dit heeft als voordeel dat je niet altijd je local database hoeft te runnen om toegang te hebben tot je database. Het is wel belangrijk dat wanneer je de database omzet van local naar DBaaS de uri veranderd van localhost naar de link naar je cluster binnen je applicatie, anders blijft je applicatie alles naar de locale database schrijven. 

## Mijn structuur

Hieronder ziet u het schema van mijn database structuur. Mijn structuur bestaat uit 3 collections. Login, Reg1, en avatars. In de login collection wordt de data van het inlog formulier opgeslagen. In de Reg1 collection worden de gegevens van de gebruiker opgeslagen die ingevuld worden in het registratieformulier. Deze data kan later in de app gewijzigd worden. In avatars staan de verschillende avatars met 3 verschillende traits. later in de app worden deze avatars gematched aan gebruikers met dezelfde traits. 

<img src="https://github.com/superstephan1/Project-Tech/blob/master/projectFiles/database.png" width="600" />

## Login schema

Hieronder ziet u mijn login schema. Met een if statement vergelijk ik de data uit het login formulier met de data uit de reg1 collection. Wanneer hiervoor een gebruiker wordt gevonden met de find() functie wordt de gebruiker doorgestuurd naar de overzichtspagina.

<img src="https://i.imgur.com/Rk99UDc.png" width="600" />

# Templating

Een templating engine zorgt ervoor dat je statische pagina's kan gebruiken binnen je applicatie. Doordat wij gebruik maken van express kunnen wij ook deze templating engines implementeren. Er zijn net zoals linters veel opties voor templating engines. Zo maakt Express standaard gebruik van Jade. Andere templating engines zijn onder andere EJS en Handlebars. Ik heb voor EJS gekozen omdat die markup het meeste lijkt op standaard HTML. 

## EJS, hoe werkt dat?
EJS heeft zeer veel verschillende functies. Ik heb vooral gebruik gemaakt van partials en het dynamisch renderen van variabelen. Partials kun je zien als modules. Deze kun je dan inladen in de pagina zodat die dynamisch opgebouwd kan worden. Zo heb ik vooral mijn headers gerendered door middel van de partials. 

```
<% include partials/headers/logoutHeader %>
        <form class="mainform" action="profile" method="POST">
                        <fieldset>
                           <legend>Hi <b><%=fullProfile[0].username%></b>, oftwel <b><%=fullProfile[0].choice%></b> pas hier je profiel aan!</legend>
                            <img class="editprofileimage" src="../static/images/avatars/avatarplaceholder.png">
                            <label for="profielfoto">Kies hier je nieuwe profielfoto</label>
                            <input type="file" id="profielfoto" name="profielfoto" accept="image/png, image/jpeg">
                            <textarea name="description" cols="109" rows="5"><%=fullProfile[0].description%></textarea>
                            <select name="genre" id="avatar">
                                <option value="Geen geselecteerd"><%=fullProfile[0].genre%></option>
                                <option value="syfy">syfy</option>
                                <option value="romance">romance</option>
                                <option value="adventure">adventure</option>
                                <option value="action">action</option>
                                <option value="horror">horror</option>
                            </select>
```

Hierboven ziet u een klein deel van de code in mijn profiel pagina. U kunt bovenaan zien dat ik een header partial gebruik en data dynamisch render door middel van de fullProfile variabele.

# Deployment

Het deployen van je app is een grote stap. Het deployen naar een live omgeving kan nog wel eens ingewikkeld zijn. Wanneer je een statische website online zet is er meestal niet zoveel aan de hand. Echter aangezien wij werken met een echte applicatie met database connecties is dit wat lastiger. 

## Services
Tijdens de deployment van mijn applicatie heb ik gebruik gemaakt van 2 verschillende diensten, Zeit.now en Heroku. Zeit.now werdt mij aangeraden als de simpelste deployment service. Dit viel echter tegen en na een aantal onsuccesvolle pogingen ben ik overgestapt naar Heroku. Deze service werkte voor mij een stuk beter. Ik heb Heroku gekoppeld aan mijn Github repository. Hierdoor wordt mijn live versie elke keer bijgewerkt als ik een commit push naar mijn master branch in mijn repository. 

## Key values 
Een belangrijk onderdeel van het live zetten van je applicatie zijn de key values. Dit is de data die je in de .env bestanden van je project hebt staan. Denk aan database links etc. Zonder deze data kan je applicatie niet werken in een live omgeving. 

## Nate op heroku
https://project-tech-nate.herokuapp.com/
