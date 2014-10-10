Unlike many others in better-dom there is no concepts like element _attributes_ and element _properties_. Just to remind why vanilla DOM is total mess assuming we have element like below on the page:

```html
<a href="/chemerisuk/better-dom" id="foo" data-attr="test">better-dom</a>
```

Now let's check what every entity returns:

```js
var vanillaFoo = document.getElementById("foo");

vanillaFoo.href; // => "https://github.com/chemerisuk/better-dom"
vanillaFoo.getAttribute("href"); // => "/chemerisuk/better-dom"
vanillaFoo["data-attr"]; // => undefined
vanillaFoo.getAttribute("data-test"); // => "test"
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
Vanilla DOM has a concept of _empty elements_. Those elements have an important difference from regular: they can't have child nodes. Check an example below:

```js
var vanillaDiv = document.createElement("div");

vanillaDiv.innerHTML = "<b>hello</b>";
vanillaDiv.innerHTML; // => "<b>hello</b>"
vanillaDiv.value = "<b>hello</b>";
vanillaDiv.value; // => undefined
```

Now try the same with `<input>`:

```js
var vanillaInput = document.createElement("input");

vanillaInput.innerHTML = "<b>hello</b>";
vanillaInput.innerHTML; // => ""
vanillaInput.value = "<b>hello</b>";
vanillaInput.value; // => "<b>hello</b>"
```

In better-dom this problem is solved using a 'value' shortcut:

```js
var div = DOM.create("div");

div.set("<b>hello</b>");
div.get();            // => "<b>hello</b>"
div.get("innerHTML"); // => "<b>hello</b>"
div.get("value");     // => undefined

var input = DOM.create("input");

input.("<b>hello</b>");
input.get();            // => "<b>hello</b>"
input.get("value");     // => "<b>hello</b>"
input.get("innerHTML"); // => ""
```

In other words you can use `$Element#get()` and `$Element.set(String)` to make accessing to inner content to be consistent.