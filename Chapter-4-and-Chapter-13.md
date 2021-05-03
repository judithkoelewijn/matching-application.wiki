### **Chapter 4: objects and arrays**

This chapter introduces **basic data structures**. Example of quirrel: transforming into a small furry rodent. Squirrel would prefer to get rid of this condition. The occurrences might be **triggered** by something: there might be **correlation** between a activity and the tranformation. 

The best way to represent the daily log entries is to group these together in a **single value** and put those into an **array of log entries**. Braces can have two meanings in JavaScript: at the start they start a **block of statement**. In any other position, they **describe an object**. 

Properties are accessed using **value.prop** or **value["prop"]**

With **object.keys** you kan find out what properties an object has. With **object.assign** you can copy all properties from one object into another. 

**Correlation**: a measyre of dependence between statistical variables. Correlation is expressed as a value from **-1 to 1**. Zero correlation means the variables are not related. Correlation of **one** indicates **perfectly related**. **Negative one** also means perfectly related becauser they are **opposites**. 

To compute the **measure of correlation** between two **Boolean : phi coefficient (ϕ).** This formula has an output between -1 and 1 to perfectly describe correlation. 

$ϕ =n11n00 − n10n01√ n1•n0•n•1n•0$ Where notation ***n*01** indicates where first variable is **false** (0) boolean and second variable is **true** (1) boolean. In this case the correlation = 0.069 = tiny. 

We can translate the formulia into JavaScript. With **math.sqrt** we can measure square root function (wortel). 

Rewrite JavaScript array loops: 

for (let i = 0; i < JOURNAL.length; i++) {
let entry = JOURNAL[i];
// Do something with entry
}

(2nd shorter version)

for (let entry of JOURNAL) {
console.log(`${entry.events.length} events.`);
}

With a for loop we use the word **of** after the definiition, and it will loop over the elements. This also works for strings and other data structures. 

**Serialize the data**: converted into a flat description : JSON (JavaScript Object Notation) 

### **Chapter 13: JavaScript and the browser**

Chapter about **web browser**. Without web browsers, there would be no JavaScript. Web technology has been decentralized since the beginning, various browser vendors have added new functioanility in ad hoc and finally set down as in standards. 

This has two sides: it is empowering to not have a central party with all the control, but it also has a lack of consistency as result. In the 1980s the Internet developed, a computer can use this network to shoot bits at another computer. 

A **network protocol:** style of communication over the network. *Hypertext Transfer Protocol (HTTP)* is for retrieving named resources as web pages and pictures. Most **protocols** are build on top of other protocols. The **transmission control protocol (TCP)** addresses the problem. All internet devices speak it. To be able to listen to different kinds of communicatiion each listener has a number **(a port)**. If the target machiine can be reached the connection was greated successfully. The listening computer is the **server** and the connecting computer the **client**. 

The **World wide web** is a set of protocols to visit web pages in a browser. All you need to do is connect a machine to the internet and have it listen to port 80 with **HTTP** protocol. Each document is named by **uniform resource locator (url)**. 

Machines connected to the internet get an **ip address,** to send messages to that machine. But its hard to remember so you can register a **domain name** for a specific address. 

HTML is a document with text and tags. Tags come in several forms, element such as the body or a paragraph each have their own tags. With <script> you can insert your JavaScript. HTML attribues can also contain JavaScript, for example button **onclick**. 

**Sandboxing:** isolating a programming environment, allowing the programs enough room to be usefyl, yet at the same time restricting them from anything dagerous. 

### Chapter 14: The document object model

You can imagine an HTML document as a **nested set of boxes.** Tags enclose other tags which in turn contain other tags. The **representation** of the HTML structure and which boxes and text it contains is the **Document Object Model (DOM)**

Each node may refer to other nodes, children, which may have their own children. We call a data structure a **tree** with a well defined **root** (the **DOM**). The DOM tries to be a **language-neutral** initerface to be used in other systems as well. 

Every node has a **parentNode** and a parent node has a **childNodes** property for the array-like object. With **firstChild** and **lastChild** properties you can point to the first and last child elements. 

You can navigate with parents, children and siblings. But if we want to find a specific node we can reach it by **document.body.getElementsByTagName (**every node has a tagname). Or we can use **document.getElementByID('idname')**. Almost everything about the DOM can be changed. For example with **replaceChild** to replace a child node with another one. 

We can change the styling of an attribute with **style="color:green">Green link</a>** With **Cascading Style Sheets (CSS)** we can style our **HTML**. 

**Math.sin** and **Math.cos** are useful for finding points that lie on a circle around point (0.0) with a radius of one. 

The way a document is displayed can be influenced by styling. Attaching styles to nodes directly can change the style of a node element. You can create manu different style options to give the styling you want it to have. With JavaScript you can manipulate an node element's style directly with the **style** property, you don't have to use CSS in this example.