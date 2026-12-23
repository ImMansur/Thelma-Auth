# THELMA auth portal

Login and sign up pages that share the landing page's design (`../velvet-product-story`).

```sh
npm install
npm run dev
```

- `/login` and `/signup` are the two pages. Any other path goes to `/login`.
- The forms validate input but are not connected to an auth provider. Connect one in `logIn` and
  `signUp` in `src/lib/auth.ts`.
- This is a single-page app, so the host must serve `index.html` for every path.
- Colours, buttons and the brand mark in `src/styles.css` are copied from the landing page. Change
  both when the brand changes.
