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

**Keep it small.** The design uses one paper colour, one dark colour and one orange.

**One signature detail.** A solid orange block sits behind photos and buttons. It is a single line:

```css
.shadow {
    box-shadow: 12px 12px 0 #b8420f;
}
```

The `0` means no blur, which gives a sharp block instead of a soft shadow.

**Two fonts.** Georgia for headings and the device's own font for everything else, so nothing has to be downloaded.

**A centred page.** `max-width` stops lines getting too long and `margin: auto` centres the page.

**Side by side, then stacked.** Flexbox puts text and photo next to each other, and moves one below the other on a phone:

```css
.row {
    display: flex;
    flex-wrap: wrap;
}

.row > * {
    flex: 1 1 250px;
}
```

**Small touches.** `:hover` changes the button colour, `:focus-visible` outlines the selected item for keyboard users, and `nav a[aria-current]` makes the current page bold.

## What I learnt

- Use the tag that matches the meaning.
- One stylesheet keeps all pages consistent.
- Give images `width: 100%` with a `max-width`, or they can overflow on a phone.
- Removing things often improves a design.

## Limits

The contact form opens the visitor's email app. It cannot send messages by itself.
