# Resources — Study Pages

A static site collecting study material in one place:

- **Java Interview Prep** — Part 1 (Modules 1–3) and Part 2 (Modules 4–7)
- **GATE CSE** — 11 subject pages + the all-subjects master pack

Everything is plain HTML, CSS and JavaScript. No build step, no dependencies.

## Structure

```
index.html              landing page / library
java/
  part-1.html           Java Interview Prep — Modules 1–3
  part-2.html           Java Interview Prep — Modules 4–7
gate/
  all-subjects.html     GATE CSE master pack
  c-programming.html
  data-structures.html
  algorithms.html
  engineering-mathematics.html
  discrete-mathematics.html
  general-aptitude.html
  dbms.html
  operating-system.html
  computer-networks.html
  computer-organization.html
```

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```powershell
python -m http.server 5500
# then open http://localhost:5500
```
