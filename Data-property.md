Data property is used to associate an extra data with a DOM element. Data key must be a string, and value could be any kind of object.

```js
el.data("key1", "value1");
el.data("key2", {a: "b"});
el.data("key3", 123);

el.data("key1"); // => "value1"
el.data("key2"); // => {a: "b"}
el.data("key3"); // => 123
```

If an element has HTML5 data-* attribute, it will be grabbed automatically.

```html
<div id="group" data-db-id="111">...</div>
...
<script>
DOM.find("#group").data("db-id"); // => "111"
</script>
```
Such attributes support special object notation syntax:
```html
<div id="group" data-obj="a=23;b=abc">...</div>
...
<script>
DOM.find("#group").data("obj"); // => {a: "23", b: "abc"}
</script>
```
