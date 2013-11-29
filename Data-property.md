Data property is used to associate an extra data with a DOM element. Data key must be a string, and value could be any kind of object.

```js
el.data("key1", "value1");
el.data("key2", {a: "b"});
el.data("key3", 123);

el.data("key1"); // => "value1"
el.data("key2"); // => {a: "b"}
el.data("key3"); // => 123
```

If an element has HTML5 data-* attribute, it will be grabbed automatically. Special object notation syntax is supported as well.

```html
<div id="group" data-db-id="111">...</div>
<div id="el" data-obj='{"a":"b","c":1,"d":null}'>...</div>
...
<script>
DOM.find("#group").data("db-id"); // => "111"
DOM.find("#el").data("obj"); // => {a:"b", c:1, d:null}
</script>
```