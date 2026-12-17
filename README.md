# My personal website

A three-page website built with only **HTML** and **CSS**, as part of my learning at Moringa School.

To view it, open `my-website/index.html` in a browser.

## The files

| File | What it is |
| --- | --- |
| `index.html` | Home: who I am and my interests |
| `about.html` | Moringa School, hobbies, goals and skills |
| `contact.html` | A form, my address and a map |
| `style.css` | One stylesheet shared by all three pages |
| `images/` | The pictures |

## How I built it

I wrote the content in HTML first, then added the look with CSS, and improved it in small steps: try a change, view it in the browser, keep it or remove it. I had help from an AI assistant (Claude) with the design, the code and checking it.

## HTML: the structure

Each page has the same skeleton, using tags that say what each part is:

- `<header>` with `<nav>` for the menu
- `<main>` for the page content, split into `<section>` and `<article>`
- `<footer>` for my email and GitHub links

Inside the pages I used:

- Headings and paragraphs: `<h1>`, `<h2>`, `<p>`
- Lists: `<ul>` for hobbies and `<ol>` for goals
- A `<table>` for skills
- A `<form>` with labels, inputs, a dropdown and a text box
- `<img>` with `alt` text that describes the picture
- `<iframe>` to show the map
- `<a>` links between pages and to other sites

## CSS: the design

All the styling is in one file, `style.css`, so a change there updates all three pages.

### Colours

| Colour | Code | Used for |
| --- | --- | --- |
| Cream | `#f7f3ea` | Page background |
| Near black | `#1c1a17` | Text, lines and buttons |
| Burnt orange | `#b8420f` | The accent: blocks, underlines and the top stripe |

Form boxes and button text are white.

### The tab icon (favicon)

The small orange square in the browser tab is not an image file. It is a tiny SVG drawing written inside the link, in the `<head>` of every page:

```html
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Crect width='16' height='16' fill='%23b8420f'/%3E%3C/svg%3E">
```

Read it as: draw a 16 by 16 square (`rect`) and fill it orange. `%3C` means `<`, `%3E` means `>` and `%23` means `#`, because those characters are written as codes inside a link.

### The page frame

```css
body {
    max-width: 700px;
    margin: auto;
    padding: 20px;
    border-top: 8px solid #b8420f;
    line-height: 1.6;
}
```

- `max-width` with `margin: auto` keeps the content narrow and centred.
- `padding` stops text touching the screen edge.
- `border-top` is the orange stripe at the top of each page.
- `line-height` gives the lines room to breathe.

### Text and links

- Headings use Georgia; everything else uses `system-ui`, the device's own font.
- `text-decoration-color` keeps link text dark but makes the underline orange.

### Header and menu

`display: flex` with `justify-content: space-between` puts my name on the left and the menu on the right. `margin-left` spaces the menu links. The current page is bold:

```css
nav a[aria-current] {
    font-weight: bold;
}
```

The HTML marks that link with `aria-current="page"`, so I did not need a class.

### The opening of each page

Every page starts the same way: a heading, one line, a button and a picture.

```css
.row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 24px;
}

.row > * {
    flex: 1 1 250px;
}
```

Each half wants to be at least 250px wide. When both no longer fit, the second moves underneath. That is why the site works on a phone without media queries. The Contact page uses the same `row` for the form and address.

### The orange block

```css
.shadow {
    box-shadow: 12px 12px 0 #b8420f;
}
```

The numbers are: 12px right, 12px down, 0 blur. No blur makes a solid block. It is on the pictures and the map, and buttons have a 6px version.

### Pictures

- `img { max-width: 100%; }` stops a picture being wider than its space.
- The school and desk photos have `width: 100%` plus a `max-width` of 300px and 400px, so they fit small screens and do not grow too big on large ones.

### Buttons

The same `button` class styles a link (`<a>`) and a form `<button>`, so they look alike. On `:hover` the button turns orange and its block turns dark.

### Table, form and map

- `border-collapse: collapse` joins the cell lines into one line per row.
- `label { display: block; }` puts each label above its box.
- `box-sizing: border-box` counts padding inside the 100% width, so form boxes and the map do not stick out.

### Spacing and finishing

- `margin: 48px 0` on sections separates them with space instead of boxes.
- The footer has a thin line above it.
- `:focus-visible` draws an orange outline around the selected item for keyboard users.
- `font-style: normal` stops the address showing in italics.

## What I learnt

- Use the tag that matches the meaning.
- One stylesheet keeps all pages consistent.
- Give images `width: 100%` with a `max-width`, or they can overflow on a phone.
- Removing things often improves a design.

## Limits

The contact form opens the visitor's email app. It cannot send messages by itself.
