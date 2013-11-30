In jQuery there is a notion of live events. They use event delegation to attach listeners for current and a future content. But there are a lot of cases when more flexibility is required. For instance, making plugins that insert new elements into the document tree so it requires an initialization call. To solve the problem I'd like to introduce live extensions.

The goal was to declare a component once and it should works for any future content despite on complexity of the widget. This is an important thing: because allows to write web pages declaratively. Ideal for ajax applications that are so popular at present.

Let's take a look at the html below:
```
<ul class="tabs">
    <li>Tab 1</li>
    <li>Tab 2</li>
</ul>
<ul class="tabs-content">
    <li>Tab 1 content</li>
    <li aria-hidden="true">Tab 2 content</li>
<ul>
```
This is kind of typical markup for the tab widget. But such component requires addition interaction, like making only current tab content to be visible. To achieve it we could use the live extension below:
```js
DOM.extend(".tabs", {
    constructor: function() {
        this.on("click li", this.onTabClick);
    },
    onTabClick: function(target) {
        var content = this.next(".tabs-content").children();

        this.children().each(function(tab, index) {
            if (tab === target) {
                tab.addClass("active");
                content.toggle(function(_, i) { return i === index });
            } else {
                tab.removeClass("active");
            }
        });
    }
});
```
Nothing new, right? But the most interesting part will happen when you'll try to insert a new tab widget on your page via better-dom, jQuery or any other javascript framework (including usage of native APIs as well). The widget starts to work immediately.

Live extensions are self-contained, so do not force to use some specific method to work with DOM on your page.  It means they could be combined with any existing MV* framework and simplify your app logic by separation UI code into many small independent pieces.