Door formatters en linters te gebruiken heb je nettere en schonere code, breng je consistentie en structuur in je code aan. Verder helpt het ook met het aangeven van fouten en errors, waar je anders eerst iets op de server moet bekijken om een foutmelding te krijgen, zie je dit nu gelijk al in je code en werk je dus efficiënter en sneller. Formatters helpen met het maken van nettere code, Linters zoeken errors en foutmeldingen op. Verder worden ook potentiële problemen gedetecteerd voordat je het gaat testen, voorkomt dubbel werk. 

## Formatters

### Prettier

Prettier gaat nadat je de code schrijft het als het ware netjes herschrijven. Het wordt dan opnieuw geprint in de stijl/regels die je vooraf hebt opgesteld. Dit doe je door eerst een .config file te maken en hierin alles vast te stellen, zo kan prettier dit hanteren en aan de hand hiervan de code herschrijven / stylen. 

## Linters

### ESLint

EsLint werkt met een .config file en is gemaakt om errors te vinden, je kunt in je .config zelf regels schrijven. Je kan hier dan ook weer eigen keuzes maken om te laten checken, en verder kan je ook plugins hierop toevoegen. Er zijn veel mogelijkheden bij ESLint, wat het goed maakt, maar ook snel ingewikkeld. Ik kies daarom zelf liever voor een Linter zonder .config die gelijk werkt in de CLI. Ik denk dat hoe meer ervaring je hebt hoe makkelijker je werkt met .config en linters als ESLint. 

### JSLint

JSLint is een linter die ik zelf gebruik en voornamelijk kijkt naar de syntax van je code. De linter checkt constant je code op syntax errors en geeft deze terug. Hierin wordt ook vermeld op welke coderegel en ruimte de error zit, en waarom deze fout is. Omdat je niet met een .config file werkt kun je geen custos aanpassingen maken, maar deze simpliciteit vind ik juist fijn aan JSLint. Wat wel een ding is, is dat JSLint in mijn ogen best 'streng' checkt, dus wanneer je in je .js bestand bijvoorbeeld een variabele hebt en deze geen waarde meegeeft krijg je hier een error voor. Terwijl je in theorie prima dit op de server kan zetten / dit niet per definitie fout is. Het is geen 'clean code' en niet optimaal, maar soms heb je dit nodig. Maar ik denk dat het goed is dat je scherp wordt gehouden hierin en het uiteindelijk ten goede is van je code. 

### JSHint

JSHint is een linter die werkt op de CLI. JSHint draagt vooral bij aan het schrijven van consistentere code. Het fijne aan JSHint is dat het meerdere libraries ondersteund en dus vaak inzetbaar is. 


## Mijn gebruik van linters:

JSLint was een linter die ik al had uit jaar 1, en waar ik graag mee werk en erg tevreden mee ben. Verder heb ik tijdens het onderzoeken van de linters gekeken naar ESLint, maar ik vind dit nog wel groot en onduidelijk. Ik heb nog niet genoeg voorbeelden gezien om goed te weten wat voor soort regels ik hiermee dan wil schrijven, en denk dat dit vooral van pas gaat komen wanneer we samen gaan werken en hierin hetzelfde kunnen gaan schrijven zodat de code gelijk staat. Dit komt dus denk ik nog later van pas. 

Geraadpleegde bronnen:
https://taiyr.me/what-is-the-difference-between-code-linters-and-formatters
https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html
https://jslint.com
https://www.npmjs.com/package/eslint