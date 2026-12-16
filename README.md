# Learn HTTP

A website for learning HTTP in Indonesian. Each chapter provides a concise explanation, curl commands and small Node.js servers you can run yourself together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-http/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-http/
npm run build           # output in dist/
npm run preview
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later, curl, and Bash (Git Bash on Windows).

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Introduction to HTTP, Setup |
| `basics/` | Anatomy of a Request and Response, URLs, Methods, Status Codes, Inspecting Requests with curl |
| `headers-body/` | Headers, Body and Content-Type, Content Negotiation and Compression |
| `state/` | Cookies and Sessions, Authentication, CORS, HTTPS and TLS |
| `api/` | REST API, Caching, Rate Limits and Retries, Pagination |
| `advanced/` | Streaming and Server-Sent Events, HTTP/1.1, HTTP/2, and HTTP/3 |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-http`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://<owner>.github.io/learn-http/`.

If the repository is renamed, update `base` in `astro.config.mjs` accordingly.
