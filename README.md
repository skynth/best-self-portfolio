# Best Self Portfolio

A personal "best self" portfolio website by Anthony Sky Ng-Thow-Hing. The site introduces Sky as a person, teammate, and leader, and links out to a series of reflective blog posts hosted on Notion.

## Overview

This is a static, single-page website. Visitors are greeted with an animated typing intro and a set of blog-post cards, each linking to a full article on Notion. The posts explore the theme of being one's "best self" from multiple perspectives.

## Features

- Animated typing hero section (via [Typed.js](https://github.com/mattboldt/typed.js/))
- Sticky navigation bar on scroll
- Responsive layout with a mobile menu toggle
- Blog-post cards linking to external Notion articles
- Google Analytics (gtag.js) integration

## Tech Stack

- **HTML** — `index.html`
- **CSS** — `style.css`
- **JavaScript / jQuery** — `script.js`
- **Third-party libraries** — jQuery, Owl Carousel, Typed.js, Font Awesome

## Project Structure

```
.
├── index.html      # Main page markup
├── style.css       # Styles
├── script.js       # Scroll, menu, and typing behavior
├── assets/         # Images and favicon
└── README.md
```

## Running Locally

No build step is required. Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
