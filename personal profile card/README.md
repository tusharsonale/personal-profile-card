# Personal Profile Card

A responsive, single-page profile card for Tushar Sonale, an aspiring software and cloud engineer. The page presents a short introduction, technical skills, and a convenient way to copy the configured email address.

## Features

- Responsive layout for desktop, tablet, and mobile screens
- Light and dark themes with the selected theme saved in `localStorage`
- Profile details and skill badges for Python, Java, and JavaScript
- Copy-email button with temporary success feedback and a graceful error message
- Keyboard focus indicators and reduced-motion support

## Technologies

- HTML5
- CSS3, including Flexbox, custom properties, and media queries
- Vanilla JavaScript

No frameworks, package installation, or build tools are required.

## Project structure

```text
personal profile card/
|-- index.html   # Page markup, styles, and JavaScript
`-- README.md    # Project documentation
```

## Run locally

1. Open the project folder.
2. Open `index.html` in a modern web browser.

For the most consistent clipboard support, serve the folder from `localhost` or use an HTTPS host. For example, if Python is installed, run `python -m http.server 8000` in the project folder and open [http://localhost:8000](http://localhost:8000).

## Browser compatibility

The page uses standard HTML, CSS, and JavaScript supported by current versions of Chrome, Edge, Firefox, and Safari. The Clipboard API is available in secure contexts such as HTTPS and `localhost`. Where that API is unavailable, the page tries the legacy `document.execCommand('copy')` method; if copying still fails, it displays an error instead of a success message.

## How the interactions work

**Theme toggle:** JavaScript adds or removes the `dark` class on the page. CSS custom properties apply the matching colors, the browser `theme-color` metadata is updated, and the selection is saved in `localStorage` so it persists after reload.

**Copy email:** The button copies the email displayed on the page. A temporary success message appears only after a copy method confirms success. If clipboard access fails, the page shows a temporary error message and leaves the address visible for manual copying.
