# Dot Bookstore: Website Overhaul Proposal

Author: Gehad Gamal · Group 2 · 31 December 2026

## 1. Today’s site

Dot Bookstore’s old site is a set of hand-edited pages. The book list is out of date, it is slow on phones, and customers cannot order or ask to be notified. The new site has not been built yet, so I audited my own live page as a starting baseline.

Three problems found on my live page:

- The page has no meta description, so search results cannot show a chosen summary.
- The browser logs a 404 error because `favicon.ico` is missing.
- The server took about 0.7 s to return the HTML document, which delays the first paint.

## 2. Lighthouse audit

Page: https://gehad12444.github.io/dot-bookstore-page/ (Mobile)

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 100 | `style.css` blocks rendering; the HTML document took about 0.7 s to respond | Inline the small CSS, then re-test the response time and compare hosting/CDN options if it stays slow |
| Accessibility | 100 | No failed automated checks | Keep it: add alt text to new images and check colour contrast |
| Best Practices | 96 | Console error: `/favicon.ico` returns 404 | Add a favicon and link it in the `<head>` of `index.html` |
| SEO | 90 | `index.html` has no meta description | Add `<meta name="description" content="...">` in the `<head>` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Keep Lighthouse Performance at 95 or more on Mobile, with Largest Contentful Paint under 2.5 s as the catalogue grows.
- SEO of 100, with a title and meta description on every page.
- Best Practices of 100, with no errors in the browser console.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| About page | Static | The content rarely changes and needs no database. |
| Searchable catalogue | Full-stack | Books and stock change often, so they belong in a database. |
| Notify me form | Full-stack | Leads must be validated, stored and kept private. |

All pages will be mobile-first, with compressed images and readable colour contrast.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript.
- **Back end:** a REST API with Node.js and Express, served over HTTPS.
- **Data:** a database for books and leads.
- **Hosting:** GitHub Pages for the static front end, and a separate host for the API and database.
- **Workflow and testing:** Git, GitHub, Postman and Lighthouse.

## 6. Plan

| Phase | What ships |
|---|---|
| 1 | A fast, mobile-friendly static site: home and About pages, optimized images, meta descriptions. |
| 2 | The database, API and searchable catalogue. |
| 3 | The Notify me form and a protected view for the sales team. |

## 7. How we work

- Keep `main` always working, and create one short branch per task from an up-to-date `main`.
- Open a pull request for every change.
- At least one teammate reviews it, and the author pushes fixes to the same branch.
- The author merges after approval, then everyone pulls `main`.

## 8. Risks

| Risk | What we would do |
|---|---|
| Visitors’ personal data is exposed | Use HTTPS, send data with POST, protect sales requests with authentication and keep secrets out of the repo. |
| The catalogue goes out of date again | Make the database the single source of books and give staff a simple way to update stock. |

## Part A answers

### 1. Static site or full-stack app?

A static site serves ready-made HTML and CSS, while a full-stack app has a front end, an API and a database. The About page fits a static site, because its content rarely changes and GitHub Pages can host it. The catalogue needs full-stack, because customers search books whose stock changes often. The Notify me form also needs full-stack, because GitHub Pages cannot receive and store a visitor’s details by itself.

### 2. The three most important problems

- **Slow loading (Performance 38, LCP 7.8 s):** this hurts phone visitors, who may leave, so I would resize and compress the 2.4 MB hero photo and serve it as WebP.
- **Page served over http:// (Best Practices 75):** this puts visitors’ data at risk, so I would enable HTTPS and redirect all HTTP traffic to it.
- **Poor accessibility (Accessibility 72):** light grey text hurts people with low vision and missing alt text hurts screen reader users, so I would darken the text and describe every cover.

### 3. Build order and teamwork

- First, we build the fast static pages over HTTPS, because they fix the biggest problems quickly.
- Second, we build the database, API and catalogue, because customers need an up-to-date book list.
- Third, we add the Notify me form, because it depends on the API and the book data.
- Each developer works on a separate branch and opens a pull request, which a teammate reviews before it is merged, so nobody overwrites another person’s work.
