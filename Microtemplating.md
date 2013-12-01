HTML strings are boring. They take a lot of space. Let's fix that with [emmet](http://emmet.io/):

```
<nav><ul><li></li></ul></nav> -> nav>ul>li
<form id="search" class="wide"></form> -> form#search.wide
<ul><li class="item1"></li><li class="item2"></li><li class="item3"></li></ul> -> ul>li.item$*3
```
Because of code size emmet expressions support is only for HTML strings for now. Take a look at the [emmet cheat sheet](http://docs.emmet.io/cheat-sheet/) for more examples.

### Where to use
* **DOM.create** could pass Emmet string to create a new element.
```js
var link = DOM.create("a.star-link>i.icon-star"), // => `a` $Element
    input = DOM.create("input#${id}[type=checkbox]", {id: "foo"}); // => <input id="foo" type="checkbox"/> $Element
```
* **DOM.template** could be used for precompilation. It accepts abbreviation (with optional variables) and returns HTML string:
```js
DOM.template("a+b"); // => "<a></a><b></b>"
DOM.template("a.${c}-link>span.${c}-span", {c: "test"}); // => "<a class="test-link"><span class="test-span"></span></a>"
```
* Any manipulation method could accept emmet strings as well
```js
link.after("b.after");
link.before("b#before-1", "b#before-2");
link.append("i[data-append=true]");
link.prepend("em>span.prepend");
```

### Do not be crazy with microtemplates!
Several recommendations from the [emmet docs](http://docs.emmet.io/):

> Abbreviations are not a template language, they don’t have to be “readable”, they have to be “quickly expandable and removable”.

> You don’t really need to write complex abbreviations. Stop thinking that “typing” is the slowest process in web-development. You’ll quickly find out that constructing a single complex abbreviation is much slower and error-prone than constructing and typing a few short ones.