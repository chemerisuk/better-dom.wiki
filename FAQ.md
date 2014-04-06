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
Sure, and you don't need something like `$` function:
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
By default the argument is `["target", "defaultPrevented"]` (in better-dom 1.7 - `["target", "currentTarget", "defaultPrevented"]`), so no need to add the last argument to get access to these properties:
```js
button.on("click", function(target, canceled) {
  // handle button click here
});
```

#### CSS is not the right place to manage language
The i18n solution doesn’t aim to solve the multilanguage problem for a whole web page. It should be used in small independent widgets or components. For example, common validity messages for a form validation polyfill, date picker labels etc.


#### Is there a way to find a “DOM” element using a a native element?
Sure, `DOM.create` supports passing a native `Element` objects:

```js
var foo = DOM.create(document.getElementById("foo"));
// jQuery example
var foo = DOM.create($("#foo")[0]); 
```js