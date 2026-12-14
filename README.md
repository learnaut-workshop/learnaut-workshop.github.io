# LearnAut · Learning and Automata

[Series website](https://learnaut-workshop.github.io/) · [2027 draft](https://learnaut-workshop.github.io/2027/)

The site uses Astro to generate static HTML. The organization owns the site and deployment. No personal tokens, analytics or external font services are needed.

## Local development

Use Node.js 24 and npm. Run `npm ci` and `npm run dev` from the repository root. Run `npm run build` followed by `npm run preview` to check the production site. Test navigation on mobile and desktop, including the links to earlier editions. The teaching example in `src/components/Machine.astro` recognizes words ending in aba. Try ababa for two overlapping matches at q3, then reset.

## Publishing

Every push to main publishes the contents of dist through GitHub Actions. Keep the Pages source set to GitHub Actions. Review the Actions run and both URLs after making changes. To roll back, revert the relevant commit through a pull request. Never commit private workshop materials, registrations, email threads, reviewer data or unconfirmed invitations to this public repository.

## Handover

- Keep the title, date, location, organizers, draft notice and metadata in the edition page consistent. After acceptance, replace provisional details, update the title and description, and remove the draft notice and noindex directive together.
- For a new edition, copy `src/pages/2027.astro` to the new year, update the content and change `current` in `src/editions.js`. Add the outgoing edition to the history with its stable URL. Keep the existing pages and external archives intact.
- Check that an incoming maintainer can build locally and deploy through the organization before removing outgoing access. No account-specific integrations are required.

DM Sans and Space Grotesk are served locally through Fontsource. Their licenses are included in public/.
