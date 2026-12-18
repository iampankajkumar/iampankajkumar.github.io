# Pankaj Kumar — portfolio

A static GitHub Pages portfolio for Pankaj Kumar. The site is built with plain HTML, CSS, and JavaScript; it has no package manager, build step, or runtime dependencies.

## Pages

- `index.html` — portfolio, experience, skills, projects, and contact
- `resume.html` — printable resume; use **Print / Save as PDF** to export it
- `interviews.html` — archive of interview prompts collected in 2022
- `jobs.html` — archived company and salary notes, which should be treated as undated and unverified
- `java-concepts/index.html` — interactive Java backend learning guide

## Local preview

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Preview checks

Open the portfolio, printable resume, interview archive, jobs archive and Java guide from the local server. Check that the resume fits the print preview and the Java guide loads its local scripts. The portfolio repository uses `master`.

## Editing

- The portfolio uses inline styles and scripts in `index.html`. Check the page source before changing shared navigation.
- Preview from the repository root so absolute links such as `/java-concepts/` work.
- Check the contact details and project links before publishing.

`demo.html` and the legacy `css/` and `js/` files are retained as a separate CeeVee template example. The live portfolio pages do not load those styles or scripts. See `readme.txt` for the original template attribution and license notes.
