# HTML Guide — From Beginner to Confident

## 1. What is HTML?

HTML means **HyperText Markup Language**. It describes the structure and meaning of content on a web page. HTML is not a programming language; it is a markup language.

Example:
```html
<h1>My First Website</h1>
<p>I am learning HTML.</p>
```
Expected page: a large heading saying “My First Website”, followed by a paragraph.

## 2. Basic HTML document

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
</head>
<body>
  <h1>Hello!</h1>
  <p>Welcome to my website.</p>
</body>
</html>
```

- `<!DOCTYPE html>`: tells the browser to use modern HTML.
- `<html>`: wraps the whole document.
- `<head>`: contains page information, links and metadata.
- `<title>`: text shown in the browser tab.
- `<body>`: contains visible page content.
- `meta viewport`: helps the page fit mobile screens.

## 3. Elements, tags and attributes

An **element** usually has an opening tag, content and a closing tag: `<p>Hello</p>`. A **tag** is the markup inside angle brackets. An **attribute** adds information to an element.

```html
<a href="https://example.com" target="_blank">Visit Example</a>
<img src="photo.jpg" alt="A mountain">
```
Here, `href`, `target`, `src` and `alt` are attributes. The image element is a void element, so it has no closing tag.

## 4. Headings and paragraphs

Use headings to show the structure of a page, not just to make text large. Use one clear main `h1`, then suitable `h2` and `h3` headings.

```html
<h1>About Me</h1>
<h2>My Skills</h2>
<p>I am learning web development.</p>
```

## 5. Text formatting

- `<strong>`: important text (usually bold).
- `<em>`: emphasized text (usually italic).
- `<mark>`: highlighted text.
- `<small>`: side comments or small print.
- `<del>`: deleted text.
- `<code>`: a short piece of code.

Prefer meaning-based tags such as `strong` and `em` instead of choosing tags only for their appearance.

## 6. Links

```html
<a href="about.html">About</a>
<a href="https://developer.mozilla.org/" target="_blank" rel="noopener noreferrer">MDN</a>
<a href="mailto:hello@example.com">Email me</a>
```
Use descriptive link text. When opening a new tab with `target="_blank"`, include `rel="noopener noreferrer"`.

## 7. Images

```html
<img src="images/cat.jpg" alt="A grey cat sitting on a chair" width="300">
```
- `src`: image file location.
- `alt`: text alternative for people using screen readers or when the image cannot load.
- Keep image file paths correct. Use meaningful alt text; use empty alt (`alt=""`) for purely decorative images.

## 8. Lists

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
<ol>
  <li>Learn HTML</li>
  <li>Learn CSS</li>
</ol>
```
Use `ul` for an unordered list and `ol` for an ordered list. Each list item goes inside `li`.

## 9. Tables

Use tables for tabular data, not for page layout.

```html
<table>
  <thead><tr><th>Name</th><th>Age</th></tr></thead>
  <tbody><tr><td>Ali</td><td>16</td></tr></tbody>
</table>
```
- `tr`: table row; `th`: header cell; `td`: data cell.
- Use a caption and proper headers for complex tables.

## 10. Forms and inputs

```html
<form>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">Send</button>
</form>
```
A `label` makes a field easier to understand and select. The `name` identifies submitted data. Input types such as `text`, `email`, `password`, `number`, `date` and `checkbox` provide different controls. Browser validation is useful but does not replace server-side validation.

## 11. Semantic HTML

Semantic elements describe the role of content:
- `header`: introductory area.
- `nav`: main navigation links.
- `main`: primary content (normally one per page).
- `section`: related group of content, usually with a heading.
- `article`: self-contained content.
- `aside`: related side content.
- `footer`: closing information.

Semantic HTML improves accessibility, structure and maintainability.

## 12. Audio, video and iframe

HTML supports `<audio controls>` and `<video controls>`. Provide captions for video when needed. An `iframe` embeds another page; only embed trusted sources and consider privacy and security.

## 13. Metadata and basic SEO

Use a meaningful title and description:
```html
<meta name="description" content="Simple beginner web development notes.">
```
Use headings in a logical order, descriptive links, useful alt text and readable content. Metadata alone does not guarantee a high search ranking.

## 14. Accessibility essentials

- Use semantic elements.
- Give form fields labels.
- Provide useful alt text for meaningful images.
- Make sure the site can be used with a keyboard.
- Keep text readable and colour contrast strong.
- Do not communicate information using colour alone.

## 15. Common mistakes

- Forgetting closing tags where they are required.
- Putting visible page content inside `head` instead of `body`.
- Using a file path that does not exist.
- Using headings only to change font size.
- Forgetting form labels and image alt text.
- Using tables to position page sections.

## Practice projects

1. Personal introduction page.
2. Student timetable using a table.
3. Contact form with labels.
4. Simple portfolio with header, navigation, projects and footer.

## Quick review

HTML structures content. Elements describe content, attributes add details, semantic tags explain meaning, and accessible markup helps more people use your website.
