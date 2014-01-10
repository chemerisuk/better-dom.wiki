jQuery knows a concept called “live events”. Using the idea of event delegation they enabled developers to handle existing and future elements. But there are a lot of cases when more flexibility is required. For example, delegated events fall short when the DOM needs to be mutated in order to initialize a widget. Therefore I'd like to introduce live extensions.

Let’s look at a simple example. The task is to implement a fully-customizable tooltip. `:hover` presudoselector doesn’t help in this case, because position of a tooltip is changing depending on mouse cursor. Event delegation doesn’t fit well too — it’s **very** expensive to listen to **mouseover**/**mouseleave** for all elements in the document tree. Live extensions help to rescue:

```js
DOM.extend("[title]", {
  constructor: function() {
    var tooltip = DOM.create("span.custom-title");

    // set the title's textContent and hide it initially
    tooltip.set("textContent", this.get("title")).hide();

    this
      // remove legacy title
      .set("title", null)
      // store reference for quicker access
      .data("tooltip", tooltip)
      // register event handlers
      .on("mouseenter", this.onMouseEnter, ["clientX", "clientY"])
      .on("mouseleave", this.onMouseLeave)
      // insert the title element into DOM
      .append(tooltip);
  },
  onMouseEnter: function(x, y) {
    this.data("tooltip").style({left: x, top: y}).show();
  },
  onMouseLeave: function() {
    this.data("tooltip").hide();
  }
});
```

Then we could style `.custom-title` element in CSS:

```css
.custom-title {
  position: fixed; /* required */
  border: 1px solid #faebcc;
  background: #faf8f0;
}
```

But the most interesting part will happen when you'll try to insert a new element with a title attribute on your page. Custom tooltip will start to work **without any initialization** call.

## Mocking a live extension with DOM.mock

One of requirements for a high quality widget is tests coverage. To test a live extension you should use the `DOM.mock` function:

```js
var mockedTooltip = DOM.mock("div[title=123]");
```

The difference of this function from `DOM.create` is that it additionally _synchronously_ initializes elements that were enhanced via `DOM.extend` calls. Also the mothod exposes all event handlers that are usually hidden:

```html
<div id="foo" title="foo"></div>
```

```js
DOM.find("#foo").onMouseEnter; // => undefined
DOM.mock("div#bar[title=bar]").onMouseEnter; // => function
```

Sometimes you need to create a fake "empty" instance of an element. Just use `DOM.mock()` without arguments to make such kind of object.

## Writing tests for a live extension

Using knowledge from the previous paragraph we could create a simple test suite (I'm using jasmine here):

```js
describe("custom tooltip", function() {

  var el;

  beforeEach(function() {
    el = DOM.mock("div#foo[title=bar]");
  });

  it("should replace legacy tooltip", function() {
    expect(el.get("title")).toBeFalsy();
    expect(el.get("tooltip").get()).toBe("bar");
  });

  it("should show tooltip on mouse enter", function() {
    var spy = spyOn(el.get("tooltip"), "show"),
      styleSpy = spyOn(el, "style");

    el.onMouseEnter(123, 321);
    expect(styleSpy).toHaveBeenCalledWith({left: 123, top: 321});
    expect(spy).toHaveBeenCalled();  
  });

  it("should hide tooltip on mouse leave", function() {
    var spy = spyOn(el.get("tooltip"), "hide");

    el.onMouseLeave();
    expect(spy).toHaveBeenCalled();
  });
});
```