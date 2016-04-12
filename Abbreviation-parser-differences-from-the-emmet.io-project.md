** NOTE: information below is not relevant for better-dom version 3. DOM.emmet was moved from the library into a separate plugin https://github.com/chemerisuk/better-emmet-plugin **

In better-dom Emmet abbreviations are used to build complex html strings using a compact syntax. This goal is very different from the [emmet.io](http://emmet.io) project, that aims to improve typing speed in various text editors. Therefore if you want to use abbreviations in context of the better-dom library you should be aware of differences that the `DOM.template` parser has.

## Boolean attributes
To simplify entering of HTML element attributes Emmet uses a shortcut syntax like below:

```html
div[attrName] => <div attrName=""></div>
```

During testing I noticed that empty boolean attributes like `checked`, `selected` are not handled correctly in some browsers if elements are parsed using the `innerHTML` property. A boolean attribute value should always be set to work properly. 

Therefore I introduced the change below in the better-dom parser:

```html
DOM.template("div[attrName]"); => <div attrName="attrName"></div>
```

NOTE: attribute value is not empty but the same as attribute name.

## Back ticks (`) instead of double quotes (") for attribute values
In JavaScript all string constants should be wrapped using single or double quotes symbol. This applies some limitations on characters that the string may contain. In particular you can't use the `"` symbol to wrap an attribute value inside of a double quoted string without escaping:

```html
DOM.template("a[href=\"url\"]"); => <a href="url"></a>
```

Such escaping is annoying. To make it more pleasant in better-dom 1.7.1 the parser supports attribute values wrapped with the back ticks characters:

```html
DOM.template("a[href=`url`]"); => <a href="url"></a>
```

NOTE: back ticks-wrapped strings are not supported in the Emmet parser.

## Back ticks instead of { and } for inner HTML
The Emmet parser uses `{...}` operator to specify inner content of a HTML element. Despite it works well abbreviations may look confusing especially in conjunction with variables:

```html
option>{${text}} => <option>${text}</option>
```

In better-dom variables are very useful. To make them more readable in 1.7.1 I decided to use back ticks instead of { and }:

```html
DOM.template("option>`${text}`"); => <option>${text}</option>
```

NOTE: [I submitted this idea to Sergey](https://github.com/emmetio/emmet/issues/271) because ` looks clearer than { and } but note sure if it will be implemented in the emmet.io project.

## Improved syntax for abbreviation variables
The Emmet parser supports variables in abbreviations using `${varName}` syntax. I've found several issues with it while using in context of the better-dom library:

1. the syntax is too verbose
2. the `$` symbol is also used for [item numbering](http://docs.emmet.io/abbreviations/syntax/#item-numbering-), that makes abbreviations less readable because the dollar symbol meaning depends on context where it's used
3. `${varName}` syntax also mentioned in [ES6 template strings](http://tc39wiki.calculist.org/es6/template-strings/). The problem is that in ES6 such constructions have a very different meaning, they are like a JavaScript code block inside of a string, e.g. you can write `${a + b}`, which is totally different from Emmet.

To solve all issues above in better-dom 1.7.1 I decided to use `{varName}` syntax for variables:

```html
DOM.template("option>`{text}`", {text: "hello"}); => <option>hello</option>
```

NOTE: the `$` dollar symbol is absent in abbreviation variables.

## No implicit tag names
There is no support for implicit tag names for now in the better-dom parser.

## See also
[Microtemplating](https://github.com/chemerisuk/better-dom/wiki/Microtemplating)