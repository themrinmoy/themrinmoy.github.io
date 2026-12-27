# Mrinmoy Chakraborty — Portfolio

A personal portfolio featuring selected projects, background, and contact
information. The site is a static HTML and CSS project and is deployed to
GitHub Pages from the `main` branch using the workflow in
`.github/workflows/static.yml`.

## Preview locally

From the repository directory, start a local web server:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/> in your browser. Stop the server with
`Ctrl+C`.

Alternatively, open `index.html` directly in a browser. A local server is
recommended so relative asset paths behave as expected.

## Project files

- `index.html` — portfolio content and page structure
- `styles.css` — responsive styles
- `img/` — project and site images
- `resume/` — downloadable resumes
- `.github/workflows/static.yml` — GitHub Pages deployment workflow

## Updating the portfolio

Edit the project descriptions and links in `index.html`. Keep image files in
`img/` and resume files in `resume/`; use relative paths when linking to them.
Check that project, social, email, and resume links are current before
publishing.

Push changes to `main` to trigger the GitHub Pages deployment workflow.
