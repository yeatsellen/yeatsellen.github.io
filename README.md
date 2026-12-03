# Ellen Yeats — personal academic website

Plain HTML and CSS: no build step, no frameworks. Edit the files and push.

- `index.html`: home (intro, research, teaching, outreach, contact)
- `simulator.html`: the BME 516 Ultrasound Lab page (link to this from teaching statements)
- `style.css`: all styling (colors are set at the top)
- `img/`, `media/`: images and video

Things still to fill in are marked `TODO` in the HTML (search for it) and appear as dashed boxes on the page.

## Publish on GitHub Pages

1. On github.com, create a public repository named **`<your-username>.github.io`**.
2. From this folder:
   ```bash
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. Repository → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
   The site appears at `https://<your-username>.github.io` within a minute or two.

## Preview locally

```bash
python3 -m http.server 8600
```
then open http://localhost:8600
