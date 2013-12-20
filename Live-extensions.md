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
