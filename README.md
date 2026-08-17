# IOCL ECE CBT Prep — static website

This is a dependency-free static website. It runs in any modern browser and stores completed-test analytics only in that browser's local storage.

## Run locally

1. Open `index.html` directly in a browser, or from this folder run `python3 -m http.server 8080`.
2. Visit `http://localhost:8080`.
3. Choose a mock, subject test, or topic test and submit it to see analytics.

## Deploy free on GitHub Pages

1. Create a new GitHub repository and upload all files in this folder.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. GitHub gives you the public URL within a few minutes.

Netlify or Cloudflare Pages also work: drag this folder into their static-site deployment screen; there is no build command.

## Adding your technical MCQ PDF questions

Please provide the PDF in chat. I can extract and normalize the questions into `data/questions.json`, then wire them into topic and full mocks. The browser can only reliably use structured question data—not a PDF directly—so this conversion is intentional. `data/questions.template.json` shows the exact format. Questions in `data/questions.json` are automatically appended to the matching section when the site is served or deployed.

Use original questions or questions you are licensed to publish. The current IBPS-aligned examples are original practice questions; they do not reproduce past papers.

## Current configuration

- Technical section: 90 minutes
- Non-technical section: 60 minutes
- 10 full mock entry points
- Subject and topic tests
- Palette states: unvisited, answered, and marked for review
- Latest-test analytics: difficulty/subject accuracy, missed questions, answer selection, and time per question

## Production expansion recommendation

Before selling or broadly sharing the series, expand each full mock to your desired official question count with a question bank that is licensed or original. The app architecture is intentionally plain JavaScript so it can be connected to a backend later for accounts, cross-device results, and paid access.
