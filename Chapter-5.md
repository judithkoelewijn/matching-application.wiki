## Chapter 5: 

Two examples of code:

```JavaScript
let total = 0, count = 1;
while (count <= 10) {
total += count;
count += 1;
}
console.log(total);```

or:

```JavaScript
console.log(sum(range(1, 10)));
```

In this example the second one is most likely to be correct. This is because the solution is expressed in a vocabulary that corresponds the problem being solved. 

Think of it as a recipe: you can have a long recipe with much text but its probably more useful if it are just bullet points and short sentences. This works the same with code. 

### **Abstraction**

These kinds of vocabularies are usally called **abstractions**. They hide details and give us the ability to talk about problems at a higher level. 

### **Higher order functions**

Functions that operate on other functions, either by taking them as arguments or by returning them, are called **higher-order functions.** They allow us to abstract over actions, not just values. We can have functions that create new functions:

```JavaScript
function greaterThan(n) {
return m => m > n;
}
let greaterThan10 = greaterThan(10);
console.log(greaterThan10(11));
// → true
```

### **Array**

Arrays provide a number of useful **higher-order methods**. You can use **forEach** to loop over the elements inside your array. And with the **filter** method it returns a new array containing only the elements that passed the filter or function. 

```JavaScript
function filter(array, test) {
let passed = [];
for (let element of array) {
if (test(element)) {
passed.push(element);
}
}
return passed;
}
```
or:
```JavaScript
console.log(filter(SCRIPTS, script => script.living));
// → [{name: "Adlam", …}, …]
```

With **reduce** you can combine all the elements in an array into a **single value**. With the **some** method you can test whether any element matches a given predicate function.

Geraadpleegde bronnen:
Higher-Order Functions :: Eloquent JavaScript. (2011). Marijn Haverbeke. https://eloquentjavascript.net/05_higher_order.html