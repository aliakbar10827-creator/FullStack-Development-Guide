# CSS Guide — From Beginner to Confident

## 1. What is CSS?

CSS means **Cascading Style Sheets**. It controls how HTML content looks: colours, fonts, spacing, borders, layout and responsive behaviour.

## 2. Ways to add CSS

**External CSS (recommended):**
```html
<link rel="stylesheet" href="style.css">
```
Put this inside the HTML `head`, then write CSS in `style.css`.

**Internal CSS:** write CSS inside a `<style>` element in the document head.

**Inline CSS:** use a `style` attribute on one element. Avoid it for most projects because it is harder to maintain.

## 3. CSS rule syntax

```css
p {
  color: blue;
  font-size: 18px;
}
```
`p` is the selector. `color` and `font-size` are properties. `blue` and `18px` are values.

## 4. Selectors

- Element: `p { }` selects all paragraphs.
- Class: `.card { }` selects elements with class card.
- ID: `#header { }` selects the element with that ID.
- Descendant: `.card p { }` selects paragraphs inside card.
- Group: `h1, h2 { }` selects both.
- Universal: `* { }` selects all elements.
- Attribute: `input[type="email"] { }`.
- Pseudo-class: `a:hover { }`, `button:focus { }`.
- Pseudo-element: `p::first-letter { }`.

Prefer classes for reusable styling. IDs should be unique in a page.

## 5. Cascade, specificity and inheritance

When rules conflict, the browser considers origin and importance, specificity, and source order. A more specific selector usually wins over a less specific one. If specificity is equal, the later rule usually wins. Some properties, such as `color` and `font-family`, are inherited; many layout properties are not. Avoid using `!important` as a normal solution.

## 6. Colours and backgrounds

```css
body {
  color: #222;
  background-color: #f5f5f5;
}
.hero {
  background-image: url("hero.jpg");
  background-size: cover;
  background-position: center;
}
```
Colours can use names, hexadecimal, RGB or HSL values.

## 7. Units

- `px`: fixed CSS pixel unit.
- `%`: relative to a containing value, depending on the property.
- `rem`: relative to the root element font size.
- `em`: relative to the current element's font size (or inherited font size depending on use).
- `vw` and `vh`: viewport width and height units.

Use flexible units where they help a layout adapt to different screens.

## 8. The box model

Every normal element is made of content, padding, border and margin. Use this common reset:
```css
* { box-sizing: border-box; }
```
With `border-box`, declared width includes content, padding and border. Padding is inside the border; margin is outside it.

## 9. Typography

Useful properties include `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `text-decoration` and `letter-spacing`. Choose readable fonts and comfortable line height.

## 10. Display

- `block`: starts on a new line and normally takes available width.
- `inline`: flows within text; width and height do not behave like block elements.
- `inline-block`: flows inline but accepts width and height.
- `none`: removes the element from layout.
- `flex`: creates a flex container.
- `grid`: creates a grid container.

## 11. Flexbox

Flexbox is best for arranging items in one main direction (a row or a column).
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
}
```
- `justify-content`: alignment along the main axis.
- `align-items`: alignment along the cross axis.
- `flex-direction`: row or column.
- `flex-wrap`: allows items to wrap.
- `gap`: space between items.

## 12. CSS Grid

Grid is useful for two-dimensional layouts with rows and columns.
```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```
For smaller screens, change the column count with a media query or use `repeat(auto-fit, minmax(220px, 1fr))`.

## 13. Positioning and z-index

- `static`: normal default positioning.
- `relative`: stays in normal flow and can be offset; also commonly anchors absolute children.
- `absolute`: removed from normal flow and positioned relative to the nearest positioned ancestor.
- `fixed`: positioned relative to the viewport.
- `sticky`: behaves normally until its scroll threshold is reached.

`z-index` controls stacking order in the relevant stacking context. It does not solve every layering problem automatically.

## 14. Responsive design

Responsive design makes a page work on different screen sizes.
```css
.container { width: min(100% - 32px, 1100px); margin-inline: auto; }
@media (max-width: 700px) {
  .navigation { flex-direction: column; }
}
```
Start with a simple mobile layout, then add breakpoints when the design needs them. Test narrow and wide screens.

## 15. Transitions and transforms

```css
.button {
  transition: transform 0.2s ease, background-color 0.2s ease;
}
.button:hover {
  transform: translateY(-2px);
}
```
A transition animates a property change. A transform moves, rotates, scales or skews an element without changing normal document flow.

## 16. Animations

Use `@keyframes` to define animation steps. Respect the user's reduced-motion setting with `prefers-reduced-motion` when motion is not essential.

## 17. Variables

```css
:root {
  --primary: #00d9ff;
  --space: 16px;
}
button { background: var(--primary); padding: var(--space); }
```
Custom properties make repeated values easier to update.

## 18. Common mistakes

- Missing semicolons or braces.
- Writing a class selector without its dot.
- Confusing margin and padding.
- Expecting `z-index` to work without understanding stacking contexts.
- Fixed widths that overflow small screens.
- Using too many breakpoints without a clear need.
- Forgetting keyboard focus styles.

## 19. Browser DevTools

Use the browser's inspect tools to view HTML, test CSS changes, inspect box sizes, find console errors and check responsive layouts. Temporary changes in DevTools do not automatically update your source files.

## Practice projects

1. Styled profile card.
2. Responsive navigation bar.
3. Three-column card grid that becomes one column on a phone.
4. Responsive portfolio page.
5. Salon/barber landing page with services and contact section.

## Quick review

CSS selects HTML elements and applies styles. Understand selectors, cascade, box model, Flexbox, Grid and media queries before trying complex effects.
