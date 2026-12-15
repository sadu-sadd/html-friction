# Day 08 retry predictions

## Predict A

```html
<nav style="display: flex">
  <ul>
    <li>A</li>
    <li>B</li>
  </ul>
  <a>Help</a>
</nav>
```

A `<nav>` with `display: flex` contains a `<ul>` holding `<li>A</li><li>B</li>`, and also an `<a>Help</a>`. How many flex items are there, and how are A and B laid out?

- Prediction: two flex items `<ul>` and `<a>`, A and B will we one below another. 

## Predict B

```css
.bar {
  display: flex;
  width: 500px;
  gap: 10px;
}

.item {
  width: 100px;
}
```

A 500px flex bar has `gap: 10px` and three 100px items. What is the free space? Where are the left edges of the items with `justify-content: flex-end`, and where are they with `margin-left: auto` on the third item?

- Prediction: free space = 500-(100+100+100)-(2*10) = 180px, for flex-end the left edges of item will be at right, with margin-left: auto third element will be at right end and first two elements will at left end
