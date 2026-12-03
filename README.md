# Netflix Clone with Angular and TMDB

A Netflix-style movie browsing interface built with **Angular 17**, using data from [The Movie Database (TMDB)](https://www.themoviedb.org/) API.

## Features

- Sign in with Google (Google Identity Services)
- Hero banner with an autoplaying YouTube trailer
- Movie and TV carousels: popular, top rated, now playing, upcoming and more
- Hover cards showing title, overview and average rating
- Lazy-loaded browse module

## Tech Stack

- Angular 17 (standalone components, server-side rendering with `@angular/ssr`)
- RxJS and `HttpClient`
- Swiper for carousels
- Tailwind CSS and SCSS
- Express (SSR server)

## Project Structure

```
src/app/
├── core/components/   # header and banner
├── pages/             # login and browse
└── shared/            # carousel, pipes, services, models
```

## Getting Started

### Prerequisites

- Node.js 18 and npm
- A TMDB API read access token
- A Google OAuth client ID

### Configuration

- TMDB token: `src/app/shared/services/movie.service.ts`
- Google client ID: `src/app/pages/login/login-page/login-page.component.ts`

### Run

```bash
npm install
npm start
```

Open `http://localhost:4200`.

## Disclaimer

This is a learning project and is not affiliated with Netflix. This product uses the TMDB API but is not endorsed or certified by TMDB.
