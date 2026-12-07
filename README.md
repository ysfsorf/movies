# Nuxt movies challenge

Empty Nuxt 4 + TypeScript project.

## Run

```bash
npm install
npm run dev        # http://localhost:3000
npm run typecheck
```

## Movies API

We use the public [TVMaze API](https://www.tvmaze.com/api). It needs no API key
and no authentication. All responses are JSON.

Base URL: `https://api.tvmaze.com`

| Endpoint | Returns |
|----------|---------|
| `GET /shows` | The list of movies (array) |
| `GET /shows/:id` | One movie, for example `/shows/1` |
| `GET /search/shows?q=:text` | Search by name, for example `/search/shows?q=batman` |

### One movie

The object has more fields than shown here; these are the useful ones.

```json
{
  "id": 1,
  "name": "Under the Dome",
  "genres": ["Drama", "Science-Fiction", "Thriller"],
  "premiered": "2013-06-24",
  "rating": { "average": 6.5 },
  "image": {
    "medium": "https://static.tvmaze.com/uploads/images/medium_portrait/81/202627.jpg",
    "original": "https://static.tvmaze.com/uploads/images/original_untouched/81/202627.jpg"
  },
  "summary": "<p>HTML text describing the movie.</p>"
}
```

`image`, `premiered`, `summary` and `rating.average` can be `null`.

### Search

`/search/shows` wraps each result with a relevance score:

```json
[
  { "score": 0.9, "show": { "id": 975, "name": "Batman" } }
]
```

`show` has the same shape as one movie above.
