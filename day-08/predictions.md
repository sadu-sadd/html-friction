# Day 08 predictions

## P1

```html
<div style="display:flex; gap:10px">
  <p>One</p>
  <div>
    <span>Two</span> <span>Three</span>
  </div>
</div>
```

How many flex items are there, and where do "Two" and "Three" end up?

- Prediction: One flex item. "Two" and "Three" end up below "One"

## P2

```css
.row {
  display: flex;
  width: 400px;
  height: 100px;
  gap: 10px;
}

.a { width: 60px; }
.b { flex: 1; }
.c { width: 60px; }
```

Three children: `.a`, `.b`, `.c`. How wide is `.b` in px, and how tall is each item? Show your maths.

- Prediction: Width of b = 400-60-60-10-10 = 260px all items are 100px tall
