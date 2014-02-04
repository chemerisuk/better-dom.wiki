jQuery knows a concept called “live events”. Using the idea of event delegation they enabled developers to handle existing and future elements. But there are a lot of cases when more flexibility is required. For example, delegated events fall short when the DOM needs to be mutated in order to initialize a widget. Therefore I'd like to introduce Live Extensions.

There are only two methods to deal with: `DOM.extend` and `DOM.mock`.

## DOM.extend
`DOM.extend` declares a Live Extension. It accepts CSS selector as the first argument which defines what elements you want to capture. General advice: try to make the selector simpler. Ideally you should only use a tag name, class or attribute with or without a value or their combinations with each other. These selectors can be tested quicker without calling an expensive `matchesSelector` method.

The second argument is a Live Extension definition. All properties of the object will be mixed with an element wrapper interface except `constructor` and event handlers.

Let’s look at a simple example. Assuming we have an element like below on a web page:

```html
<div class="signin-form modal-dlg">...</div>
```

The task is to show it as a modal dialog which should work for any existing and future content. This is how the Live Extension could look like:

```js
DOM.extend(".modal-dlg", {
  constructor: function() {
    var backdrop = DOM.create("div.modal-dlg-backdrop");
    // using bind to store reference to backdrop internally
    this.showModal = this.showModal.bind(this, backdrop);
    // we will define event handlers later
  },
  showModal: function(backdrop) {
    this.show();
    backdrop.show();
  }
});
```

Now you can access the public method `showModal` in any (present or future) element that has the `modal-dog` class (in our case this is the `signin-form` div):

```js
var signinForm = DOM.find(".signin-form");

DOM.find(".signin-btn").on("click", function() {
  // the signin button doesn’t have the modal-dlg class
  // so it’s interface doesn’t contain the showModal method
  console.log(this.showModal); // => undefined
  signinForm.showModal(); // => shows the signin dialog
});
```

## The constructor property
Constructor is usually the place where you attach event handlers and perform DOM mutations where necessary. When the function is finished all methods that begin with “on” or “do” followed by an uppercase letter, event handlers, will be removed from the element wrapper’s interface.

General advice is do not rely on a moment of time when an extension is initialized. The actual initialization of a Live Extension varies across browsers.

Let’s update our `.signin-form` Live Extension to handle click on a close button and `ESC` key:

```js
DOM.extend(".modal-dlg", {
  constructor: function() {
    var backdrop = DOM.create("div.modal-dlg-backdrop"),
      closeBtn = this.find(".close-btn");

    this.showModal = this.showModal.bind(this, backdrop);
    // handle click on the close button and ESC key
    closeBtn.on("click", this.onClose.bind(this, backdrop));
    DOM.on("keydown", this.onKeyDown.bind(this, closeBtn), ["which"])
  },
  showModal: function(backdrop) {
    this.show();
    backdrop.show();
  },
  onClose: function(backdrop) {
    this.hide();
    frame.hide();
  },
  onKeyDown: function(closeBtn, which) {
    if (which === 27) {
      // close dialog by triggering click event 
      closeBtn.fire("click");
    }
  }
});
```

Despite the Live Extension contains methods `onClose` and `onKeyDown` they won’t be mixed into the element wrapper interface:

```js
var signinForm = DOM.find(".signin-form");

console.log(signinForm.onClose); // => undefined
console.log(signinForm.onKeyDown); // => undefined
```

## Extending * elements
On some projects it’s useful to extend all element wrappers with a particular method(s). You can use the universal selector to solve the problem:

```js
DOM.extend("*", {
  gesture: function(type, handler) {
    // implement gestures support
  }
});
…
DOM.find("body").gesture("swipe", function() {
  // handle a swipe gesture on body
});
```

The `"*"` selector has special behavior: all extension declaration properties will be injected directly into the element wrapper prototype except the `constructor` which is totally ignored. So there is no performance penalty that is usually associated with the universal selector.

**Never pass more specific selectors like ".some-class *"** into `DOM.extend` because they do not have the behavior above and therefore they are slow.

## Multiple Live Extensions on the same element
Sometimes it makes sense to split a large Live Extension into several pieces to reduce complexity. For instance you may have an element like below on your page:

```html
<div class="infinite-scroll chat"></div>
```

There are two different extensions attached to it. The `.infinite-scroll` extension implements a well-known infinite scroll pattern, e.g. it’s responsible for loading a new content. The `.chat` extension shows tooltips when a user hovers over a userpic, adds smiles into messages etc.

But be accurate with multiple extensions: despite all event handlers are removed from interface you still might have public methods that intersect with each other.

## Inheritance
Live Extensions respect declaration order and you can use this fact to develop your own component hierarchy. Late binding helps to declare overridable event handlers and method overloading allows to redefine a method implementation in a child extension:

```js
DOM.extend(".my-widget", {
  constructor: function() {
    this.on("click", "_handleClick");
  },
  showMessage: function() { }
});

DOM.extend(".my-button", {
  _handleClick: function() {
    console.log("I am a button!");
  },
  showMessage: function() {
    alert("I am a button message!");
  }
});
```

As you may noticed the `.my-button` extension does not attach a click listener, but it works fine because the registration was done using late binding instead of a simple event handler in `.my-widget`. [Late binding](https://github.com/chemerisuk/better-dom/wiki/Event-handling#wiki-late-binding) is a perfect choice here: even if a child doesn’t implement `_handleClick` there won’t errors, the handler will be just silently ignored.

While spreading functionality across multiple modules is possible, this is not recommended in everyday use. Double check if you really need to go in this direction, because it’s the most complex one.

## Writing tests with DOM.mock
One requirement for a high quality widget is test coverage. New elements are captured by a Live Extension asynchronously, so it’s not easy just to make them in memory. To solve the problem better-dom has the `DOM.mock` function. 

```js
var myButton = DOM.mock("button.my-button");
```

`DOM.mock` creates elements, just like `DOM.create`. On top of that, it synchronously applies the registered Live Extensions to the newly created elements. For even more convenience all wrapper objects created by `DOM.mock` preserve event handlers (e.g. `onClick`), so you can test them.

From time to time you might need to create a “fake” instance of an element. Use `DOM.mock` without arguments to make such kind of object.

```js
console.log(DOM.mock().length); // => 0
```

A test for the modal dialog live extension introduced earlier could look like this (I use Jasmine):

```js
describe(".modal-dlg", function() {
  var dlg, backdrop;

  beforeEach(function() {
    dlg = DOM.mock("div.modal-dlg");
    backdrop = DOM.mock();
  });

  it("should hide itself and backdrop on close", function() {
    var dlgSpy = spyOn(dlg, "hide"),
      backdropSpy = spyOn(backdrop, "hide");

    dlg.onClose(backdrop);
    expect(dlgSpy).toHaveBeenCalled();
    expect(backdropSpy).toHaveBeenCalled();
  });

  it("should show itself and backdrop on show", function() {
    var dlgSpy = spyOn(dlg, "show"),
      backdropSpy = spyOn(backdrop, "show");

    dlg.showModal(backdrop);
    expect(dlgSpy).toHaveBeenCalled();
    expect(backdropSpy).toHaveBeenCalled();
  });
});
```