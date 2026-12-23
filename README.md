# Ted Sá · Portfolio

My personal portfolio: a single-page site that shows my work as a software developer and database administrator.

**Live site:** https://unnotedme.github.io/portfolio/

![The portfolio's opening screen: an illustrated beach with a lighthouse on a green headland, with "Hi, I'm Ted. I build full-stack apps." on the left](docs/screenshot-hero.jpg)

## What's on the page

- **About:** a short introduction and a few numbers about my experience.
- **Recent projects:** five projects, each with a screenshot, its stack, and links to the live site and (where the code is public) the code:
  [CampusCore](https://github.com/unnotedme/campuscore), [DocuCore](https://github.com/unnotedme/docucore), [Pocketwise](https://github.com/unnotedme/pocketwise), [Communication Copilot](https://github.com/unnotedme/comm-copilot) and [Canada's Unfinished Record](https://unnotedme.github.io/unfinished-record/).
- **Skills:** databases, languages, frameworks, cloud and tooling, data and AI, and IT support.
- **Experience:** my tech roles at Buchanan Technologies, NSCC, Koii Network, Resulta and Itaú.
- **Contact:** email, LinkedIn, GitHub and a résumé download (PDF).

**Case studies** (each also [in French](https://unnotedme.github.io/portfolio/work/campuscore-fr.html)):

- [CampusCore](https://unnotedme.github.io/portfolio/work/campuscore.html): requirements, database design, business rules, features and testing.
- [DocuCore](https://unnotedme.github.io/portfolio/work/docucore.html): the routing engine, approval workflow, security and audit trail, and a live demo that runs Python in the browser.
- [Pocketwise](https://unnotedme.github.io/portfolio/work/pocketwise.html): the available-to-spend calculation, private-by-default households, engineering decisions, testing and what's left before launch.
- [Communication Copilot](https://unnotedme.github.io/portfolio/work/comm-copilot.html): the predictable breakdown, how Gemini and a small scikit-learn model work together, how the model was measured, privacy and testing.
- [Canada's Unfinished Record](https://unnotedme.github.io/portfolio/work/unfinished-record.html): the data pipeline, versions over time, coverage beyond federal law, AI with sources, and testing.

There is also a small easter egg for the curious. Hint: follow the light.

![The projects section: CampusCore shown with a browser screenshot and a phone screenshot next to its description and tech stack](docs/screenshot-projects.jpg)

## How it's built

- Plain HTML, CSS and JavaScript in one `index.html`, with no build step or framework.
- [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) from Google Fonts.
- Scroll-triggered animations, counters and a timeline with `IntersectionObserver`. All motion turns off for visitors who prefer reduced motion.
- A responsive layout for desktop, tablet and phone.
- English and French, with a switch in the menu bar. The choice is remembered, and French-speaking browsers get French first.
- A link preview image (Open Graph) and a tab icon.
- Lighthouse-tested: WebP images, non-blocking font loading, structured data for search engines, a sitemap, a beach-themed 404 page and a clean print layout.
- Hosted on GitHub Pages from the `main` branch.

## Run it locally

```bash
git clone https://github.com/unnotedme/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

The beach illustration was made for this site. Project screenshots come from each project's repository.
