# bits + pixels (Gatsby)

**bits + pixels** is a site I started in 2020 to collect my creative-coding experiments and
write about generative and digital work by other artists and toolmakers.

This repo is the Gatsby version. I built the same site in Next.js as well
([b-p-n-nextjs](https://github.com/jkordylewski/b-p-n-nextjs)) to compare the two frameworks
for a small content-driven site.

> **Status:** prototype. The structure, page templates and data pipeline work, but the
> project entries and most blog post bodies are still placeholder text.

## What's here

- **Projects:** a grid of experiments with preview cards and a generated page for each one,
  driven by `src/data/projects.json`.
- **Blog:** Markdown posts in `src/data/blog/`, turned into pages through
  `gatsby-transformer-remark`. Planned topics included the generative artist Okazz and the
  creative-coding tool Nodes.io.
- **Tools and links:** a curated list of visual-programming and creative-coding tools
  (Max/MSP, TouchDesigner, cables.gl, vvvv and others), kept in JSON.
- **Colophon:** a page on how the site was built.

## How it's built

- [Gatsby](https://www.gatsbyjs.com/) 2 and React
- Pages are created in `gatsby-node.js` from GraphQL queries over the JSON and Markdown
  data
- Images go through `gatsby-image` and `gatsby-plugin-sharp`
- Styles use Sass and the [Bulma](https://bulma.io/) CSS framework

```
src/
  components/   layout, header, post and project previews
  data/         projects.json, tools.json, links.json, blog/*.md
  pages/        index, projects, blog, colophon
  templates/    post.js, project.js (one page per post and project)
```

## Running it locally

This project dates from 2020 and uses Gatsby 2, so it needs an older Node version
(Node 14 is the safest choice).

```bash
npm install
npx gatsby develop    # http://localhost:8000
npx gatsby build      # production build in public/
```
