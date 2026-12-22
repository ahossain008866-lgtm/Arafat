# Arafat Hossain — Portfolio Website

A responsive, dependency-light portfolio starter designed for GitHub Pages. It uses plain HTML, CSS and JavaScript, so there is no build step or package installation.

## Before publishing: personalize these items

The LinkedIn page supplied for this project could not be read automatically, so the site intentionally avoids claiming specific employers, qualifications, dates, projects or technical skills that have not been verified. Update the starter copy with the accurate details from your profile:

1. **Professional headline and summary** — edit the hero and About section in `index.html`.
2. **Project cards** — replace Project One / Two / Three with real projects, your role, technologies, links and outcomes.
3. **Skills** — replace the example category descriptions with the technologies and strengths you actually use.
4. **Experience and education** — replace the three timeline entries with your real positions, organizations, dates and qualifications.
5. **Email** — replace both instances of `your.email@example.com` with your public contact email.
6. **GitHub / resume** — add your GitHub profile link and place your PDF resume in the project (for example, `assets/Arafat-Hossain-CV.pdf`) if you want to add a resume button.
7. **Availability** — keep or change the “Available for opportunities” label to match your current status.

The LinkedIn button already points to the profile URL you supplied.

## Preview locally

Open `index.html` in a browser. For a local web server, you can also run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository. For the account homepage URL `https://YOUR-USERNAME.github.io/`, name it exactly `YOUR-USERNAME.github.io`. Otherwise, any repository name works and your site will be served under `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
2. Upload **all files and folders inside** this directory to the repository root. `index.html` must be at the root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment to complete; GitHub will show the published URL in the Pages settings.

## Customize the look

- Colors, spacing, typography and responsive layouts are in `styles.css`.
- Navigation, scroll animations and the footer year are in `script.js`.
- All visible page content is in `index.html`.

## Notes

- No server-side code or API keys are required.
- The contact links use `mailto:`; replace the placeholder email before going live.
- Google Fonts are loaded from Google Fonts. The site remains readable with system fallbacks if the font service is unavailable.
- Check your resume, external links, mobile layout and all placeholder text before publishing.
