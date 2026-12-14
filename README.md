# Lafayette Pool Pros — Cricket's Pool & Spa World

Clean, mobile-first public landing page for **Cricket's Pool and Spa World, Inc.** (1100 Rue du Belier, Lafayette, LA).

The root landing page displays core public business information only (services, authorized brands, showroom address, hours, and voice/text contact). Internal tools live in separate Vercel projects mapped to private subdomains.

## Project Structure

- `index.html` — Single-page public landing page
- `styles.css` — Architectural CSS layout using Cricket's brand palette (`#00223E`, `#004F8C`, `#D64B18`, `#FFFFFF`)
- `app.js` — Minimal vanilla JS for mobile menu toggle, Escape-key closing, and anchor focus management
- `assets/` — Brand logo (`crickets_logo.png`), hero photography (`hero-pool.jpg`), and contact vCard (`crickets-service.vcf`)
- `vercel.json` — Static headers and clean URLs configuration

## Local Preview & Deployment

Serve locally:

```powershell
npx serve .
```

Deploy to Vercel:

```powershell
vercel --prod
```
