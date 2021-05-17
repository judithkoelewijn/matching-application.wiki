Hoisting is een JavaScript mechanisme waar variabelen en functie declaraties worden verplaatst naar de bovenkant/het begin van de scope voor de code gerunt wordt. Oftewel, het maakt niet uit waar de functiies en variabelen gedeclareerd worden, ze worden naar het begin van hun scope verplaatst of deze nou globaal of locaal is. 

Een variabele kan worden gebruikt voordat het is gedeclareerd. In dit voorbeeld geeft voorbeeld1 hetzelfde resultaat als voorbeeld2:

voorbeeld1
``` Javascript
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element

elem.innerHTML = x;                     // Display x in the element

var x; // Declare x 
```

voorbeeld2:
``` Javascript
var x; // Declare x

x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element

elem.innerHTML = x;                     // Display x in the element
```
Om errors en bugs te voorkomen is het verstandiger als best practise om altijd aan het begin van je document je variabelen te declareren. Omdat JavaScript de code zo ook leest en implementeerd weet je zeker dat je goed werkt op deze manier. 

JavaScript hoist alleen declaraties en geen initialisaties. Dus wanneer een variabele gedeclareerd is en geinitaliaseerd na het gebruik ervan dan wordt de waarde undefined. 

``` JavaScript
console.log(num); // Returns undefined, as only declaration was hoisted, no initialization has happened at this stage
var num; // Declaration
num = 6; // Initialization
```

Initalisaties met let en const worden ook niet gehoist: zoals je in dit voorbeeld ziet

``` JavaScript
// Example with let:
a = 1; // initialization.
let a; // Throws ReferenceError: Cannot access 'a' before initialization

// Example with const:
a = 1; // initialization.
const a; // Throws SyntaxError: Missing initializer in const declaration
```

Het is dus belangrijk om het een gewoonte te maken om variabelen te declareren en initialiseren voor gebruik in JavaScript.


JavaScript Hoisting. (z.d.). W3Schools. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 28 april). MDN. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting?retiredLocale=nl