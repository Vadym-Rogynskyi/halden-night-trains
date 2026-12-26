# Halden Night Trains

Go to sleep in one city and wake up in another. A sleeper train company with six routes and a berth you choose yourself.

**Live site:** https://vadym-rogynskyi.github.io/halden-night-trains/

![Screenshot of Halden Night Trains](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Pick a route and watch the timetable and stops redraw
- Cutaway sleeper carriage where you choose your own berth
- Fares that change with date, cabin and demand
- Printable ticket
- A train that rolls through the night in the header

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
