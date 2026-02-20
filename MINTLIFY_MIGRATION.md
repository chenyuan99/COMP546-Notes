Mintlify Migration Guide

Goal
- Migrate this GitHub Pages (Jekyll) repo to Mintlify-hosted docs.

Prerequisites
- Mintlify account with access to connect GitHub.
- Admin access to this repository (to allow Mintlify import).
- If using a custom domain: DNS access for CNAME/A records.

Step 1 — Prepare repository
- Ensure your Markdown files have YAML front matter (title/date optional). Mintlify reads standard Markdown; front matter helps navigation and metadata.
- Decide where source files will live on Mintlify: root or `/docs`.
  - Option A (easy): leave files at repo root — Mintlify can import from root.
  - Option B (organized): create a `docs/` folder and move the Markdown files there.

Step 2 — Minimal file checks
- Confirm these files are present and valid Markdown:
  - `01-13-2022.md`
  - `01-25-2022.md`
  - `01-27-2022.md`
  - `README.md`
- If you use Jekyll-specific Liquid includes/layouts, consider converting pages to plain Markdown or keep those assets but expect to rework layouts in Mintlify.

Step 3 — Import to Mintlify
1. Sign in to Mintlify and choose "Import from GitHub" (or "Create Project -> Connect GitHub").
2. Authorize Mintlify to access the repository and select the repo and branch.
3. Set the docs path (root or `/docs`) and start the import.
4. Mintlify will build the site; check the preview for missing assets or broken links.

Step 4 — Adjust content if needed
- If Mintlify preview shows layout issues, simplify pages to plain Markdown with front matter and avoid Jekyll-specific includes.
- For advanced navigation, add a `sidebar` or Mintlify config via their UI (Mintlify controls navigation in their dashboard).

Step 5 — Custom domain & disable GitHub Pages
- If you plan to use Mintlify for hosting, disable GitHub Pages to avoid domain conflicts.
- Configure your DNS per Mintlify's instructions (usually add a CNAME to Mintlify's target or update A records).

Step 6 — Verify and finalize
- Confirm site build and all pages look correct on Mintlify's preview and production URL.
- Update `README.md` to point to the new docs URL and remove or note GitHub Pages instructions.

Local testing (optional)
- To preview locally with Jekyll (if you want to verify current site rendering):

```powershell
gem install bundler jekyll
bundle install
bundle exec jekyll serve
```

Notes & tips
- Mintlify focuses on Markdown-based docs; heavy Jekyll templating may need rework.
- Mintlify handles search, navigation, and themes via their platform — much of the theming is done in their UI rather than in repo files.
- If you want, I can create a `docs/` folder and move the existing Markdown files, add basic YAML front matter, and update `README.md` with migration notes.

What's next?
- Reply with "Yes, create `docs/` and move files" to have me create the `docs/` folder, add front matter to each Markdown file, and update `README.md` accordingly.
