Met een template Engine kun je dynamische content gaan creëren. Dit doe je door een map te maken genaamd **views** waar je vervolgens je template met extensie in plaatst. De server gaat dit vervolgens renderen naar de frontend, en hiermee kun je stukken code via je template laden. Bijvoorbeeld: de <body> in het HTML bestand moet overal hetzelfde zijn, dan kun je in je views hier een bestand van maken ,en in de andere HTML bestanden alleen dit stukje implementeren, en op de frontend wordt dan overal die juiste code geladen. Hiermee werk je sneller met templates, kun je dynamisch werken (door bijvoorbeeld de <title> tag in het template te zetten, en in de parameters de title mee te geven, dan wordt deze in de HTML geladen als title) Zo hoef je niet statisch aan de bestanden te werken en te veranderen, maar kun je de waardes meegeven. 

Ik heb onderzoek gedaan naar de volgende template engines:

## EJS 

EJS werd in de voorbeelden van backend veel gebruikt en vooral behandeld als voorbeeld. Hierdoor was ik geneigd om voor EJS te kiezen, omdat ik dan denk 'dan kan ik de voorbeelden volgen en meewerken'. Maar na het bekijken en installeren van EJS kwam ik erachter dat ik het helemaal geen fijne documentatie en manier van schrijven vond. Het implementeren van het template met <% en if statements hierdoor vond ik onwijs verwarrend en helemaal niet als 'clean code' aanvoelen. 

```<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```


## Pug

Pug vond ik verwarrend eruit zien omdat het teveel leek op HTML maar toch echt net anders geschreven werd. Hiermee moest de HTML dan ook anders geschreven gaan worden, en omdat we dit nu al 1.5 jaar op de originele manier doen weet ik van mezelf dat ik daar ongetwijfeld tegenaan ga lopen. Dus ik was er eigenlijk al snel veruit dat Pug niet te juiste template Engine ging zijn voor mij. 

```html
  head
    title= title
  body
    h1= message
```


## Handlebars (gekozen template Engine)

Bij het bekijken van handlebars kwam ik erachter dat ik de manier van schrijven een stuk duidelijk vond en minder complex. Dit in combinatie met de voorbeelden van Janno tijdens de colleges waarin hij met handlebars werkte en hier enthousiast over was heb ik deze geïnstalleerd om te kijken of ik er mee weg kwam. Het fijne aan handelbaars vond ik de korte notatie, de HTML bleef zoals het hoorde en de code bleef 'clean' voor mijn gevoel. Na wat onderzoek op het internet en zoeken naar manieren om ermee te werken ben ik ermee begonnen. De eerste test van mij was de body in handelbars zetten en toevoegen als template, dit werkte. Toen heb ik de <title> tag in het template gezet en deze in de .js dynamisch toegevoegd als parameter, toen dit werkte en goed ging was ik overtuigd en heb ik gekozen voor handlebars. 


```
<p>{{firstname}} {{lastname}}</p>
```


Geraadpleegde bronnen:
https://handlebarsjs.com/guide/#installation
https://expressjs.com/en/guide/using-template-engines.html
https://ejs.co
https://www.npmjs.com/package/pug