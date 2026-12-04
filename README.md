# Kyle Brogan | Portfolio

Static five-page portfolio built with HTML, CSS and vanilla JavaScript. No build process, packages or backend required.

## Files
- `index.html`: Home
- `about.html`: About Me
- `projects.html`: Projects and expandable planned Azure labs
- `skills.html`: Skills & Certifications
- `contact.html`: Contact
- `style.css`: Shared responsive styling
- `script.js`: Mobile menu and copyright year
- `CNAME`: GitHub Pages custom domain

## Publish on GitHub Pages
1. Create a public GitHub repository, for example `portfolio`.
2. Upload the HTML files, `style.css`, `script.js` and `CNAME` to the repository root. `build.py` is optional and only used to regenerate pages.
3. Open **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**. Save.
4. In **Settings → Pages → Custom domain**, enter `broganx.co.uk` and save.
5. At your DNS provider, create apex A records for `@` pointing to GitHub Pages IPv4 addresses:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
6. Wait for DNS and Pages verification. Enable **Enforce HTTPS** once available.
7. Optionally add `www` as a CNAME to `<your-github-username>.github.io` after substituting your actual GitHub username. Do not add conflicting records.

Consult [GitHub's current custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) before changing DNS.

## Customisation
- Update the text directly in each HTML page, or edit `build.py` and run `python build.py` to regenerate all pages.
- Add real project write-ups in `projects.html` once completed; planned lab ideas are intentionally not presented as achievements.
- Add your verified public contact details to `contact.html`.
- Test locally by opening `index.html` in a browser. Check mobile navigation and all five pages before publishing.
