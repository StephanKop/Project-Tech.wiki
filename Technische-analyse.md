# Technische analyse
In dit hoofdstuk leest u over mijn research naar de verschillende gebruikte technieken binnen mijn project. Ik leg de gebruikte technieken uit en beschrijf ik de gemaakte keuzes voor dit project.

## Inhoudsopgave
* [local machine](#Local_machine)
* [Node.JS](#NodeJS)
* [NPM](#NPM)

# Local machine

Als beginnende developer is het belangrijk om eerst een fijne enviroment voor jezelf in te stellen. Dit is vaak een heel persoonlijk proces, De ene persoon vind bepaalde shortcuts fijn en de ander houd van extreem veel kleur in zijn text editor. 

## De terminal

Je zult tijdens het developen hoogst waarschijnlijk veel tijd doorbrengen in de cli (command line interface). Dit is in het begin nogal een uitdagende omgeving. Weinig visuele feedback en geen vensters om doorheen te klikken. Het is dus belangrijk dat je jezelf goed thuisvoelt binnen deze terminal. Je kunt hier een hoop aan customizen. je kunt bijvoorbeeld aliassen maken voor commands, kleuren aanpassen etc. Persoonlijk houd ik het liever zo "stock" als mogelijk. Wanneer ik met een issue bezig ben en ik gebruik het internet voor oplossingen wil ik direct die tips kunnen volgen zonder rekening te houden met de aanpassingen die ik heb gemaakt. 
![custom terminal](https://i.stack.imgur.com/jAigj.png)

## Text editors

Een text editor is ook een belangrijke overweging om te maken. Je schrijft hier namelijk je code in en zal hier dus ook de meeste tijd doorbrengen. Hieronder zie je een vergelijking tussen de bekendste text editors.

### Visual studio code 
* Built-in Git commands
* IntelliSense, which goes beyond highlighting and autocompletion with smart completions
* Debugging directly from the editor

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

