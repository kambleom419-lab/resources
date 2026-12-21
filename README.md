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

## Deploy on Vercel

1. Push this repository to GitHub (or use an existing repo).
2. Go to https://vercel.com/new and import the repository.
3. Settings:
   - **Framework Preset**: Other
   - **Root Directory**: `./` (leave default)
   - **Build Command**: leave empty
   - **Output Directory**: leave empty (or `.`)
4. Click **Deploy**.

Vercel serves `index.html` at the root URL. The `java/` and `gate/` pages are reachable at
their relative paths.

## Updating the site

- **With Git integration connected** (the normal Vercel setup): push a new commit to `main`
  and Vercel automatically creates a new production deployment. No manual redeploy needed.
  Push to another branch to get a preview URL.
- **Without Git integration**: run `vercel --prod` from this folder, or open the Vercel
  dashboard → Deployments → **Redeploy** after pushing.
- Changes go live after the deployment finishes (usually under a minute). Hard-refresh the
  browser (`Ctrl+F5`) if you still see the old page.
- Editing `index.html` or any page is enough; there is nothing to compile.
