In de JavaScript taal spreken we van twee soorten scopes:
- Global scope
- Local scope

Kort samengevat: Variabelen die gedefinieerd zijn in een functie zitten in de **locale scope** en variabelen gedefinieerd buiten een functie zitten in de **globale scope**. Elke functie maakt dus weer een nieuwe scope. 

## Globale scope

Wanneer je begint met schrijven van JavaScript dan zit je eigenlijk al in de globale scope. Elke variabele die gedefinieerd is buiten een functie zit direct in de globale scope:

Dus by default is je JavaScript al in de globale scope wanneer je variabele niet binnen de functie is gedefinieerd:
```Javascript
var name = 'Hammad';
```
```Javascript
var name = 'Hammad';

console.log(name); // logs 'Hammad'

function logName() {
    console.log(name); // 'name' is accessible here and everywhere else
}

logName(); // logs 'Hammad'
```

## Lokale scope

Wanneer een variable gedefinieerd is **in een functie** spreken we van de lokale scope. Elke functie heeft hierin dus een eigen lokale scope. Er zijn in een JavaScript bestanden dus meerdere lokale scopes, en overigens dus maar een globale scope. Hiermee kunnen variabelen dus dezelfde naam worden gegeven wanneer dit lokale variabelen zijn. Deze werken namelijk alleen binnen de scope van de functie waar ze in staan, en komen hiermee niet in conflict met de globale scope (en eventueel variabelen hierin met dezelfde naam). 

```Javascript
// Global Scope
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}

// Global Scope
function anotherFunction() {
    // Local Scope #3
}
// Global Scope
```

## Block statements

Waar een functie gelijk een lokale scope creëert werkt dit niet zo met block statements. Dit is dus belangrijk om op te letten:

- Block statements zoals **if statements, for and while loops and switch conditions** maken geen nieuwe scope aan. Variabelen hierin gedefinieerd staan in de scope waar ze al in stonden. 

```Javascript
if (true) {
    // this 'if' conditional block doesn't create a new scope
    var name = 'Hammad'; // name is still in the global scope
}

console.log(name); // logs 'Hammad'
```

Geraadpleegde bronnen:
Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript