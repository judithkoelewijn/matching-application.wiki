
Een closure is de combinatie van een functie samen gebundeld (ook wel enclosed) met referentie naar de omliggende status. Het geeft je toegang naar een andere functie scope in een functie. Elke keer wanneer er in JavaScript een functie wordt gemaakt, wordt er een closure gemaakt. 

``` JavaScript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
De code lijkt in eerste instantie niet te kunnen werken, in sommige codetalen werken de lokale variabelen alleen in de functie en verder niet. Het lijkt logisch dat wanneer `makeFunc()` klaar is, dit niet meer aan te roepen of te bereiken is. Maar in JavaScript is dit niet het geval, en kan dit wel. 

De reden hiervoor is dat functies in JavaScript closures hebben. Een closure is een combinatie van een functie en de lexical scope waarin de functie was gedeclareerd. Lexical scope: Een variabele gedefinieerd buiten een functie kan aangeroepen worden in een andere functie. Een closure is dus de combinatie van een functie en de lexical scope, en in het voorbeeld `myFunc`  refereert naar de tinstance van de functie `displayName` wat wordt gemaakt wanneer `makeFun` draait. 

De instantie `displayName` refereert naar de lexical environment, waarin de variable naam staat. Daarom, wanneer `myFunc` aangeroepen wordt blijft de variable beschikbaar om te gebruiken en aan te roepen. 


