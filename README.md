# Sakib.Sec — MD. Sakib Hasan

Multi-page portfolio in the restored black-and-red design.

Cloudflare Worker target: https://sakibinfosec.sakibhasan-infosec.workers.dev

- Static HTML, CSS and JavaScript; no build step.
- Pages: Home, Experience, Projects, Research, Certifications, Blog, Resume and Contact.
- CV download: `assets/MD-Sakib-Hasan-CV.pdf`.
- `wrangler.jsonc` defines the static Worker asset directory and observability settings.
- Cloudflare build command: `npx wrangler deploy --config wrangler.jsonc`.
- The contact form currently uses Netlify Forms. Do not disable Netlify until a Cloudflare-compatible form endpoint or an intentional mailto fallback is selected and implemented.
- `robots.txt`, `sitemap.xml`, and repository security-header guidance are maintained in the repository. Cloudflare response headers must be configured separately for the Worker deployment.
