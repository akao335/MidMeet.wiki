# Front End Guide

How the MidMeet front end is organized. For install and run steps, see the [README](../blob/main/README.md).

## Files

| File | What it does |
|---|---|
| `index.html` | The one page. Loads `src/main.jsx`. |
| `vite.config.js` | Dev server setup. Sends `/api` requests to the back-end server. |
| `src/main.jsx` | Starts the app. |
| `src/index.css` | All the styling. |
| `src/App.jsx` | Holds the app's state, checks the inputs, runs the search and picks which screen to show. |
| `src/search.js` | The only file that talks to the back end. Also holds the fake sample data. |
| `src/places.js` | Rounding, gap text, minutes and miles text, and the directions link. |
| `src/components/SearchForm.jsx` | Home screen: two address boxes, place type, minutes or miles, search button. |
| `src/components/ResultsView.jsx` | Results screen: ranked place cards, filters, directions link, map. |
| `src/components/MapView.jsx` | The map with A and B start points and numbered place pins. |
| `src/components/Bits.jsx` | Small shared pieces: logo, A/B marks, choice buttons, category list. |
| `tests/places.test.js` | Tests for the gap calculation. |

## Connecting the back end

- **Front end side:** `src/search.js` sends `POST /api/search`. The comment at the top of that file lists exactly what the server receives and must return.
- **Dev server side:** `vite.config.js` has the proxy line. Set its port to the one the server runs on.
- **Server side:** the files in `server/` must answer in the format written at the top of `src/search.js`. Places must come back already ranked, at most 10.

## Fake data on and off

- **On:** create `.env.local` in the project root containing `VITE_USE_MOCK=true`, then restart `npm run dev`.
- **Off:** delete `.env.local` or set it to `false`, then restart.
- **Test the error screens:** type `nowhere`, `fail` or `empty` in an address, or type the same address twice.

Sample places are fake. Never show them as real results.