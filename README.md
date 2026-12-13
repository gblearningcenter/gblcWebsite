# Greater Baltimore Learning Center website

Static parent-facing landing page. Source: `public/`. Production: Netlify. Review: GitHub Pages via GitHub Actions.

No build command is needed. Preview locally using `python -m http.server 8000 --directory public`.

To enable GitHub Pages, open Settings → Pages and select GitHub Actions as the source, then run the Pages workflow. The workflow adds a noindex directive to the review copy only. Production uses the canonical domain https://gblearningcenter.org/.

Do not commit credentials or parent information. Google Forms handles submissions. Domain registration and email are independent of this repository.
