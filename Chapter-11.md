In a **synchronous** programming model things happen and occure one at a time. Calling a function performing a long-runniing action, then it only returns when the action is finished and can return the result. **asynchronous** programming models allow **multiple things to happen** at the **same time**. So when the action starts your program continues to run, and when it is finished the programm gest informed to acces the result. 

One approach to asynchornous programmiing is to make functions performing a slow action take an extra argument: a callback function. For example the setTimeout function in Node.js and browsers waits a given number of miliseconds and then calls a functioin

```Javascript
setTimeout(() ⇒ console.log("Tick"), 500;
```
Working with abstract concepts is often easier when the concepts can be represented by values. Instead of arranging for a function to be called, return an object that represents this future event. 

With a standard class Promise that is fixed. A promise is an asynchronous action that may complete at some point and produce a value. The easiest way to create a promise is by calling promise.resolve. Method to get result of a promise:
```Javascript
let fifteen = Promise.resolve(15);
fifteen.then(value => console.log(`Got ${value}`));
// → Got 15
```
Async functions: 

To retrieve a given piece of information that it doesn't have in its own storage bulb, a nest computer might consult random other nests in the network until it finds one that has it. 
```Javascript
requestType("storage", (nest, name) => storage(nest, name));

function findInStorage(nest, name) {
return storage(nest, name).then(found => {
if (found != null) return found;
else return findInRemoteStorage(nest, name);
});
}

function network(nest) {
return Array.from(nest.state.connections.keys());
}

function findInRemoteStorage(nest, name) {
let sources = network(nest).filter(n => n != [nest.name](http://nest.name/));
function next() {
if (sources.length == 0) {
return Promise.reject(new Error("Not found"));
} else {
let source = sources[Math.floor(Math.random() *
sources.length)];
sources = sources.filter(n => n != source);
return routeRequest(nest, source, "storage", name)
.then(value => value != null ? value : next(),
next);
}
}
return next();
}
```

Because connections is a Map, object.keys doesn't work. It has a keys method, but doesn't return the array. The thing the code actually does is completely linear, it always waits for the previous action to be completed. We can rewrite this code: 

```Javascript
async function findInStorage(nest, name) {
let local = await storage(nest, name);
if (local != null) return local;

let sources = network(nest).filter(n => n != [nest.name](http://nest.name/));
while (sources.length > 0) {
let source = sources[Math.floor(Math.random() *
sources.length)];
sources = sources.filter(n => n != source);
try {
let found = await routeRequest(nest, source, "storage",
name);
if (found != null) return found;
} catch (_) {}
}
throw new Error("Not found");
}
```

For non-trivial asynchronous code, this notation is usually more convenient than directly using promises. Even if you need to do something that doesn’t fit the synchronous model, such as perform multiple actions at the same time, it is easy to combine await with the direct use of promises.