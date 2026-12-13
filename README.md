# News Magazine

Small React app that shows the top US headlines by category, using the [NewsAPI](https://newsapi.org) service.

## What is inside

- React 18 and Vite
- Category menu
- Article cards, with removed articles filtered out
- Error message when the API does not answer

Login and Signup are screens only. There is no backend.

## Run it locally

1. Get a free key at https://newsapi.org
2. Copy `.env.example` to `.env` and put your key there
3. Run:

```sh
npm ci
npm run dev
```

The key ends up in the browser code, so use this for local practice, not for a public site.
