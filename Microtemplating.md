Html strings are annoyingly verbose. Let's fix that with [Emmet](http://emmet.io/). Compare the HTML string:

```js
body.append("<ul><li class='list-item'></li><li class='list-item'></li><li class='list-item'></li></ul>");
```

to the equivalent micro template

```js
body.append("ul>li.list-item*3");
```
Because of code size emmet expressions support is only for HTML strings for now. Take a look at the [Emmet cheat sheet](http://docs.emmet.io/cheat-sheet/) for more examples, but be aware about the [differences](https://github.com/chemerisuk/better-dom/wiki/Abbreviation-parser-differences-from-the-emmet.io-project).

### Where to use
* **DOM.create** could pass Emmet string to create a new element(s).
```js
DOM.create("a.star-link>i.icon-star"), // => $Element wrapper for `<a>`
DOM.create("li*5"); // => $Elements wrapper for 5 `<li>` elements 
```
* **DOM.template** could be used for precompilation. It just converts Emmet abbreviation returns HTML string:
```js
DOM.template("a+b"); // => "<a></a><b></b>"
DOM.template("select>option[value=$]*2"); 
// => "<select><option value="1"></option><option value="2"></option></select>"
```
* Any manipulation method could accept emmet strings as well
```js
link.after("b.after");
link.before("b#before-1", "b#before-2");
link.append("i[data-append=true]");
link.prepend("em>span.prepend");
```
* **DOM.mock** accepts the same arguments as **DOM.create** and can be used to [test a live extension](https://github.com/chemerisuk/better-dom/wiki/Live-extensions#wiki-writing-tests-with-dommock):

```js
DOM.mock("button.my-button"); // => mocked button
```

### Abbreviation variables
It's a typical case when you need to create a parametrised element(s) in memory. **DOM.create**, **DOM.template** and **DOM.mock** support optional second argument `varMap` that allows you to specify abbreviation variables. 

```js
DOM.create("input[name={name} value={val}]", {name: "myname", val: "myval"});
// => input[name="myname" value="myval"] with $Element wrapper

DOM.template("a[href={url}]>`{text}`", {url: "test", text: "hello"});
// => "<a href="test">hello</a>"
```

Additionally to regular objects you can use array to make your code more compact:

```js
DOM.create("input[name={0} value={1}]", ["myname", "myval"]);
// => input[name="myname" value="myval"] with $Element wrapper

DOM.template("a[href={0}]>`{1}`", ["test", "hello"]);
// => "<a href="test">hello</a>"
```

These variables internally used as macroses, so additionally to values you can parametrize *any part* of your abbreviation:

```js
var options = "";

if (category === "red") {
  options = "option>`#F00`^option>`#A00`^option>`#500`";
} else if (category === "green") {
  options = "option>`#0F0`^option>`#0A0`^option>`#050`";
}
...

DOM.create("option[name=color]>{0}", [options]);
// => $Element wrapper for `<select>` that has different options depending on `category`
```

### Do not be crazy with microtemplates!
Several recommendations from the [emmet docs](http://docs.emmet.io/):

> Abbreviations are not a template language, they don’t have to be “readable”, they have to be “quickly expandable and removable”.

> You don’t really need to write complex abbreviations. Stop thinking that “typing” is the slowest process in web-development. You’ll quickly find out that constructing a single complex abbreviation is much slower and error-prone than constructing and typing a few short ones.

### See also
[Abbreviation parser differences from the emmet.io project](https://github.com/chemerisuk/better-dom/wiki/Abbreviation-parser-differences-from-the-emmet.io-project)