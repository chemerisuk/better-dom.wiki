Multilanguage support is often required for a live extension.

You can use parametrized strings via `${param}` variables:

    span.i18n("Hello ${user}!", {user: "Maksim"});

`DOM.importStrings` allows to add a localized strings which may be displayed depending of a page language.

    DOM.importStrings("ru",  "Hello!", "Привет!");

To change a string language manually use setter with `lang` parameter.

    span.set("lang", "ru");
    // now the span displays "Привет!"
    DOM.find("html").set("lang", "ru");
    // the line changes language globally

### Behind the scenes
All strings are actually stored in css and `:before` pseudoelement is used to display them. So the code above actually create several css rules below:

    [data-i18n]:before {content: attr(data-i18n)}
    [data-i18n="Hello!"]:lang(ru):before {content: "Привет!"}
    [data-i18n="Hello ${user}!"]:before {content: "Hello " attr(data-user) "!"}
