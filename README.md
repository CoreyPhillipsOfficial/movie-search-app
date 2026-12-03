# Movie Search App

A React and Vite app for searching movie titles with the OMDb API. Select a result to see details inside its card.

## Features

- Search movies by title.
- View posters, release years, and additional movie details.
- See loading and error states while requests run.

## Run locally

1. Get an API key from [OMDb](https://www.omdbapi.com/apikey.aspx).
2. Clone the repository and install dependencies:

   ~~~bash
   git clone https://github.com/CoreyPhillipsOfficial/movie-search-app.git
   cd movie-search-app
   npm install
   ~~~

3. Create a `.env` file in the repository root:

   ~~~text
   VITE_OMDB_API_KEY=your_omdb_key
   ~~~

4. Run `npm run dev` and open the local URL printed by Vite.

Vite includes `VITE_` environment variables in the browser bundle. Use a key intended for client-side use and monitor its usage. Do not put a private credential in this file.

## Checks

- `npm run lint` checks code style.
- `npm run build` creates a production build.

## Scope

This is a client-side demo. It requires a working OMDb key and network access. It does not store a watchlist or run a backend.

## License

MIT. See [LICENSE](LICENSE).
