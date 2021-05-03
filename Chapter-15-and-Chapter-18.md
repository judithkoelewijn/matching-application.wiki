### **Chapter 15: Handling events**

Some programs work with direct user input, for example mouse or keyboard actions. That kind of input isn't organized in a data structure , but piece by piece in realtime. And the programs needs to react when that happens. 

**Polling:** constantly reading the state of a key to find out it's beeing pressed or not. Eventually move it into a queue, but not quite efficient. 

A better way is for the system to actively notify our code when an event occurs. Browsers do this by allowing us to register functions as **handlers** for specific events. 

A better mechanism is for the system to actively notify our code when an event occurs. Browsers do this by allowing us to register functions as *handlers* for specific events.

```html
<p>Click this document to activate the handler.</p>
<script
  window.addEventListener("click", () => {
    console.log("You knocked?");
  });
</script>
```

**Event objects:** Event handler functions are passed an argument: the event object. This object holds additional information about the event. For example, if we want to know which mouse button was pressed, we can look at the event object’s button property. The object’s type property always holds a string identifying the event (such as "click" or "mousedown").

- **Key events**: When a key on the keyboard is pressed, your browser fires a "keydown" event. When it is released, you get a "keyup" event.
- **Pointer events:** There are currently two widely used ways to point at things on a screen: mice (including devices that act like mice, such as touchpads and trackballs) and touchscreens. These produce different kinds of events. (mouse click, mouse motion, touch, scroll and focus)