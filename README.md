# NSCT Prep Pakistan

Static study site for the HEC National Skill Competency Test (NSCT): 2026 results,
syllabus, domain practice and timed mock tests. A single `index.html` with inline
CSS and JavaScript; no build step or backend. Progress is stored in the browser only.

Independent study aid, not affiliated with the Higher Education Commission.
Statistics come from HEC's NSCT 2026 announcement and overview report.

## Deploy

- **Hostinger:** upload `index.html` to `public_html`.
- **GitHub Pages:** Settings > Pages > Deploy from branch `main` / root. To serve it at
  `www.nsct.site`, add that domain under Pages > Custom domain and point the domain's
  DNS (CNAME `www` to `ishaqafridi.github.io`) at GitHub instead of Hostinger hosting.
