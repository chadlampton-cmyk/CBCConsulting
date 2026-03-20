# CBC Consulting Solutions Website

This repository contains the static marketing website for CBC Consulting Solutions.

The site presents CBC Consulting Solutions as an automation-first IT consulting business focused on:

- Infrastructure as Code
- CI/CD workflow delivery
- Azure and Windows engineering
- Security hardening and governance
- Disaster recovery and operational readiness

Its main job is to explain the business, show service areas and delivery outcomes, and give visitors a clear path to make contact or submit a project request.

## Site Purpose

The website is designed to:

- Introduce CBC Consulting Solutions and its consulting focus
- Explain the company service offerings and operating model
- Build trust through background information and case studies
- Provide legal/privacy policy pages for public-facing use
- Convert visitors into leads through direct contact links and the signup form

## How The Site Works

This is a hand-built static HTML site with inline CSS and lightweight JavaScript.

There is no application framework, build pipeline, or backend in this folder. The pages are served as static files, and the main interactive behavior is handled in-browser with plain JavaScript.

Core behaviors include:

- Responsive desktop and mobile navigation
- Section reveal animations
- Local click/event tracking hooks
- Cookie consent banner on the home page
- Contact/signup form submission through `formsubmit.co`

## Main Pages

- `home.html`
  The landing page. Introduces CBC Consulting Solutions, highlights services, and directs users to About, Case Studies, Contact, and the signup flow.

- `about.html`
  Explains leadership background, consulting experience, and selected engagement outcomes.

- `case-studies.html`
  Shows representative delivery examples and outcome-focused project summaries.

- `contact.html`
  Provides direct phone/email contact details, service area, hours, and calls to action.

- `SignUpHtml.html`
  Contains the lead intake form for prospective clients.

- `privacy.html`
  Privacy policy page.

- `terms.html`
  Terms of use page.

- `cookies.html`
  Cookie policy page.

## Assets

The site uses a small set of local image assets for branding and page visuals:

- `cbc-logo.png`
- `cbc-logo3.png`
- `hero-lock.png`
- `leaves.png`
- `racine.png`
- `services.png`
- `trex.png`
- `HEADSHOT.JPG`

## Security And Hosting Notes

The site includes:

- Content Security Policy metadata in page headers
- Additional hosting headers in `_headers`
- `robots.txt` and `sitemap.xml` for search indexing

Because this is a static site, deployment is straightforward on hosts that support plain HTML file serving.

## Overall Function

At a high level, this website functions as a business presence and lead-generation site for CBC Consulting Solutions.

It is not a web application. It is a public-facing brochure and contact platform whose purpose is to:

1. Explain what CBC Consulting Solutions does
2. Establish credibility with clear positioning and examples
3. Make it easy for potential clients to reach out and start an engagement
