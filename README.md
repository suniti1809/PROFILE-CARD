# Suniti’s Personal Profile

A responsive, single-page personal profile built with HTML, CSS, and JavaScript.

## Features

- Circular avatar, professional role, and short bio
- Skill badges for Python, FastAPI, and React.js
- Light and dark themes saved in localStorage
- Copy Email button with confirmation feedback
- Responsive layout for desktop and mobile

## Getting started

Open `index.html` in a modern web browser. No installation or build step is required.

For a local server, run the following command from the project folder if Python is installed.

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Project files

- `index.html` contains the page, styles, and scripts.
- `README.md` contains this guide.

## Customization

Edit the name, role, bio, skills, and email in `index.html`. Update the email constant in the script as well if the contact address changes. Theme colors are defined as CSS variables near the top of the stylesheet.

Clipboard access depends on browser permissions. The page includes a fallback for browsers that do not allow direct clipboard access.
