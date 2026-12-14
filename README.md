# Portfolio

https://ybw0014-f1.netlify.app/

One page with two project case studies, an about section, and contact info.
Created using HTML, CSS, and JavaScript with no build process and no third-party
requests.

## Run locally

```sh
python3 -m http.server
```

## Files

| File | Role |
|---|---|
| `index.html` | Main page |
| `style.css` | Palette, layout, dark theme, three breakpoints |
| `main.js` | Dark/light toggle |
| `images/` | Avatar, case study screenshot, favicon, Lab 8 audit screenshot |
| `ACCESSIBILITY.md` | Lab 8 accessibility audit record |

## Deploy

Netlify serves the repository root. No build command. A push to `master`
deploys.

## Implementation notes

- Two sets of CSS custom properties define the two themes, so there are no
  dark theme variations of any of the style rules.
- An inline script sets `data-theme` on the `html` element; `main.js` controls
  the theme switch and updates `aria-pressed` on it.
- Media queries have breakpoints at 40rem, 56rem, and 72rem.

## Accessibility

- There is one `header`, `main`, and `footer` region, and one `nav` with a
  label.
- The skip link is the first focusable element.
- Icons are hidden with `aria-hidden`. The recipe diagram is an inline SVG with
  a `title`.
- Lighthouse, run against the local server with mobile emulation, gives this
  page a score of 100 in each of the categories it tests.
- The lowest contrast on the page is 5.28:1, a link on a card in the light
  theme. All contrast ratios pass AA.
- There are no errors reported by the W3C validator.

## Images

Self-made: avatar, slimefun-helper screenshot, recipe diagram (SVG), and the Lab
8 Lighthouse screenshot.

## AI use

- Color variables and the dark palette in `style.css` were filled in by an AI
  coding agent from an earlier personal palette.
- The theme toggle markup, its CSS, and `main.js` were written with an AI agent
  from the prompts recorded in the comments.
