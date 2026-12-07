# Power Stuntz

Landing page for **Power Stuntz**, the bike garage of Mohammad Noman.
Plain HTML, CSS and JavaScript. No backend, no paid services.

Live site: https://aawmnt.github.io/power-stuntz/

## Files

| File | What it is |
|------|------------|
| `index.html` | The page |
| `style.css` | Colours, layout and animations |
| `script.js` | Greeting, "Save Contact" button, fade-in |
| `favicon.svg` | Browser tab icon |
| `power-stuntz-qr.png` | QR code that opens the live site |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Contact links used

- Call: `tel:+917887693910`
- WhatsApp: `https://wa.me/917887693910`
- Instagram: `https://instagram.com/powerstuntz`

## Publish on GitHub Pages

1. Create a **public** repository named `power-stuntz` at https://github.com/new (account `aawMnt`).
2. Push these files:
   ```
   git init
   git add .
   git commit -m "Power Stuntz landing page"
   git branch -M main
   git remote add origin https://github.com/aawMnt/power-stuntz.git
   git push -u origin main
   ```
3. On GitHub open **Settings > Pages**. Under *Build and deployment* choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1-2 minutes and open https://aawmnt.github.io/power-stuntz/

All links in the page are relative, so it works from the `/power-stuntz/` subpath.

## Update the site

Edit the files, then:
```
git add .
git commit -m "Update page"
git push
```
GitHub Pages republishes automatically in about a minute. The QR code does not change.

### Important: bump the version number after a design change

Phones keep `style.css` and `script.js` for up to 10 minutes. If the page changes but
the old CSS is still saved, the page looks broken. To stop that, `index.html` loads them
with a version number:

```
<link rel="stylesheet" href="style.css?v=2">
<script src="script.js?v=2"></script>
```

Every time you change `style.css` or `script.js`, raise the number (`v=2` -> `v=3`) in
**both** lines of `index.html`. Phones then download the new files straight away, and
visitors never need to clear their cache.
