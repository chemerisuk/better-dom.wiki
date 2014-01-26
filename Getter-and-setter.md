Vanilla DOM has the concept of attributes and properties of elements that could behave differently:

```js
...
<a href="/chemerisuk/better-dom" id="better-dom" data-test="test">better-dom</a>
...
<script>
var link = document.getElementById("better-dom");

link.href; // => "https://github.com/chemerisuk/better-dom"
link.getAttribute("href"); // => "/chemerisuk/better-dom"
link["data-test"]; // => undefined
link.getAttribute("data-test"); // => "test"

link.href = "abc";
link.href; // => "https://github.com/chemerisuk/better-dom/wiki/Getter-and-setter/abc"
link.getAttribute("href"); // => "abc"
</script>
```

An __attribute value__ is equal to the appropriate string in HTML, while the __element property__ with the same name could have some special behavior, such as generating the fully qualified URL in the listing above. These differences can be confusing.

In practice, it’s hard to imagine a practical situation in which such a distinction would be useful. Moreover, the developer should always keep in mind which value (attribute or property) is being used that introduces unnecessary complexity.

### Getter and setter to rescue
In better-dom, things are clearer. Every element has only __smart getter and setter__.

```js
var link = DOM.find("#better-dom");

link.get("href"); // => "https://github.com/chemerisuk/better-dom"
link.set("href", "abc");
link.get("href"); // => "https://github.com/chemerisuk/better-dom/wiki/Getter-and-setter/abc"
link.get("data-attr"); // => "test"
```

In the first step, it does a property lookup, and if it’s defined, then it’s used for manipulation. Otherwise, getter and setter work with the appropriate attribute of the element. For booleans (`checked`, `selected`, etc.), you can just use `true` or `false` to update the value: Changing such a property on an element would trigger the appropriate attribute (native behavior) to be updated.

### Element's "value" shortcut
Getter and setter have a special syntax for such popular operations such as setting `innerHTML` or `value`:
```js
input.set("better-dom"); // same as input.set("value", "better-dom")
input.get(); // returns "value", e.g. "better-dom"

div.set("<p>Live extensions playground</p>"); // same as div.set("innerHTML", "<p>Live extensions playground</p>")
div.get(); // returns "<p>Live extensions playground</p>"
```