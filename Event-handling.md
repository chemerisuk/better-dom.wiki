Event handling is a big part of the DOM. There are some features included into the library that help developers to avoid potential issues and keep their code more maintainable.

### Get rid of the event object
Having an event object in element listeners forces a developer who cares about testability to mock the first argument, or to create an extra function that passes only event properties used in the handler.
```js
var button = document.getElementById("foo");

button.addEventListener("click", function(e) {
  handleButtonClick(e.button);
}, false);
```
This is really annoying. What if we extracted the changing part as an argument? This would allow us to get rid of the extra function:
```js
var button = DOM.find("#foo");

button.on("click", handleButtonClick, ["button"]);
```
By default, the event handler passes the `["target", "defaultPrevented"]` (in better-dom 1.7 `["target", "currentTarget", "defaultPrevented"]`) array, so no need to add the last argument to get access to these properties:
```js
button.on("click", function(target, canceled) {
  // handle button click here
});
```

### Late binding
Late binding is a more flexible alternative to the regular event handlers that [exists in the W3C’s standard](http://www.w3.org/TR/DOM-Level-2-Events/events.html#Events-EventListener-handleEvent). It could be useful when you need frequent `on` and `off` method calls.
```js
button._handleButtonClick = function() { alert("click!"); };

button.on("click", "_handleButtonClick");
button.fire("click"); // shows "clicked" message
button._handleButtonClick = null;
button.fire("click"); // shows nothing
```

### Improved currentTarget (in better-dom 1.7)
I have a [separate article about `currentTarget` improvement](https://github.com/chemerisuk/better-dom/wiki/Improved-currentTarget). To cut in short: in event handlers with selector, __`currentTarget` always matches the event selector__.

### Correct return false interpretation
jQuery has strange behavior of event handler that returns false which is a [cause of confusion](http://fuelyourcoding.com/jquery-events-stop-misusing-return-false/) for a lot of people. Additionally to preventing a default action it [stops propagation](http://api.jquery.com/on/#event-handler) and this is not acceptable. Therefore the better-dom library has standards-based behavior and does what everybody expects.
```js
// NOTICE: returning false prevents ONLY default action
DOM.find("a").on("click", function() { return false; });
```

### Clean event triggering
better-dom has none of the shortcuts that exist in legacy APIs and that behave inconsistently across browsers, like `click()`, `focus()`, `submit()` etc. The only way to call them is to use the `fire` method, which executes the default action when no listener has returned `false`:
```js
link.fire("click"); // clicks on the link
link.on("click", function() { return false });
link.fire("click"); // triggers the handler above but doesn't do a click
```

### Callback systems are brittle
There are no callback arrays, so any event listener can't break another one (read a [nice article by Dean Edwards on the topic](http://dean.edwards.name/weblog/2009/03/callbacks-vs-events/) for additional details).
```js
DOM.ready(function() { throw Error("exception in a bad code"); });
// NOTICE: you'll always see the message in console
DOM.ready(function() { console.log("Nothing can break your code") });
```

### stopPropagation is evil
I do share [Peter Michaux’s point of view](http://michaux.ca/articles/javascript-warning-words):
> stopPropagation breaks the ability of listeners related to some other task to do their work. Any one particular handler should not have this much control.

If you need to call `stopPropagation` in an event handler in 95% situations you are doing something wrong. Solutions that utilize this function becomes to be complex, moreover they introduce compatibility problems. That's why it's _not possible to call `stopPropagation`_ in better-dom. And this is not a bug _it's a feature_.
