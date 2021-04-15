# Customize HTML elements via `class extends`
  
In JavaScript, it's impossible to create elements using `new`. If you try `new HTMLDivElement()`, 
JavaScript crashes. Thank you JS. This library allows you extend our class `RawElement`. Your class 
then turns into the HTML element that you tell `super()` you want to use.
  
Here's how it works:
```js
class MyA extends RawElement {
  constructor(link_url = "", text = "") {
    super("a")
    this.href = link_url
    this.target = "_blank"
    this.textContent = text
  }
}
```
This is the exact `class` we used from our README when we did:
```js
const book = new MyA("https://example.com/new-book-2021", "New Book!")
const food = new MyA("https://example.com/best-at-home-food-tips", "Food Hints!")

document.body.appendChild(book)
document.body.appendChild(food)
```
Because we set `this.href`, `this.target`, `this.textContent` inside our `class`, 
the HTML that will show up will have those attributes.
```html
<body>
	<a target="_blank" href="https://example.com/new-book-2021">
		New Book!
	</a>
	<a target="_blank" href="https://example.com/best-at-home-food-tips">
		Food Hints!
	</a>
</body>
```
