# NEXORA Studio

Responsive single-page website for an independent, founder-led AI and software studio. Demo portfolio work is labelled as concepts; no client claims are implied.

## Install and run

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build and preview

```sh
npm run build
npm run preview
```

The build output is in `dist/`.

## Deploy to Vercel

Import the repository into Vercel. Vercel detects Vite automatically. Use `npm run build` as the build command and `dist` as the output directory. No environment variables are required for the current static site.

## Content and contact details

- Services, their deliverables, pricing, process steps, demo projects, and FAQs are arrays near the top of `src/main.jsx`.
- Contact email and contact options are currently clearly marked placeholders in the Contact section in `src/main.jsx`. Replace them with verified studio details before launch.
- Pricing is introductory starting pricing. Review each written proposal for exclusions and scope.
- Replace the footer social placeholders with verified profile URLs.

## Contact form setup

The enquiry form is wired to Formspree. It sends the visitor name, organization, email, requested service, budget, and project description to the configured Formspree form. Submissions can be viewed in that form's Submissions dashboard, and email notifications are controlled by its verified recipient settings.

1. Create a Formspree account and verify the email address that should receive enquiries.
2. Create a form in the Formspree dashboard and set its target or notification email. Copy the endpoint shown in the Integration section. It has this format: https://formspree.io/f/FORM_ID
3. In the project root, copy .env.example to .env.local and replace YOUR_FORM_ID with the real form ID.
4. Restart the Vite server. Vite reads .env.local when it starts.
5. Send a test enquiry and confirm it appears in the Formspree Submissions dashboard and arrives at the configured email.

The endpoint is public configuration, not a secret. Do not put private API keys in VITE_ variables. Until the real endpoint is configured, the website tells visitors that the form is unavailable and does not claim their enquiry was sent. The public form status should remain aligned with the privacy notice and Formspree settings. Formspree's setup guide explains where to create a form and find its endpoint: https://help.formspree.io/articles/building-your-form/building-an-html-form.
