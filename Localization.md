Developing a UI widget often requires localization. There are 2 methods in better-dom that help to achieve the goal: **DOM.importStrings** and **$Element.i18n**.

### Typical workflow
**DOM.importStrings** is used to register localized strings for a specific language. So the line below is used to make `"Hello World!"` strings to be `"Привет мир!"` on russian-speaking web pages:
```js
DOM.importStrings("ru",  "Hello World!", "Привет мир!");
```

Whenever an element has a text string that varies depending on user language - use **i18n** with english form of the string. English strings have role of resource keys, so could be used to find a localized representation: 

```js
label.i18n("Hello World!"); // displays "Hello World!"
label.set("lang", "ru"); // now the element displays "Привет мир!"
```

### Variables support
You could use parametrized strings via `{param}` variables and retrieve current string when no arguments are specified:

```js
label.i18n("Hello {user}!", {user: "Maksim"});
label.i18n(); // getter, returns "Hello {user}!"
```

For a more compact syntax you can use arrays:

```js
label.i18n("Hello {0}!", ["Maksim"]);
label.i18n(); // getter, returns "Hello {0}!"
```

### Behind the scenes
All strings are actually stored in css and `:before` pseudoelement is used to display them. So the code above actually create several css rules below:

```css
[data-i18n]:before {content: attr(data-i18n)}
[data-i18n="Hello World!"]:lang(ru):before {content: "Привет мир!"}
[data-i18n="Hello {user}!"]:before {content: "Hello " attr(data-user) "!"}
```