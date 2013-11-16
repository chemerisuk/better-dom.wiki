### HTML strings are boring
They take a lot of space. Let's fix that with [emmet](http://emmet.io/):

```
<nav><ul><li></li></ul></nav> -> nav>ul>li
<form id="search" class="wide"></form> -> form#search.wide
<ul><li class="item1"></li><li class="item2"></li><li class="item3"></li></ul> -> ul>li.item$*3
```
Because of code size emmet expressions support is only for HTML strings for now. Take a look at the [emmet cheat sheet](http://docs.emmet.io/cheat-sheet/) for more examples.

### Where to use
* `DOM.create` could pass Emmet string to create a new element.
```
var link = DOM.create("a.star-link>i.icon-star"); // => `a` $Element
```
* Any manipulation method could accept them as well
```
link.after("b.after");
link.before("b#before-1", "b#before-2");
link.append("i[data-append=true]");
link.prepend("em>span.prepend");
```
* `DOM.template` could be used for precompilation. It has optional `vars` argument which is key/value of variables used in the template string.
```
DOM.template("a+b"); // => "<a></a><b></b>"
DOM.template("a.${c}-link>span.${c}-span", {c: "test"}); // => "<a class="test-link"><span class="test-span"></span></a>"
```

### Do not be crazy with templates!
Several recommendations from the [emmet docs](http://docs.emmet.io/):

> Abbreviations are not a template language, they don’t have to be “readable”, they have to be “quickly expandable and removable”.

> You don’t really need to write complex abbreviations. Stop thinking that “typing” is the slowest process in web-development. You’ll quickly find out that constructing a single complex abbreviation is much slower and error-prone than constructing and typing a few short ones.