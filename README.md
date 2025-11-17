# Spotify Album Finder

Spotify Album Finder is a React + Vite app that lets you search for an artist and browse their album catalog using the Spotify Web API. Enter an artist’s name, and the app fetches the matching artist ID and returns their albums—cover art, release date, and direct links—all in a responsive card layout built with React Bootstrap.

## Features

- Search artists by name using Spotify’s search endpoint
- Retrieve and display albums with cover image, title, and release date
- Jump to the album on Spotify via provided links
- Responsive UI powered by React Bootstrap components

## Getting Started

### Prerequisites

- Node.js
- A Spotify Developer account with a registered app
- Populate a `.env` file with:
  ```
  VITE_CLIENT_ID=your_spotify_client_id
  VITE_CLIENT_SECRET=your_spotify_client_secret
  ```

### Install & Run

```bash
npm install
npm run dev
```

Open the local URL printed in the terminal to use the app.

## Project Structure

- `src/App.jsx` – main UI and Spotify API interactions
- `src/App.css` – styling overrides

## Deploying

Run `npm run build` to generate production assets in `dist/`, then deploy the contents of `dist/` to your hosting provider of choice.

## License

This project is released for educational use—feel free to adapt and build on it. If you distribute derivative work, please include attribution.*** End Patch
