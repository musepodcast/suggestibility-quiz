# Hypnosis Suggestibility Style Quiz

A single-page static quiz that estimates whether someone leans more Physical, Emotional, or Hybrid in suggestibility style.

## Project Files

- `index.html` - complete quiz page with HTML, CSS, questions, scoring, and result copy.

## Run Locally

Open `index.html` directly in a browser.

No build step, server, framework, or package install is required.

## Edit The Quiz

Most quiz content is inside the `<script>` block in `index.html`.

- Change the Hybrid sensitivity with `SETTINGS.hybridThresholdPoints`.
- Edit questions in the `QUESTIONS` array.
- Edit result text in `RESULT_COPY`.
- Set `SETTINGS.showScoringLabelsByDefault` to `true` if you want scoring labels visible by default.

Question `type` values:

- `physical`
- `emotional`
- `both`

Question `weight` values control how strongly an answer affects scoring. `1` is normal, `1.25` is stronger, and `1.5` is very strong.

## GitHub Pages Deployment

This project is ready for GitHub Pages because the app is a static `index.html` file at the repository root.

1. Create a new GitHub repository.
2. Commit and push `index.html`, `README.md`, `.gitignore`, and `.nojekyll`.
3. In GitHub, open the repository settings.
4. Go to **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder.
7. Save the settings.

GitHub will publish the site at:

`https://YOUR-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

## Before Publishing The First Post

Before posting the first public version:

1. Open `index.html` in Chrome, Edge, Safari, and mobile view.
2. Complete the quiz once with all low answers, all high answers, and mixed answers.
3. Review the wording for medical or therapeutic claims.
4. Confirm the disclaimer is visible before the quiz starts.
5. Make sure the final GitHub Pages URL opens on desktop and phone.
6. Share the GitHub Pages URL in the post, not the local file path.

## Deployment

Because this is a static page, you can also deploy the repository as-is to any static host. The main page is `index.html`.
