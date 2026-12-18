# Sandeep Pandey — Portfolio

A lightweight, responsive portfolio presenting software projects, operations experience, and an interactive exam-materials planning demonstration.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Landing page, project tabs, experience, contact links, and CV download |
| `exam-materials-planner.html` | Browser-only sample-data dashboard with school/class filters and subject-level counts |
| `Sandeep_Pandey_CV.pdf` | Downloadable public CV |

## Technology and design

- Semantic HTML, responsive CSS and vanilla JavaScript.
- Project cards are populated from a JavaScript array; selecting a project updates the content and accessibility state.
- The planner filters a small fictional dataset and groups matching rows by subject. One subject selection equals one question paper; book and answer-sheet counts are summed separately. Registrations are counted by distinct student ID.
- There is no backend, database, API key or build dependency in this portfolio branch.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000. On Windows, use `py -m http.server 8000` if needed.

## Deployment

This branch is deployable as a static site. Vercel settings: Framework Preset **Other**, Root Directory **.**, no build or install command, Output Directory **.**. GitHub Pages can also serve the branch from its root.

## Verification checklist

- Open the homepage on desktop and mobile.
- Select each project tab; confirm the correct details and link are shown.
- Open the planner; its unfiltered example should show 4 registrations and 6 papers.
- Filter Demo North and Class 3; expected result is 1 registration, 2 papers, 1 book and 1 answer sheet.
- Verify the PDF download and external links.

## Notes

This is a portfolio and demonstration, not a production exam management system. The planner uses fictional records and does not include school student information. The main page's case-study figures are separate from the fictional planner. The CV and project descriptions should be kept up to date and checked against the underlying projects before sharing.

The current portfolio was created and maintained using AI-assisted development. Be prepared to explain the source, design choices, deployment setup, and the actual contributions to the individual projects accurately.
