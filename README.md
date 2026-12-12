# Mink Hair: Lead Quiz

A quiz-style landing page for Mink Hair Extensions, a hair loss and hair extension specialist in Pyrmont (Sydney CBD) and Terrigal (Central Coast). Visitors choose a service and then a location, and leave their name and mobile number so the team can call them back.

## Tech

- One static HTML page (`public/index.html`) with inline CSS and JavaScript. There is no framework and no build step.
- Netlify Image CDN resizes the logo (`public/img/mink-hair-logo.png`) and serves it as WebP.
- Leads are sent to FormSubmit (`FORM_ENDPOINT` in the page script), which emails them to the configured address.

## Run locally

```bash
netlify dev --port 8889
```

Then open http://localhost:8889. You need `netlify dev` for the `/.netlify/images` logo URLs to work. A plain static server won't resize the logo.
