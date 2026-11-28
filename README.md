# Personal site — Kerstin Hötte

Live at <https://kerstinhoette.github.io/kerstin-hoette/>

- `index.html` — home: photo, short bio, recent news, links (Google Scholar, KEDGE, ResearchGate, ORCID).
- `research.html` — current research strands with related outputs.
- `publications.html` — full publication list (kept in sync with the CV).
- `dinnet.html` — ANR JCJC project DINNET (announcement / coming soon).
- `running.html` — personal page on marathon running. Race results go in the `RACES` list near the bottom of the file
  (one line per race: `{ date: "YYYY-MM-DD", name: "Paris Marathon", time: "h:mm:ss" }`); stats, race log and learning curve update automatically.
- `cv.pdf` — CV, compiled from `cv-src/cv.tex` (moderncv; `pdflatex cv.tex`, then copy `cv.pdf` to the site root).
- `me.jpg` — photo.

## Deploy
Push to the `main` branch of the GitHub Pages repository; Pages serves the files as they are.
