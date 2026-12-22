# RCAF website — Vercel-ready static project

This is a **complete static website** for the RegTech Compliance Automation Framework (RCAF). It uses ordinary HTML, CSS and JavaScript, so **no build system, subscription, database, or API key is required**.

## Pages

- `index.html` — public landing page, core idea, five instruments, independent scaling model
- `methodology.html` — core instruments, application process, Phase 2 plans
- `toolkit.html` — searchable, working downloads of six starter CSV tools
- `comparison.html` — careful comparative positioning relative to existing standards and software
- `learning.html` — ten-module curriculum, three training levels, dissemination, and measurement
- `roadmap.html` — proposed 2026–2033 plan and evidence approach
- `research.html` — extensible research-and-updates page
- `contact.html` — contact form that opens a prepared email in the visitor's email program

## How to preview

Open `index.html` in a browser. Most features work directly. For reliable local preview, run `python -m http.server 8000` in this folder, then visit `http://localhost:8000`.

## How to deploy on Vercel

**Option A (recommended):** Push this folder to a GitHub repository and import it in Vercel as a static site. Configure the root directory to this folder, **Framework Preset: Other**, no build command, output directory `.` if requested. Any future GitHub commit will redeploy.

**Option B:** If you have the Vercel CLI installed, run `vercel` inside this folder and follow its prompts. The site can be hosted on a `*.vercel.app` address; a purchased domain is not required.

Before publishing, review Vercel's current Hobby plan restrictions, especially if you later commercialize materials or sell services.

## How to update without redesigning

1. **New updates:** Add an object to `content/updates.js`. New entries appear automatically on `research.html` in reverse date order.
2. **New downloadable resources:** Add a new file into `downloads/`, then add an object to `content/resources.js`. It will automatically appear in the searchable `toolkit.html` directory.
3. **New modules or sections:** Edit `learning.html`, `methodology.html`, etc. All styling is shared in `assets/styles.css`.
4. **Edit contact:** Edit the target email in `assets/site.js`, the contact page, and footer if it changes.
5. **Update version information:** Update the footer and public release label; maintain the versioned updates file.

**Important:** The home page, navigation and footers are already built as static HTML. `build_rcaf_site.py` outside this folder was used to generate this initial release; if editing individual pages directly after deployment, don't regenerate the pages from old source or you will overwrite your edits. Consider GitHub history for version control.

## Content safeguards for RFE-related use

- This public website **does not** say USCIS has approved or endorsed RCAF, that employers have adopted it, that a software product is fully operational, or that future partnerships are already secured.
- Public worksheets are marked **starter resources**; they are not represented as fully validated tools.
- The proposed training, dissemination and independent application pathways are clearly described as **plans**.
- Do not upload private recommendation letters, USCIS notices, legal submissions, client material, unpublished employer records or confidential audit evidence.
- Create a PDF screenshot or dated public archive after first publication, and retain a deployment record for attorney review.
- Website content created after the September 2026 filing should not be represented as evidence that it was publicly available at that filing date.

## Operational limitations

- Contact form opens the visitor's email program; there is no backend storage, spam filtering, analytics, or newsletter database.
- The template downloads are CSV worksheets. More complex scoring automation and advanced collaboration features are future ideas, not present capabilities.
- Update the `rel="canonical"` placeholder in the HTML pages after choosing your live address, or remove it until then.

© 2026 RCAF / Tawakalit O. Ibiyeye
