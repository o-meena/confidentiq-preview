# ConfidentIQ website preview

A preview of the redesigned ConfidentIQ website, for team feedback. It is not the live site.

- Source: it started from the `redesign/product-family` branch of `o-meena/confidentiq.com`. The look and the page structure have since been redesigned in this repository, so the two no longer match.
- Every page is marked noindex so search engines leave it alone.
- The contact form is connected: it sends through Web3Forms with the access key in `contact.html`, and `form.js` checks the fields and sends in the background.
- Logo options for feedback: `logo-options.html`.
- Links carry no `.html`: GitHub Pages serves `/resources` from `resources.html`. To look at the site on your own machine run `npx serve` in this folder; opening the files directly will not follow the links.
- Every page carries a Content-Security-Policy tag. If a page ever needs a script, font or form target from another site, add it to that tag on every page or the browser will block it.
