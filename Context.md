Veel developers halen scope en context door elkaar alsof ze gelijk refereren en hetzelfde werken. Dit is niet het geval. **Scope** gaat om de global en local scope. **Context** wordt gebruikt om te refereren naar de waarde hiervan in delen van je code. Kort samengevat: Scope refereert naar zichtbaarheid en plaats van variabelen, context refereert naar de waarde van dit in dezelfde scope. 

**Execution context** is het management van wat er op dat moment runt. Er moet een volgorde zijn van wanneer wat gerund wordt, en daar zorgt Execution context voor. De regels voor wat er eerst runt, wordt bepaald door de order van de lexical scope.

```JavaScript
// logs: Window {speechSynthesis: SpeechSynthesis, caches: CacheStorage, localStorage: Storage…}
console.log(this);

function logFunction() {
    console.log(this);
}
// logs: Window {speechSynthesis: SpeechSynthesis, caches: CacheStorage, localStorage: Storage…}
// because logFunction() is not a property of an object
logFunction(); 
```

## Execution context

Bij Execution Context refereren we naar de scope en niet naar de context. Omdat JavaScript single-threaded is kan het maar 1 taak uitvoeren tegelijk. De andere taken en requests komen in de 'wachtrij' = Execution Context. Wanneer de Javascript wordt gedraaid is de context scope bij default globaal. 


## Explicit binding

Er zijn methodes die het gedrag van this kunnen aanpassen.

**Call:** Je wilt een functie aanroepen en een specifiek object meegeven aan this

```JavaScript
var sayName = () ={
	console.log('My name is ' + this.name);
});

var stacey = {
name: 'Stacey',
age: 34
};
```

Het object (in dit geval Stacey) willen we de sayName laten aanroepen. Dan kunnen we Stacey als argument gaan meegeven en vervolgens hierdoor de method weer aanroepen:

```JavaScript
sayName.call(stacey)
// returns 'My name is Stacey'
```

**Apply:** Het kunnen doorgeven van array met arguments. 

```JavaScript
var sayName = function (lang1, lang2, lang3) {
	console.log('I know ' + lang1 + ','+ lang2 + ' and '+ lang3'.');
};

var languages = ['Javascript', 'Ruby', 'Python']

sayName.apply(languages)
```

De function pakt de array als een argument en geeft vervolgens het volgende terug: I know Javascript, Ruby and Python' teruggeeft. Zoals de code snippet duidelijk maakt. 


**Bind:** Het teruggeven van een nieuwe functie die je vervolgens later weer kan aanroepen.

```JavaScript
function myFunc(){
	this;
{
var object = {name:'My Obj'};
var bound = myFunc.bind(object);
bound();
```

In dit voorbeeld wordt het object naar myFunc gebonden, en hierdoor zal this gelijk worden aan het meegegeven argument.


Geraadpleegde bronnen:
- Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75
- Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript