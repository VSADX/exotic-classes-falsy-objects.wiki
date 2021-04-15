# Way easier than `.addEventListener("onclick", ...)`
  
Sure, you you don't _want_ to use `.onclick = function() {...` or `onkeyup` or `oninput`; 
you wish it was more fun to type `.addEventListener("onclick", ...)` - but it's not. `.onclick = ` 
was around first so it isn't as thought-out of an API as `.addEventListener`. Don't worry, `RawElement` 
just converts the `on*` method you define in your `class` back into the event listener pattern.
  
Here's how that looks:
```js
  class MyElement extends RawElement {
    constructor(text = "") {
      super("button")
      
      this.textContent = text
    }
      
    // don't worry - our `onclick` gets converted into `this.addEventListener("onclick", your_function)`
    onclick() {
      this.textContent = Math.random() * 10 | 0
    }
  }
  document.body.appendChild(new MyElement("Normally there is no way to create elements using `new`"))
```
  
# Advanced pattern (adding custom functions outside our `class`).
  
Not all HTML elements that come from your class should behave exactly the same. You can use the 
`constructor` as one way to customize your HTML elements even further! Here, we are allowing a 
`function` name to be added to our element. When clicked, we run the custom function the element 
received.
  
It looks like this:
```js
class GenericButton extends RawElement {
  constructor(onclick_fn) {
    super("button")
    
    this.custom_function = onclick_fn
  }
  onclick() {
    this.custom_function()
  }
}

// Here's our custom function, we would like it to run when 
// just one of our buttons is clicked. 
function say_hi() {
  alert("Hey you.")
}
const my_btn = new GenericButton(say_hi)
document.body.appendChild(my_btn)
```