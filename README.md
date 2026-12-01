# Signature maker

Make an HTML email signature in the browser. Fill in your organisation once, add your own details, copy, paste into Gmail, Apple Mail or Outlook.

No build step, no dependencies, no backend. It is one `index.html`.

## Use it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Fork and host your own

1. Fork this repo.
2. Deploy it as a static site. On Netlify: **Add new site → Import an existing project**, pick your fork, leave the build command empty. `netlify.toml` already publishes the repo root. Vercel, Cloudflare Pages and GitHub Pages work the same way.
3. Optional: change the defaults in `index.html` (the colours in the form and the `SIZES` table in the script).

## Notes

- A logo has to be a link to an image on the web, because email can't read files from your computer.
- The signature is a table with every style inline, because Gmail strips `<style>` blocks. **Copy signature** puts that HTML on the clipboard, so pasting keeps the layout.
- What you type is saved in your browser only (`localStorage`). Nothing is sent anywhere.

## Licence

MIT
