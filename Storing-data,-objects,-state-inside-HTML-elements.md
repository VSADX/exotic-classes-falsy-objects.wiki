# You don't have to only store text using HTML
Usually, it's impossible to keep anything but text using HTML elements. You can 
use `data-*` attributes, just kidding, those are text-only too! However, in JavaScript 
land, you can add random properties to objects. These properties _can_ have non-text data.
  
You can store numbers, dates, or any JS object alongside an HTML element. Let's see how:
```js
class ClickCounter extends RawElement {
  constructor() {
    super("button")

    this.textContent = "Click this button as much as you can!"

    // `.clicks` is our custom property, we're storing a number
    this.clicks = 0
  }
  onclick() {
    this.clicks++
    this.textContent = this.clicks
  }
}
```
  
Just for fun, let's store an array. We'll store just a couple of CSS colors, then loop through them 
as the button gets clicked. 
  
```js
class ColorClicker extends RawElement {
  constructor() {
    super("button")

    this.textContent = "I change color!"

    this.clicks = 0
    this.colors = ["dodgerblue", "indigo", "rebeccapurple", "lightcoral", "firebrick"]
  }
  onclick() {
    this.clicks++
    this.style.background = this.colors[this.clicks % this.colors.length]
  }
}
```