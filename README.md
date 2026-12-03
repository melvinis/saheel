# Saheel website — review draft

Static HTML/CSS/JS, with original SVG illustrations and no dependencies. Preview with `python -m http.server 8000` and visit http://localhost:8000. On Windows use `py -m http.server 8000`.

## Launch checklist
- Confirm legal company name, jurisdiction, licensing, sectors, leadership details, contact information and brand identity. Replace proposed/draft language only after approval.
- Configure an actual enquiry delivery service and server-side validation, spam controls and privacy notice. The current form only creates a local copyable draft; nothing is sent. Update CSP if needed for the chosen integration.
- Review privacy and terms with the company; do not publish these as final legal notices without approval.
- Replace robots.txt with `User-agent: *` followed by `Allow: /` at public launch. Robots exclusion does not protect private content; use authenticated preview if required.

## GitHub and Vercel
Create an empty private GitHub repo named saheel-website (no README). In this folder run:

```
git init -b main
git add .
git commit -m "Initial Saheel website"
git remote add origin https://github.com/YOUR-USERNAME/saheel-website.git
git push -u origin main
```

If the folder is already a Git repository, omit git init and commit only if there are changes. Authenticate using GitHub CLI or Git Credential Manager, not a password.

In Vercel create a commercial-appropriate Pro project, import the GitHub repo, set Framework Preset to Other, root directory to repository root, and leave build/install commands and output directory unset (static files at root). Deploy. Review preview before public launch. In project Domains add saheel.org and www.saheel.org, redirect www to apex. In Cloudflare DNS create A @ and CNAME www using the exact values Vercel shows. Set DNS only (grey cloud); preserve existing MX/TXT and unrelated records. Remove conflicting web records only. Wait for Vercel domain verification and SSL, then test both HTTPS addresses. Future main pushes deploy automatically.
