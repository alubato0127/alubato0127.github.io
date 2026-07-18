# Kuanyen Liu — Personal Website

A single-file academic website (`index.html`, no build step, no dependencies).
Works offline — just open `index.html` in a browser. Light + dark themes, mobile-responsive.

---

## Deploy to GitHub Pages (`kuanyenliu.github.io`)

1. Create a **new public repo** on GitHub named exactly **`<your-github-username>.github.io`**
   (e.g. if your username is `kuanyen`, the repo is `kuanyen.github.io`).
2. Put `index.html` in the root of that repo:

   ```bash
   cd website
   git init
   git add index.html
   git commit -m "Add personal website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source = "Deploy from a branch"**,
   branch `main`, folder `/ (root)`. Save.
4. Wait ~1 minute, then open **`https://<your-username>.github.io`**. Done.

To update later: edit `index.html`, then `git add index.html && git commit -m "update" && git push`.

---

## Before you publish — replace these placeholders

Open `index.html` and search for each item:

| Find | Replace with |
|------|--------------|
| `href="#"` on the **CV** chips (2×) | link to your CV PDF (drop `cv.pdf` in the repo, use `href="cv.pdf"`) |
| `href="#"` on the **GitHub** chips (2×) | your GitHub profile URL |
| `href="#"` on the **Code** links under each paper | code repos, or delete the `<a class="plink" ...>Code</a>` line |
| `Fall 2027` (3×) | your actual application cycle if different |

Everything else (name, email, both papers, ACML/ICML venues, UIUC 2025–present, NYCU 2022–2026, badminton 2026) is already filled in with your real info.

### Optional additions
- **Change the hero photo:** replace `photo.jpg` in the repo (keep it portrait, roughly 3:4). Adjust the framing via `object-position` on `.figure-photo` in the CSS.
- **Twitter / LinkedIn:** copy a `<a class="chip" href="...">` line in the Contact section.
- **Custom domain:** add a `CNAME` file with your domain, then set the DNS record per GitHub's docs.

---

## Design notes
- Accent color lives in the `--accent` CSS variable (top of the `<style>` block) — one value for light, one for dark. Change both to re-theme the whole site.
- The hero photo (`photo.jpg`) sits in a framed card (`.figure`); its caption is the two `<span>`s inside `.figure-cap`. Swap the file to change the photo.
