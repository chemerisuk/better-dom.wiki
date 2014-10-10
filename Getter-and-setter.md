Unlike many others in better-dom there is no concepts like element _attributes_ and element _properties_. Just to remind why legacy DOM is total mess assuming we have element like below on the page:

```html
<a href="/chemerisuk/better-dom" id="foo" data-attr="test">better-dom</a>
```

Now let's check what every entity returns:

```js
var nativeFoo = document.getElementById("foo");

nativeFoo.href; // => "https://github.com/chemerisuk/better-dom"
nativeFoo.getAttribute("href"); // => "/chemerisuk/better-dom"
nativeFoo["data-attr"]; // => undefined
nativeFoo.getAttribute("data-test"); // => "test"
```

As we see from the example:

1. method `getAttribute` always returns exact string that an element has in markup
2. Property with the same name on the other hand can exist or not
3. If a property exist, it may have a special behavior, therefore result value can differ from what we have in markup

Similar logic applies to `setAttribute`. A bit complicated, isn't it?

## Getter and setter to rescue
In better-dom, things are clearer. Every element has only two accessor methods: `$Element#get` and `$Element#set`.

```js
var foo = DOM.find("#foo");

foo.get("href"); // => "https://github.com/chemerisuk/better-dom"
foo.get("data-attr"); // => "test"
```

Algorithm is simple: if an element has a _property_ with an appropriate name, it's returned as a result. Otherwise an _attribute_ value is returned.

## Private properties
Native DOM doesn't have a concept private data storage associated with a particular element. Well, it has `dataset` in HTML5, but that property introduces unnecessary in 90% of cases side effects, therefor it's slow.

In JavaScript we usually use `_` (underscore) symbol to mark private data. Why can't we use the same syntax for `$Element` too:

```js
foo.set("_bar", "hello");
foo.get("_bar"); // => "hello"
foo.get("_unknown"); // => undefined
```

If there is no such private property the library tries to find appropriate `data-*` attribute. Parsing of JSON attributes supported as well. For instance, if we have attributes like below:

```
data-simple="value"
data-obj-attr=`{"a": "b"}`
```

Those value can be read using calls like below:

```js
foo.get("_simple");  // => "value"
foo.get("_objAttr"); // => {a: "b"}
```

Note: for private properties __you have to use camel cased syntax__ that will be converted into dash-separated.

## Element 'value' shortcut
Getter and setter have a special syntax for such popular operations such as setting `innerHTML` or `value`:
```js
input.set("better-dom"); 
// same as input.set("value", "better-dom")
input.get(); // returns "value", e.g. "better-dom"

div.set("<p>Live extensions playground</p>");
// same as div.set("innerHTML", "<p>Live extensions playground</p>")
div.get(); // => "<p>Live extensions playground</p>"
```