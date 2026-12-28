# My-PersonalSite
[README.md](https://github.com/user-attachments/files/36942469/README.md)
# Luca Gomez Marra

My personal website: a scroll-driven flight through hyperspace, with my experience as the stops along the way and my awards, articles and contact links at the end.

## How it works

The whole site is one file, `index.html`. It's plain HTML, CSS and JavaScript, with no frameworks and nothing to install or build.

- The star streaks and the planet are drawn with WebGL.
- Scrolling controls the flight, forward and backward.
- **Read more** on a stop opens the full story in a side panel.
- Visitors who have reduced motion turned on get a simple scrolling page instead.

## View it locally

Open `index.html` in any modern browser.

## Update it

All the text is in `index.html`:

- **Experience:** each stop is a `<section class="stop">`. The tunnel adjusts its length to the number of stops.
- **Awards, articles and contact:** these are inside `<div id="arrive">`.

## Hosting

The site is hosted on Vercel, which redeploys it whenever the main branch changes. No build settings are needed.
