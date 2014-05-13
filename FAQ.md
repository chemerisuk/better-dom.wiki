#### How to access a native DOM element?
You can use `legacy` method on elements and collections:
```js
var foo = DOM.find("#foo");

foo.legacy(function(node) {
  // use Hammer library to bind a swipe listener
  Hammer(node).on("swipe", function(e) {
    // handle swipe gesture here
  }); 
});
```

#### Can I use utility functions from Underscore or Lo-dash?
Sure, and you don't need to wrap iterated elements into something like `$` function:
```js
_.find(links, function(el) { return el.get("title") === "stop" });
```

#### How to access event object in event listeners?
The event object is not accessible directly, but you can read it's properties by specifying an extra array argument in event handlers:
```js
function handleKeyDown(which, shiftKey) {
  // use which to determine key code, and shiftKey to check if the shift key was pressed
};
 
input.on("keydown", handleKeyDown, ["which", "shiftKey"]);
```
By default the argument is `["target", "currentTarget", "defaultPrevented"]`, so no need to add the last argument to get access to these properties:
```js
button.on("click", function(target, currentTarget, canceled) {
  // handle button click here
});
```

#### Is there a way to find a “DOM” element using a native element?
Sure, `DOM.create` supports passing a native `Element` objects:

```js
var foo = DOM.create(document.getElementById("foo"));
// a jQuery bridge example
var foo = DOM.create($("#foo")[0]); 
```