There is a different technology with the similar goal of writing web pages declaratively called “[Web Components](http://www.w3.org/TR/components-intro/)”. Work on the spec started several years ago, and it has interesting stuff apart from custom elements.

My thoughts on the spec:
* in web components every widget has to have an it’s own tag name, that could be cause of confusion (just imagine a situation when there are several completely different implementations for a <tabs> tag for instance)
* if you want to extend existing elements you have to introduce a new tag, so it's not possible to make things like polyfills
* [shadow DOM](http://www.w3.org/TR/components-intro/#shadow-dom-section) could have problems with SEO, but [the community is debating about adding an option to disable it on demand](https://github.com/Polymer/polymer/issues/222)
* native support is limited to Chrome and [polyfill supports IE10+](http://www.polymer-project.org/compatibility.html), so the technology works only for quite modern browser stack
* it’s still quite complex at present (new css selectors, new javascript apis etc.)

On the other hand web components are actually a subset of live extensions, because the last ones are more flexible. Potentially other technologies like scoped styles or shadow DOM could be used with live extensions in future as well, when they’ll have better browser support.