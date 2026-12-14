# Lafayette Pool Pros — Cricket's Pool & Spa World

Clean, mobile-first landing page for **Cricket's Pool and Spa World, Inc.** (1100 Rue du Belier, Lafayette, LA) and directory hub for subdomain pool tools.

## Project Structure

- `index.html` — Single-page landing experience and subdomain directory
- `styles.css` — Architectural CSS layout using Cricket's brand palette (`#00223E`, `#004F8C`, `#D64B18`, `#FFFFFF`)
- `app.js` — Minimal vanilla JS for mobile menu toggle, Escape-key closing, and anchor focus management
- `assets/` — Brand logo (`crickets_logo.png`), hero photography (`hero-pool.jpg`), and contact vCard (`crickets-service.vcf`)
- `vercel.json` — Static headers and clean URLs configuration

## Subdomain Directory

The `#tools` section in `index.html` is structured for upcoming subdomain deployments:

- `waterlab.lafayettepoolpros.com` — Water Lab & Chemistry
- `inspect.lafayettepoolpros.com` — Pool Inspection & Quoting
- `intake.lafayettepoolpros.com` — Route Service Intake
- `service.lafayettepoolpros.com` — Maintenance & Field Tools

To activate a subdomain link, update the corresponding `href` in `index.html` from `#contact` to its live `https://<subdomain>.lafayettepoolpros.com` URL.

## Local Preview & Deployment

Serve locally with any static server:

```powershell
npx serve .
```

Deploy to Vercel:

```powershell
npx vercel --prod
```
