# Parallax Web Agency

A single-page marketing website for **Parallax Web Agency** — built per `Parallax_IMPLEMENTATION_PLAN.md`.

**Stack:** Plain HTML + CSS + Vanilla JS. One `index.html`, zero dependencies, zero build step.

## Run it

Just open `index.html` in a browser. (Fonts load from Google Fonts, so an internet connection gives the intended look.)

For a local server:

```bash
py -m http.server 8000
# then visit http://localhost:8000
```

## Sections

Sticky nav · animated particle hero · trust badges · "Why Us" comparison table · flip-card case studies · testimonial carousel · 4-step process · value-hook CTA · 3-step contact wizard · footer.

## Before launch — things to customise

These are placeholders from the plan, not real data:

- **Contact form submission** — `submitForm()` in `index.html` has a `// TODO`. Wire it to Formspree or EmailJS:
  ```js
  await fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, phone, email,
      industry: formData.industry, teamSize: formData.teamSize,
      message: document.getElementById('f-message').value })
  });
  ```
- **Email address** — `hello@parallaxweb.co.uk` (placeholder) appears in the hero "email us" link and the "Email us directly" button under the form. Swap for your real inbox.
- **Booking link** — `https://cal.com/parallax-web` (placeholder) is used by the hero "Book a free 15-min call" link and the "Book a 15-min call" button. Replace with your real Cal.com/Calendly URL.
- **Confirmation email (#9)** — the success screen now reassures the visitor, but an *actual* confirmation email only fires once the form backend above is wired (see the TODO in `submitForm()`).
- **Hero dashboard image** — the hero visual shows a results dashboard. A brand-styled placeholder (`assets/results-dashboard.svg`) renders until you add the real image. Drop your generated PNG in as **`assets/results-dashboard.png`** and it appears automatically — no code change needed (the `<img>` falls back to the SVG placeholder via `onerror` when the PNG is absent). Recommended 16:9, dark (#0A0A0A) background.
- **Domain** — `parallaxweb.co.uk` is used in the JSON-LD schema. Swap for the real domain.
- **Stats & testimonials** — all case-study numbers, client names, and reviews are illustrative. Replace with real ones.
- **Trust badges** — "Google Partner", "47+ sites" etc. should reflect genuine credentials before going live.
- **Favicon** — currently an inline SVG "P". Replace with a real `favicon.ico` if preferred.

## Deploy

Drag the folder onto Netlify, or `vercel`, or push to GitHub Pages — no build needed.
