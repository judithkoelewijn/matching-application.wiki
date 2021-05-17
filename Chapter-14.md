## Chapter 14: The document object model

You can imagine an HTML document as a nested set of boxes. Tags enclose other tags which in turn contain other tags. The representation of the HTML structure and which boxes and text it contains is the Document Object Model (DOM)

Each node may refer to other nodes, children, which may have their own children. We call a data structure a tree with a well defined root (the DOM). The DOM tries to be a language-neutral initerface to be used in other systems as well.

Every node has a parentNode and a parent node has a childNodes property for the array-like object. With firstChild and lastChild properties you can point to the first and last child elements.

You can navigate with parents, children and siblings. But if we want to find a specific node we can reach it by 
``` Javascript

document.body.getElementsByTagName (every node has a tagname). 
```

Or we can use 
``` Javascript
document.getElementByID('idname').
```
Almost everything about the DOM can be changed. For example with replaceChild to replace a child node with another one.

We can change the styling of an attribute with ``style="color:green"``>Green link With Cascading Style Sheets (CSS) we can style our HTML.

``Math.sin`` and ``Math.cos`` are useful for finding points that lie on a circle around point (0.0) with a radius of one.

The way a document is displayed can be influenced by styling. Attaching styles to nodes directly can change the style of a node element. You can create manu different style options to give the styling you want it to have. With JavaScript you can manipulate an node element's style directly with the style property, you don't have to use CSS in this example.