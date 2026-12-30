<img src="docs/images/social.png" alt="CINE ANIMATIONS. Pick a film. Pick your seat." width="100%">

# CINE ANIMATIONS

A cinema website you can explore end to end: discover films and series, choose a showing, pick your seats and get a digital ticket.

[![Quality](https://github.com/deimercaro-dev/cine-animations/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/deimercaro-dev/cine-animations/actions/workflows/ci.yml)

[Run it locally](#run-it-locally) · [How it works](#how-it-works) · [Architecture (Spanish)](docs/ARCHITECTURE.md) · [Leer en español](README.es.md)

<img src="docs/images/walkthrough.webp" alt="Walkthrough: the rotating cover, the listings, the seat map with three seats selected, the summary and the digital ticket." width="100%">

> **About this project.** The cinema is a fictional venue in Bogotá. Purchases are a demo: no money moves and no film plays. The interface is in Spanish.

## What you can do

- **Discover.** Browse films, series and people from TMDB, with rankings, genres, search and links to trailers.
- **Choose a showing.** See seven days of listings and filter by format, genre, year and language.
- **Pick your seats.** Select up to eight on an interactive map. They are held for ten minutes.
- **Get a ticket.** Confirm the demo purchase and find it later in your account, next to your favourites and watchlists.

| Rotating cover | 3D poster carousel |
|---|---|
| ![Cover with a full-screen photo, the film title and today's showings](docs/images/readme-cover.webp) | ![Carousel of seven posters in perspective, with the active one in the centre](docs/images/readme-carousel.webp) |
| **Seat map** | **Digital ticket** |
| ![Seat map with three seats selected and the order summary](docs/images/readme-seats.webp) | ![Ticket with the film, room, date, seats and reference](docs/images/readme-ticket.webp) |

## How it works

```mermaid
flowchart LR
    UI["React app"] --> CAT["Catalogue"]
    UI --> BOOK["Booking"]
    CAT --> PX["Proxy<br/>keeps the TMDB token private"]
    PX --> TMDB["TMDB API"]
    CAT -. "no connection" .-> DEMO["Demo films"]
    BOOK --> LOCAL["This browser<br/>(default)"]
    BOOK -. "optional" .-> SB[("Supabase<br/>accounts, seats, purchases")]
```

- **It works without a backend.** With no Supabase keys, accounts, lists and purchases stay in your browser. With no TMDB token, the app shows six demo films.
- **The TMDB token never reaches the browser.** The Vite server adds it in development. A Supabase Edge Function does it in production.
- **The motion respects the visitor.** GSAP drives the cover, the carousel and the scroll effects. The cover can be paused, and the rotation stops when the system asks for reduced motion.
- **Seat rules are in the database.** The migrations lock the rows before holding a seat, so two people can't take the same one. This part has not been tested against a live Supabase project yet.

## Run it locally

You need Git and Node.js 22 or later.

```bash
git clone https://github.com/deimercaro-dev/cine-animations.git
cd cine-animations
npm ci
npm run dev
```

Open http://localhost:5173.

For the real catalogue, and for the 3D carousel, which needs at least ten films, create a `.env.local` file with your own [TMDB read access token](https://developer.themoviedb.org/docs/getting-started):

```dotenv
TMDB_TOKEN=your_tmdb_read_access_token
```

Restart the server after saving the file.

## Tests

```bash
npm run lint
npm test
npm run build
npm run pw:install
npm run test:e2e
```

GitHub Actions runs them for every pull request: 21 unit tests, and 26 browser tests in each of five setups (Chromium, Firefox, WebKit, tablet and mobile). The browser tests use a fixed catalogue, not live TMDB data.

## Project layout

| Path | What it holds |
|---|---|
| `src/pages`, `src/components` | Screens, seat map, carousel and ticket |
| `src/api` | Catalogue, TMDB client and booking |
| `supabase/` | TMDB proxy, tables, access rules and booking functions |
| `tests/` | Unit and browser tests |
| [`docs/`](docs/ARCHITECTURE.md) | Architecture, requirements and test notes (Spanish) |

There is no public demo yet. Before publishing one, the TMDB proxy and the database need to be deployed and checked.

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Film titles, posters and photos belong to their owners. The demo films are fictional and use photos from Unsplash.

## License

Code under [MIT](LICENSE). The licence does not cover film posters or photos.
