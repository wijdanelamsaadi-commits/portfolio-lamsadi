# Portfolio source

This directory contains the React and Vite source for the bilingual portfolio.
The repository root contains the build served by GitHub Pages.

## Develop and verify locally

From this directory, use the Node.js version supported by the project's Vite
dependency, then run:

```bash
npm ci
npm run lint
npm run build
npm run preview
```

Use the preview URL shown in the terminal. Check navigation in French and English,
the project and credential links, and the CV download before publishing a build.

For everyday editing, run `npm run dev`. Edit source files in this directory.
Vite writes the production build to `dist/`. For a Pages update, review the build
and publish the generated files required by the site at the repository root,
keeping the `.nojekyll` file and the `/portfolio-lamsadi/` base path.
