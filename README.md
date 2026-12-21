# Dragon News

A React and Vite news portal that fetches categories and articles from the Programming Hero News API with route-based data loading.

## Overview

Dragon News displays news articles grouped by category inside a three-column layout: a category navigation sidebar, a central article feed backed by React Router loaders, and a right sidebar for social login and links. The header renders the publication branding alongside the current date formatted with Moment.js, paired with a scrolling breaking-news marquee bar.

## Features

- Dynamic category list loaded in the left sidebar (`LeftNavbar`) with active `NavLink` states.
- Route-level article fetching via React Router `loader` on `/category/:id` (default `/` redirects to `/category/01`).
- News cards displaying author avatar, name, publication date, headline, thumbnail, truncated excerpt, star rating, and view count.
- Current date display formatted with Moment.js (`Header`).
- Scrolling marquee strip built with `react-fast-marquee` (currently populated with placeholder text).
- Social login and "Find Us On" sidebar components (UI only; authentication is not wired up yet).

## Tech Stack

- **Framework & Build**: React 18, Vite 7
- **Routing**: React Router DOM 6
- **Styling**: Tailwind CSS 3, daisyUI 4, PostCSS
- **Utilities & UI Libraries**: Moment.js, `react-fast-marquee`, `react-icons`
- **Dependencies Not Yet Wired**: `firebase` is listed in `package.json` but is not currently imported under `src/`.

## Project Structure

```text
public/
  vite.svg
src/
  assets/                   Logos, icons, and demo images
  components/
    layout-component/
      LeftNavbar.jsx        Category sidebar fetched from the API
      RightNav.jsx          Social login and links sidebar
    FindUs.jsx              Social links group (static UI)
    Header.jsx              Masthead and current date
    LatestNews.jsx          Scrolling marquee banner
    Navbar.jsx              Top navigation bar and login button
    NewsCard.jsx            Individual article card
    SocialLogin.jsx         Google and GitHub login buttons (static UI)
  layouts/
    HomeLayout.jsx          Main three-column page layout
  pages/
    CategoryNews.jsx        Category article feed
  routes/
    router.jsx              Browser router and category loader config
  index.css                 Tailwind entry styles
  main.jsx                  Application entry point
```

## API Endpoints

Data is fetched from the external Programming Hero News API:

- `GET https://openapi.programming-hero.com/api/news/categories`
- `GET https://openapi.programming-hero.com/api/news/category/{id}`

## Getting Started

```bash
git clone https://github.com/nirob357/dragon-news-react.git
cd dragon-news-react
npm install
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle |
| `npm run lint` | Run ESLint across the project |
| `npm run preview` | Preview the production build locally |

> **Note:** Routes `/news` and `/auth` currently render placeholder headings, and the `/career` and `/about` navbar links are not defined in `router.jsx` yet.
