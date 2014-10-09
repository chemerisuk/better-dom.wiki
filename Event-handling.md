In better-dom event listeners are different. There is __no event object__ passed as the first argument.  Also events a __low level__. In other words the library just uses native methods behind the scenes. It helps your code to be compatable with any other library or a framework.

## Registering event listeners
Use `$Element#on` or `$Element#once` to attach a listener for a particular DOM event. The second method removes the listener after the first event.

```js
list.on("click", function() {
  // handle event for any element inside
});
```

If you need to listen to event on a particular element add optional selector to filter bubbled inner events:

```js
lint.on("click", "li", function() {
  // handle event for `li` elements
});
```

## Event handler arguments
Since better-dom doesn't provide direct access to the event object, `$Element#on` or `$Element#once` accept extra argument `args` that you can use to grab the attributes. Some of them have extra hooks or bug fixes:

```js
lint.on("mousedown", ["target", "button"], function(target, button) {
  // NOTE: target is a DOM object!
  target.addClass("selected");
  // the value of button variable is correct in IE8
  console.log(button); // => 0 or 1 or 2
});
```

For custom events you can send extra data using `$Element#fire`:

```js
DOM.fire("custom:event", 123, "hey");
```

Later in your code those arguments can be accessed via numeric values in the `args` array (**starting from 1!**):

```js
DOM.on("custom:event", [1, 2], function(a, b) {
    console.log(a); // => 123
    console.log(b); // => "hey"
});
```

Additionally to string or numeric values you can put any kind of object into the `args` array. They will be just passed through into the handler function.

```js
var myObject = {a: "b"};

DOM.on("click", [myObject], function(obj) {
    console.log(obj); // => {a: "b"}
});
```

## Correct return false interpretation
jQuery has weird behavior of event handler that returns `false` which is a [cause of confusion](http://fuelyourcoding.com/jquery-events-stop-misusing-return-false/) for a lot of people. Additionally to preventing a default action it [stops propagation](http://api.jquery.com/on/#event-handler) and this is not acceptable. Therefore the better-dom library has standards-based behavior and does what everybody expects.
```js
// NOTICE: returning false prevents ONLY default action
DOM.find("a").on("click", function() { return false; });
```

## stopPropagation is evil
I do share [Peter Michaux’s point of view](http://michaux.ca/articles/javascript-warning-words):
> stopPropagation breaks the ability of listeners related to some other task to do their work. Any one particular handler should not have this much control.

If you need to call `stopPropagation` in an event handler in 95% situations you are doing something wrong. Solutions that utilize this function becomes to be complex, moreover they introduce compatibility problems. That's why it's _not possible to call `stopPropagation`_ in better-dom. And this is not a bug _it's a feature_.

## See also
[Improved currentTarget](https://github.com/chemerisuk/better-dom/wiki/Improved-currentTarget)