In better-dom Emmet abbreviations are used to build complex html strings using a compact syntax. This goal is very different from the [emmet.io](http://emmet.io) project, that aims to improve your text editor speed. Therefore if you want to use abbreviations in your project in context of better-dom you should be aware of differences that the `DOM.template` parser has (AKA better-dom parser).

## Boolean attributes
To simplify entering DOM element attributes Emmet uses a shortcut syntax like below:

```html
div[attrName] => <div attrName=""></div>
```

During testing I noticed that empty boolean attributes like `checked`, `selected` are not handled properly in some browsers if elements are parsed using the `innerHTML` property. A boolean attribute value should always be set to work properly. 

Therefore I introduced the change below in the better-dom parser:

```js
DOM.template("div[attrName]"); // => <div attrName="attrName"></div>
```

NOTE: attribute value is not empty but the same as attribute name.

## Back ticks (`) instead of double quotes (") for attribute values
In JavaScript all string constants should be wrapped using single or double quotes symbol. This applies some limitations on symbols that can be used inside of such string. In particular you can't use the `"` symbol to wrap an attribute value inside of a double quoted string without escaping:

```js
DOM.template("a[href=\"url\"]"); // => <a href="url"></a>
```

Such escaping is annoying. To make it more pleasant in better-dom 1.7.1 the parser supports back ticks-wrapped attribute value strings:

```js
DOM.template("a[href=`url`]"); // => <a href="url"></a>
```

NOTE: back ticks strings are not supported in the emmet.io parser.

## Back ticks instead of { and } for inner HTML
The emmet.io uses `{...}` operator to specify inner HTML of an element. Despite it works well abbreviations can look confusing especially in conjunction with variables:

```html
option>{${text}} => <option>${text}</option>
```

In better-dom variables are very useful, so in 1.7.1 I decided to make the inner HTML operator clearer using back ticks instead of { and }:

```js
DOM.template("option>`${text}`"); // => <option>${text}</option>
```

NOTE: [I submitted this idea to Sergey](https://github.com/emmetio/emmet/issues/271) because ` looks more readable than { and } but note sure if it will be implemented in future.

## No implicit tag names
There is no support for implicit tag names for now in the better-dom parser.