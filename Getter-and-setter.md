Native DOM has notion of element attributes and properties which could behave strange in some cases. Unfortunately most of current frameworks don't fix this confusion.

### Element attributes and properties are different

Let's look at the example below:
```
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

So element _attribute_ value returns exact string which exists in your html. On the other hand element _property_ could have special behavior (like generation of full url string in the example above). And such behavior could be really surprising sometimes.

### Getter and setter to rescue

It's hard to imagine a practical situation when such distinction could be useful. Moreover a developer should be careful with what value is used in a particular case. It introduces unnecessary complexity.

So the library fixes this confusion and introduces _smart_ getter and setter.

```js
var link = DOM.find("#better-dom");

link.get("href"); // => "https://github.com/chemerisuk/better-dom"
link.set("href", "abc");
link.get("href"); // => "https://github.com/chemerisuk/better-dom/wiki/Getter-and-setter/abc"
link.get("data-attr"); // => "test"
```

### Special case for getting element's "value"
