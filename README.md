# Fageol Superchargers Website

A plain HTML/CSS rebuild of FageolSuperchargers.com (originally built on Wix). There's no build step and nothing to install, so it runs on GitHub Pages as is.

## Files

```
index.html        ← the whole website (one page)
css/style.css     ← colors, fonts, layout
.nojekyll         ← tells GitHub Pages to serve the files as they are
README.md         ← this file
```

## Put it on GitHub Pages

1. On GitHub, create a new repository (for example `fageol-superchargers`). Make it **Public**.
2. Click **Add file → Upload files** and drag in everything from this folder, including the `css` folder. Then click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment," set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, and click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/fageol-superchargers/`.

## Point FageolSuperchargers.com at it (optional)

1. In **Settings → Pages → Custom domain**, enter `www.fageolsuperchargers.com` and save. GitHub adds a `CNAME` file for you.
2. At your domain registrar, replace the current forwarding/frame setup with these DNS records:
   - `CNAME` record: `www` → `YOUR-USERNAME.github.io`
   - `A` records for the bare domain (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Once DNS updates, go back to Settings → Pages and check **Enforce HTTPS**.

## Images

The five photos (marble background, logo and three supercharger shots) still load from Wix's public image server (`static.wixstatic.com`), so the site looks right as soon as it's uploaded. If you ever close the Wix account, save local copies so they keep working:

1. Make an `images` folder in the repo and save each image into it with these names:
   - `marble-background.jpg` – https://static.wixstatic.com/media/bc3ec7bc825c4e6ca746c659189cea83.jpg
   - `fageol-logo.jpg` – https://static.wixstatic.com/media/3f6f63_87347084cc144be18cf046cdc2fb0a19~mv2.jpg
   - `supercharger.jpg` – https://static.wixstatic.com/media/3f6f63_89bf9a0594b7424b85054db449f6eee5~mv2.jpg
   - `supercharger-side-view.jpg` – https://static.wixstatic.com/media/3f6f63_7de7739e3cc142d08521d399d54f0319~mv2.jpg
   - `supercharger-end-view.jpg` – https://static.wixstatic.com/media/3f6f63_9fa3d6ab590a439ba77470ac958c4248~mv2.jpg
2. In `index.html` and `css/style.css`, replace each long `https://static.wixstatic.com/...` address with `images/<file name>` (in the CSS file use `../images/marble-background.jpg`).

## Contact form

GitHub Pages can't run server code, so **Submit** opens the visitor's email program with the message already addressed to Mark@FageolSuperchargers.com. If you'd rather have messages sent automatically, a free service like Formspree can do it: change the `<form>` tag to `action="https://formspree.io/f/YOUR_ID" method="POST"` and remove the `<script>` block at the bottom of `index.html`.

## What changed from the Wix version

- All of the original text, photos, colors (navy `#0C3C60`, dark navy `#072136`, grays `#C7C7C7` / `#878787`) and the one-page layout are kept.
- Wix's licensed fonts (Brandon Grotesque, Avenir) are replaced with the closest free Google Fonts (Josefin Sans, Nunito Sans).
- Wix-only extras are gone: the "Built on Wix" banner, Log In, the chat bubble, and the Wix-generated Accessibility Statement page.
- The layout now works on phones too: the columns stack on small screens.
