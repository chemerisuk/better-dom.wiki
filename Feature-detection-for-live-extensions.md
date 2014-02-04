There are some cases when filtering by a CSS selector is not flexible enough. For instance you want to declare a Live Extension but only for browsers that support (or not support) a particular feature. Simple if check doesn’t work well here: you may need to run tests in a headless browser like PhantomJS that might support the feature natively. Starting with better-dom 1.7 `DOM.extend` supports the optional argument `condition`.

Assume we need to create a polyfill for the `placeholder` attribute. It doesn’t make sense to implement it for browsers that have built-in support. Below is how the feature detection could be:

```js
var supportsPlaceholder = typeof DOM.create("input").get("placeholder") === "string";
```

By using just a simple If statement like below:

```js
if (!supportsPlaceholder) {
  DOM.extend("[placeholder]", {
    // implement placeholder support
  };
}
```

we won’t have an ability to test the widget, because PhantomJS for instance supports the `placeholder` attribute and the Live Extension will never be declared. To solve the problem you can use an extra `condition` argument in `DOM.extend`, that might be boolean or a function:

```js
DOM.extend("[placeholder]", !supportsPlaceholder, {
  constructor: function() { … },
  onFocus: function() { … },
  onBlur: function() { … }
});
```

`DOM.mock` ignores the `condition` argument, so you can access all methods of the `[placeholder]` extension even if current browser passes the check:

```js
var input = DOM.mock("input[placeholder=test]");

typeof input.onFocus; // => "function"
```