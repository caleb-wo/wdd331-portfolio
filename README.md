# WDD 331R Portfolio

**Student:** Caleb M. Wolfe
**Semester:** Fall 2026; Senior
**Live Site:** [View Site 💻](https://caleb-wo.github.io/wdd331-portfolio/)

## About

This repository is my portfolio for WDD 331R: Advanced CSS. Each week I add new pages and styles as I work through the course assignments. The site deploys automatically to GitHub Pages on every push to main via an Actions workflow provided for the class.

The CSS is built using [LightningCSS](https://lightningcss.dev/) with [pnpm](https://pnpm.io/). I also use [Parcel](https://parceljs.org/) for live reload. Ordinarily, I wouldn't use LightningCSS directly, I'd just use Parcel. However, through this course I studied CSS build tools specifically, which is why I don't package the project with Parcel, currently.

To build the css, simple run `pnpm build`. This fires off a script in [package.json](./package.json).

### Latest
Added dark and light mode support to the site. Also refactored using more idiomatic custom color components, especially with relative color syntax. You can see the overhauled colored tokens at [css/tokens/colors.css](./css/tokens/colors.css)

## Pages

- [Home](./index.html)
- [Unit-1: Custom Properties](./units/unit-1/custom-properties/index.html)
- [Unit-2: Layered Components](./units/unit-2/layered-components/index.html)
- [Unit-3: Visual Effects](./units/unit-3/visual-effects/index.html)
- Unit-4: Grid Layout for [Editorial](./units/unit-4/grid-layouts/editorial.html) and [Cards](./units/unit-4/grid-layouts/cards.html)
- Unit-4 Advanced: [Container Queries](./units/unit-4/advanced/container-demo.html) and [Sticky](./units/unit-4/advanced/sticky-demo.html)
- Unit-5: [Typography Tokens](./css/tokens/variables.css) with Open Sans and Roboto
- [Resume](./units/unit-5/resume/index.html) (with [Print CSS](./css/print.css)) & [Contact](./units/unit-5/resume/contact.html)
- [Unit-6: Motion](./units/unit-6/motion/index.html)
- [Unit-6: Accessible SVG Icons (Resume)](./units/unit-5/resume/index.html)
- [Unit-7: Reimagined BYU–Idaho Homepage (Unofficial)](./units/unit-7/reimagined-home/index.html)