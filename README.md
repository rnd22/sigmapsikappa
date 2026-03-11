# Sigma Psi Kappa Website

Static website for **Sigma Psi Kappa**, intended to be hosted from the GitHub repository `rnd22/sigmapsikappa`.

## Project Structure

- `index.html` – main landing page
- `styles.css` – site styling
- `package.json` – basic metadata and a simple dev server script

## Running the Site Locally

From the project folder:

```bash
cd /Users/rachelkostelnik/SPK_Archive
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

If `python` is not available, you can also simply open `index.html` directly in your browser, though some features (like JS-based routing in more complex apps) would require a server.

## Connecting to the GitHub Repo

If you have not already, configure git and the remote:

```bash
cd /Users/rachelkostelnik/SPK_Archive
git init
git remote add origin git@github.com:rnd22/sigmapsikappa.git
git add .
git commit -m "Initial Sigma Psi Kappa website"
git push -u origin main
```

If your default branch is `master` instead of `main`, replace `main` with `master` in the commands above.

