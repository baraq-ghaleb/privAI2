# PrivAI

A static website for the PrivAI healthcare research prototype at Edinburgh Napier University.

## View the site

Open the extracted `index.html` in a modern browser. The same folder works on GitHub Pages, including under a repository path. All links are relative and no build step, API keys or backend services are required.

## Edit the source

| Location | What it contains |
| --- | --- |
| `index.html` | Landing page, inline icons, training charts, use cases, FAQs, footer and contact dialogs |
| `style.css` | Brand colours, typography, section layout, responsive rules and reduced-motion settings |
| `site.js` | Menus, preview controls, training and prediction walkthroughs, keyboard controls, tabs and email drafts |
| `assets/` | WebP photographs, SVG artwork, Montserrat and Inter fonts, and their licence notices |
| `assets/PrivAI-Architecture.pdf` | Downloadable one-page technical overview and synthetic test results |
| `previews/` | Read-only HTML views of the Hub, local Agent and prediction workspace |
| `source-images/` | Full-resolution originals of the four AI-generated photographs. The site loads the smaller WebP versions from `assets/`. |
| `.nojekyll` | Marker for static hosting |

To change the contact address, update `index.html`, `site.js` and the PDF. The contact form prepares an email for the visitor to review and send. The copy option works with webmail. No form information is stored by the site. The images depict illustrative scenes and do not identify members of the project team.

## Prototype and figures

The three preview screens use illustrative states of the PrivAI v6 interface. All controls inside those screens are disabled. The workspace selector, page walkthroughs, research tabs and FAQ controls are interactive. The website has no connection to a live PrivAI deployment.

The chart totals and example scores come from the PrivAI v6 verification report of 16 December 2026. The test used synthetic records on one machine. The sample site names are fictional, the research scenarios are proposals and the results do not establish clinical performance.

Keep the Montserrat and Inter licence files with the bundled fonts. To replace a photograph, keep the filename and aspect ratio or adjust the matching image dimensions and CSS crop.
