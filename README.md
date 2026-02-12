# 🚀 The Ultimate HTML5 Syntax Cheat Sheet 
> **Curated by Josh Bradley Cimanes** > *A comprehensive guide for CS students to master the foundations of the modern web.*

---

## 👨‍💻 Author Information
* **Name:** Josh Bradley Cimanes
* **Email:** [cimanesjoshbradley@gmail.com](mailto:cimanesjoshbradley@gmail.com)
* **Portfolio:** [cimanes.dev](https://cimanes.dev)

---

## 🏗️ 1. The Perfect Boilerplate
Every project starts here. This structure tells the browser how to handle scaling and character encoding.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Your Page Title</title>
</head>
<body>
    </body>
</html>
```

---

## 🧠 2. Semantic HTML5 (The "Industry Standard")
Modern web dev isn't just about making things look right; it's about **meaning**. Use these instead of generic `<div>` tags to improve SEO and Accessibility (A11y).



| Tag | Purpose |
| :--- | :--- |
| `<header>` | Introduction, logo, or top-level navigation. |
| `<nav>` | Contains navigation links (menus). |
| `<main>` | The **primary** content of the document (only one per page!). |
| `<section>` | Groups related content into a thematic block. |
| `<article>` | Independent, self-contained content (blog posts, cards). |
| `<aside>` | Indirectly related content (sidebars, callouts). |
| `<footer>` | Bottom of the page (copyright, social links). |

---

## 📝 3. Text & Typography
| Tag | Usage |
| :--- | :--- |
| `<h1>` ... `<h6>` | Headings. Use only **one** H1 per page for SEO. |
| `<p>` | Standard paragraph text. |
| `<strong>` | **Important text** (SEO-weighted bold). |
| `<em>` | *Emphasized text* (SEO-weighted italic). |
| `<blockquote>` | Long quotes from another source. |
| `<code>` | Inline code snippets: `const x = 10;`. |
| `<pre>` | Preserves formatting/whitespace (used for code blocks). |
| `<br>` | Single line break (self-closing). |

---

## 🔗 4. Hyperlinks & Multimedia

```html
<a href="[https://cimanes.dev](https://cimanes.dev)" target="_blank" rel="noopener">Visit My Portfolio</a>

<img src="path/to/img.jpg" alt="A detailed description" width="400">

<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
</audio>

<video controls width="100%">
    <source src="video.mp4" type="video/mp4">
</video>
```

---

## 📋 5. Lists & Data Tables

### Lists
* **Unordered (`<ul>`):** Bullet points.
* **Ordered (`<ol>`):** Numbered lists.
* **Description List (`<dl>`):** Term (`<dt>`) and description (`<dd>`).

### Tables

```html
<table>
  <thead>
    <tr>
      <th>Student Name</th>
      <th>Year Level</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Josh Cimanes</td>
      <td>3rd Year / Junior</td>
    </tr>
  </tbody>
</table>
```

---

## 📥 6. Forms & Interactive Inputs
Forms are the backbone of interaction. **Pro Tip:** Always link a `<label>` to its `<input>` using the `id`.

```html
<form action="/submit" method="POST">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>

    <label for="course">Course:</label>
    <select id="course" name="course">
        <option value="cs">Computer Science</option>
        <option value="it">Information Tech</option>
    </select>

    <p>Year:</p>
    <input type="radio" id="y1" name="year" value="1">
    <label for="y1">1st Year</label>
    <input type="radio" id="y2" name="year" value="2">
    <label for="y2">2nd Year</label>

    <button type="submit">Submit Data</button>
</form>
```

---

## 🛠️ 7. Core Attributes
* `class="..."`: For styling multiple elements in CSS.
* `id="..."`: A **unique** identifier (only one per page).
* `title="..."`: Shows a tooltip when a user hovers over the element.
* `data-*="..."`: Custom data attributes for JavaScript use.

---

## ⚠️ 8. Common Pitfalls (Learn from these!)
1.  **Forgetting `alt` tags:** It makes your site unusable for the visually impaired.
2.  **Improper Nesting:** Always close tags in the order they were opened (e.g., `<strong><em>Text</em></strong>`).
3.  **Self-Closing Tags:** Tags like `<img>`, `<br>`, and `<hr>` do not need a closing tag (`</img>` is incorrect).
4.  **Skipping the DocType:** This can lead to "Quirks Mode," where browsers render your CSS incorrectly.

---

## 🏁 Final Advice
HTML is the skeleton. Once you've mastered these tags, move on to **CSS Flexbox** and **JavaScript DOM Manipulation**. Clean HTML makes everything else easier!

**Happy Coding!** 💻✨
